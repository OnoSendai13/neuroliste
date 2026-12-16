# Contrat d'API actuel (backend FastAPI) — pour référence

Extrait de `backend/main.py` de l'application Electron/Docker existante. Sert de référence
pour reproduire le comportement côté Firestore (voir `BRIEF.md`).

Base : SQLite `neurologues`, une ligne par neurologue, 3 629 lignes au dernier relevé.

## Schéma de la table

| colonne | type | exemple |
|---|---|---|
| `id_ppss` | VARCHAR (clé) | `10000028273` |
| `numero_rpps` | VARCHAR | `10000028273` |
| `ine` | VARCHAR | *(retiré de la version Firestore)* |
| `nom` | VARCHAR | `CAPARROS-LEFEBVRE` |
| `prenom` | VARCHAR | `Dominique` |
| `date_naissance` | DATE | *(retiré de la version Firestore)* |
| `sexe` | VARCHAR | `MME` |
| `adresse` | VARCHAR | `Rue DU DR ALEXANDER FLEMING` |
| `code_postal` | VARCHAR | `59393` |
| `commune` | VARCHAR | `Wattrelos` |
| `departement` | VARCHAR | `59` |
| `region` | VARCHAR | `HDF` |
| `tel` | VARCHAR | `0320664000` |
| `mail` | VARCHAR | *(souvent vide)* |
| `code_profession` | VARCHAR | `10` |
| `libelle_profession` | VARCHAR | `Médecin` |
| `mode_exercice` | VARCHAR | `Lib,indép,artis,com` |
| `code_mode_exercice` | VARCHAR | `L` |
| `structure` | VARCHAR | nom de l'établissement |
| `type_etablissement` | VARCHAR | type d'établissement |
| `diplome_neuro` | VARCHAR | *(vide ou filled)* |
| `specialite_code` | VARCHAR | code de spécialité |
| `specialite_libelle` | VARCHAR | libellé de spécialité |
| `date_extraction` | DATE | date d'extraction RPPS |
| `date_import` | DATETIME | date d'import |
| `statut` | VARCHAR | statut d'exercice |

## GET /api/doctors

Paramètres : `region`, `departement`, `commune`, `mode_exercice`, `search`, `sort`, `order`
(`asc`/`desc`), `skip` (≥0), `limit` (1–1000, défaut 100).

- `commune` : `ILIKE %terme%`
- `search` : `ILIKE %terme%` sur `nom` OU `prenom` OU `commune`
- `mode_exercice` : accepte le code (`L`,`S`,`H`,`B`) et le libellé ; le code est mappé :
  `L → Lib,indép,artis,com`, `S → Salarié`, `H → Hospitalier`, `B → Mixte`
- `sort` : n'importe quelle colonne ; ignoré si invalide

Réponse :
```json
{"total": 3629, "skip": 0, "limit": 100, "doctors": [
  {"id_ppss":"10000028273","nom":"CAPARROS-LEFEBVRE","prenom":"Dominique",
   "commune":"Wattrelos","departement":"59","region":"HDF","tel":"0320664000","mail":"",
   "mode_exercice":"Lib,indép,artis,com","numero_rpps":"10000028273","structure":"..."}
]}
```

## GET /api/locations

Paramètres : `region`, `departement`, `search`.
Réponse : `{"departements": {"59": ["Wattrelos", "Roubaix", ...]}}`
ou, si `search` correspond à un département connu : `{"communes": [...10 premiers...]}`

## GET /api/stats

Paramètres : `region`, `departement`.
Réponse :
```json
{"total": 3629,
 "departements": [{"name":"59","value":412}],
 "modes": [{"name":"Lib,indép,artis,com","value":2100}],
 "regions": [{"name":"HDF","value":700}],
 "types_etablissement": [{"name":"...","value":120}],
 "last_extraction": "2026-11-15T00:00:00",
 "last_import": "2026-11-15T19:38:00"}
```
`departements` est limité aux 20 premiers (trié par effectif décroissant), `types_etablissement`
aux 15 premiers.

## GET /api/check-updates

Appelle l'API CKAN `https://www.data.gouv.fr/api/1/datasets/rpps` (timeout 10 s) et compare
la date de modification de la ressource avec `max(date_import)` local.
Réponse : `{"local_import_date","remote_last_modified","update_available","current_version"}`.

## GET /api/export

Mêmes filtres que `/api/doctors`, `skip` ≥ 0, `limit` 1–100000 (défaut 1000).
Réponse : CSV en pièce jointe (colonnes de la table, séparateur `;`).

## POST /api/load-data

Lance le chargement RPPS complet (10-15 min) en local. **À supprimer dans la version web** :
le rafraîchissement mensuel est piloté depuis la machine locale (scripts `load_rpps.py` +
`monthly_update.sh`), puis poussé vers Firestore.
