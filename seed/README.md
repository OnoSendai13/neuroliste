# Seed Firestore — annuaire des neurologues (RPPS)

Données extraites de la base de production locale (`neurologues.db`, 3629 neurologues).

## Fichiers

| Fichier | Contenu | Taille |
|---|---|---|
| `neurologues.jsonl` | 3629 documents, un JSON par ligne (format d'import Firestore) | 1,6 Mo |
| `neurologues.csv` | même données en plat (UTF-8 BOM, séparateur `;`) | 684 Ko |
| `meta.json` | métadonnées + agrégats précalculés (100 départements, 20 régions) | — |

## Pourquoi des agrégats dans `meta.json`

Sur Firestore, `/api/stats` et `/api/locations` qui interrogent toute la collection
coûtent **1 lecture par document** (3629 lectures par appel). Les quotas du Starter
Tier sont de 50 000 lectures/jour. Les agrégats de `meta.json` (`agregats.par_departement`,
`par_region`, `par_mode_exercice`, `par_profession`) sont donc stockés dans un document
unique et lus en 1 seule lecture.

## Import

**Option A — via l'agent AI Studio (chemin gratuit)**
1. Ouvrir Google AI Studio → mode Build.
2. `+` → *Import from GitHub* (repo `OnoSendai13/neuroliste`, branche à créer) — ou
   faire lire le CSV par l'agent pour qu'il crée la collection et l'alimente.
3. Demander : « importe `seed/neurologues.jsonl` dans la collection `neurologues`,
   chaque ligne = un document, et crée un document `stats` à partir de `seed/meta.json` ».

**Option B — script Firebase Admin (contrôle total, nécessite un projet Cloud facturé)**
```js
// node import.mjs  (firebase-admin, sur un projet avec facturation)
import { initializeApp } from "firebase-admin/app";
import { getFirestore } from "firebase-admin/firestore";
import { readFileSync } from "node:fs";
const db = getFirestore();
const lines = readFileSync("seed/neurologues.jsonl", "utf8").trim().split("\n");
for (const l of lines) {
  const d = JSON.parse(l);
  await db.collection("neurologues").doc(d.id_ppss).set(d);
}
await db.collection("meta").doc("stats").set(JSON.parse(readFileSync("seed/meta.json","utf8")));
```

## Règles de sécurité Firestore à prévoir

- Lecture publique en écriture interdite, corrections réservées à l'admin (Firebase Auth
  « Sign in with Google », ou jeton de service côté pipeline mensuel).
- Index composites si l'on filtre par `departement` + `commune` + `specialite_code`.
- `id_ppss` comme ID de document : idempotent (réimport sans doublons).

## Attention (Cloud Run)

- Le pipeline mensuel RPPS (`scripts/load_rpps.py`, 10-15 min) **ne tourne pas dans un
  conteneur Cloud Run** (durée de requête + disque éphémère). Il reste local et pousse
  vers Firestore.
- Cloud Run ne partage pas `G:` : un bind-mount `G:` crée un volume fantôme (le skill
  `docker-desktop-windows-volumes` détaille ce piège).
