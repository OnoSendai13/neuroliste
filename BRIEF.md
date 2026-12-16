# Brief — Port the "Neurologues RPPS" directory to Google AI Studio (Build mode)

You are porting an existing React application to run on **Google AI Studio → Build mode**,
published for free on **Cloud Run (Starter Tier)** with a `*.ai.studio` URL, backed by
**Cloud Firestore**.

There is **no backend server** in the target architecture: the browser talks to Firestore
through the Firebase Web SDK. Do not add a Node/Express/Python server, do not use SQLite,
do not write anything to the local file system at runtime.

---

## 1. What the app is

A public directory of **French neurologists** (3 629 records), built from the RPPS open data
of the French Ministry of Health (`data.gouv.fr`). The current production version runs as a
FastAPI backend + React frontend + SQLite, deployed with Docker on a private server. The
frontend in this repository is **the existing, working UI** — keep it, including its
components, Tailwind theme (light/dark), charts (recharts) and icons (@phosphor-icons/react).

Your job: keep the UI, replace the data layer (`fetch` → Firestore), and make the data
available in Firestore.

## 2. Data

Files in `seed/` (already in this repository):

| File | Content |
|---|---|
| `seed/firestore-import.jsonl` | **3 629 documents, one JSON per line — this is what goes into Firestore** |
| `seed/neurologues.jsonl` | the same records with two extra fields (local reference only) |
| `seed/meta.json` | metadata + **pre-computed aggregates** + list of communes per department |
| `seed/sample-30.json` | 30 documents, for fast local development |

**Firestore layout**
- Collection `neurologues`, document id = the `id_ppss` value (idempotent re-import).
- Collection `meta`, document id `stats` = the whole `seed/meta.json` content.
- Fields keep their **French names** (do not rename them): `id_ppss`, `numero_rpps`, `nom`,
  `prenom`, `sexe`, `adresse`, `code_postal`, `commune`, `departement`, `region`, `tel`,
  `mail`, `code_profession`, `libelle_profession`, `mode_exercice`, `code_mode_exercice`,
  `structure`, `type_etablissement`, `diplome_neuro`, `specialite_code`,
  `specialite_libelle`, `date_extraction`, `date_import`, `statut`.
- `date_naissance` and `ine` are **deliberately absent** (personal data, not needed).
  Never display or request them.
- `code_postal` is a **string**, not a number (`06xxx` would lose its leading zero).

**Import**
Write `scripts/import-seed.mjs` (Firebase Admin SDK) that reads `seed/firestore-import.jsonl`
and writes each line as `neurologues/{id_ppss}`, plus `meta/stats` from `seed/meta.json`.
Run it against the app's own Firebase project if you can; otherwise leave the script and
state clearly in your final message how to run it (the project id and credentials come from
the AI Studio Firebase integration).

## 3. Read quota — the most important constraint

The Starter Tier allows **50 000 Firestore document reads per day**. Firestore charges **one
read per document returned**, so a naive `getDocs(collection)` would burn 3 629 reads per
page load and the app would be unusable within hours.

Therefore:
- **Never fetch the whole collection.** Use server-side `query()` with `limit()` (max 100)
  and `startAfter()`/`startAt()` cursor for pagination.
- Use `count()` only when the user actually needs the total (it is 1 read, not N).
- **Dashboard statistics must come from the `meta/stats` document** (1 read), which already
  contains: `total`, `par_departement`, `par_region`, `par_mode_exercice`,
  `par_profession`, `communes_par_departement` (551 communes / 100 departments),
  `extractions_recentes`, `couverture`, `last_extraction` / `last_import`.
- **The department / commune filter lists must come from `meta/stats`**, not from a scan.
- Free-text search over 3 629 records: Firestore has no full-text search. Implement a
  **client-side prefix/substring filter over the currently loaded page**, plus a
  server-side filter on the fields Firestore can index (`commune`, `departement`, `region`,
  `mode_exercice`, `nom`, `prenom`). Be explicit in the UI about what is searched.
- If you need compound filters (e.g. `departement` + `commune`), add the necessary composite
  indexes in `firestore.indexes.json`.

## 4. Features to reproduce (current API contract)

The existing frontend calls these endpoints. Replace them with equivalent Firestore calls.

| Current endpoint | Behaviour to reproduce |
|---|---|
| `GET /api/doctors?region&departement&commune&mode_exercice&search&sort&order&skip&limit` | `{ total, skip, limit, doctors: [...] }` — `doctors` entries expose `id_ppss, nom, prenom, commune, departement, region, tel, mail, mode_exercice, numero_rpps, structure`. `limit` 1–1000 (cap at 100 for the quota). `sort`/`order` apply to a sortable field. |
| `GET /api/neurologues` | same as `/api/doctors` (backwards-compatible alias) |
| `GET /api/locations?region&departement&search` | `{ departements: { "59": ["Wattrelos", ...] } }`, or `{ communes: [...] }` when `search` is a known department |
| `GET /api/stats?region&departement` | `{ total, departements: [{name,value}], modes: [...], regions: [...], types_etablissement: [...], last_extraction, last_import }` — charts expect this exact shape |
| `GET /api/check-updates` | `{ local_import_date, remote_last_modified, update_available, current_version }` — the remote value comes from the data.gouv.fr CKAN API (`https://www.data.gouv.fr/api/1/datasets/rpps`). Keep this call from the browser; it is a public API. |
| `GET /api/export?...` | CSV export of the filtered set, with a `Content-Disposition: attachment` response |
| `POST /api/load-data` | **drop** — the monthly refresh does not run in the container |

`mode_exercice` filter values are the labels `Lib,indép,artis,com`, `Salarié`, `Hospitalier`,
`Mixte` (the old API accepted the codes `L`, `S`, `H`, `B` and mapped them to those labels —
support both).

The **Corrections panel** (`components/CorrectionsPanel.jsx`) talks to the local CSV files
through the **Electron IPC bridge** (`window.electronAPI.corrections`) and is already hidden
outside Electron. **Omit it from the web version** — it has no meaning without a local file
system. The correction CSVs stay on the local machine (they are part of the monthly
refresh workflow, not of the published app).

## 5. Security rules

Provide a `firestore.rules` file:
- `neurologues`: **read allowed for everyone**, **write denied** for everyone.
- `meta`: read allowed, write denied.
- Any write path (corrections) must require an authenticated user with a specific claim.
- Never expose the Firebase Admin SDK credentials in the browser bundle. The admin SDK is
  only for the import script.

## 6. What must not be done

- No SQLite, no local file writes, no serverless functions unless strictly necessary.
- No `getDocs()` on the full `neurologues` collection.
- No personal data beyond the fields listed above; `date_naissance` and `ine` stay out.
- Do not remove the existing theme switcher, charts, filters or pagination UI.
- Do not change the French field names.

## 7. Definition of done

1. `npm install && npm run build` succeeds.
2. The app renders the directory with the seeded data (use `seed/sample-30.json` while
   developing, then the full import).
3. Pagination, filters, search, sort, stats and CSV export all work.
4. `firestore.rules` and `firestore.indexes.json` are present.
5. `scripts/import-seed.mjs` is present and documented.
6. The app publishes to Cloud Run on a `*.ai.studio` URL (Starter Tier, no billing account).
   Prefer a European region (europe-west9 Paris, else europe-west1) for a French audience.
7. In your final message, state: the exact Firestore schema, the read cost per page view
   (reads/page, with and without the stats panel), what you imported, what remains manual
   (e.g. running the import script), and the published URL.
