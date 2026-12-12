# 2026 General Election (Nov 3, 2026) — Official Results Collection Status

Collected 2026-12-09 (25 counties) + 2026-12-12 (16 more). Official/certified files only;
provenance per file in `manifest.csv`.

## Collected — 41 of 62 counties
Albany, Allegany, Bronx (NYC), Cattaraugus, Chautauqua, Clinton, Columbia, Dutchess, Erie,
Franklin, Fulton, Greene, Hamilton, Herkimer, Kings (NYC), Lewis, Livingston, Madison, Monroe,
New York (NYC), Niagara, Oneida, Onondaga, Ontario, Orange, Orleans, Oswego, Putnam, Queens (NYC),
Rensselaer, Richmond (NYC), Rockland, Saratoga, Schoharie, Schuyler, Seneca, St. Lawrence, Sullivan,
Tioga, Warren, Westchester.

NYC: 442 certification CSVs (221 Recap county-level + 221 EDLevel precinct-level) in
`NYC 2026 General ED Level/` — "Statement and Return Report for Certification" attested 2026-12-01.

Dec 12 additions:
- Albany 4 files via albanycountyny.gov + content.civicplus.com (Cloudflare gate no longer applied; PDFs 2026-12-03).
- Herkimer 1 file ("Official Results", run 11/25/2026, 176/176 precincts).
- Schuyler 4 files (DocumentCenter 16786–16789, post-recanvass run 11/20/2026; election-night file deleted by county).
- Hamilton 3 files (post-canvass 11/25/2026; county never prints certification language — see note below).
- Fulton 1 tally PDF (created 2026-12-01; 2026 file lacks the "Official" header the 2025 file had).
- Onondaga 2 files via ResultsCaster API (ongov.resultscaster.com/api → hubdocs blob; isOfficialTally=true, released 11/24/2026).
- Warren 3 files from county site incl. signed certification PDF (warrencountyny.gov/boe/election/2026results).
- Niagara 6 files via vic.ntsdata.com public export API (vicapi.azurewebsites.net, "OFFICIAL RESULTS" banner, updated 11/24/2026).
- Lewis 3 files same VIC export (updated 11/18/2026).
- Orange 2 CSVs compiled from Enhanced Voting public API (isOfficialResults=true, 340/340 EDs; EV posted no report blobs).
- Erie 1 canvass book xlsx via elections.erie.gov (needs cookie jar for redirect; modified 11/25/2026).
- NYC 442 files as above.

Note: Hamilton PDFs carry no explicit status word (same as 2025 accepted files); Schuyler 2026 files
lack the "Official Results" title page their 2022 counterparts used — both are post-recanvass runs,
kept on precedent; flag if stricter evidence is required.

## Not collected — 21 counties
- **Cloudflare/403 to non-browser clients (browser pass needed):** Cayuga, Chenango, Delaware,
  Genesee, Schenectady, Tompkins, Washington, Yates. Also Suffolk (apps2 eleres frameset is now
  cf-challenged; EV portal unofficial pending recount) and Wyoming/Ulster/Montgomery/Nassau (below).
- **EV certified but portal-only (isOfficialResults=true, zero report blobs):** Chemung (asOf
  2026-12-08), Jefferson (asOf 2026-11-20; county-site certification URL now 404 — recheck).
- **EV official=false, still unofficial:** Wayne (asOf 2026-11-26), Steuben (asOf 2026-11-24).
- **Official posted but not fetchable without a browser:** Broome — broomevotes.com/post/
  2026-general-election-results has "2026 General Official Results" PDF (1.48MB) + xlsx (620KB) in
  Wix file-upload widgets whose hrefs are client-side only (not in SSR/warmup/any blog API tried).
- **Nothing posted found:** Cortland (results pages behind CivicPlus sign-in wall), Otsego,
  Montgomery (site does not respond at all), Essex (host down; likely file
  https://www.co.essex.ny.us/ElectionArchive/General20261103.pdf once host returns), Ulster
  (regenerated District Results 12/03 but no official-labeled chart posted), Nassau + Wyoming
  (still labeled Unofficial).

## Useful API discoveries (for future passes)
- ResultsCaster portals: `https://{sub}.resultscaster.com/api/` — `resultscasts` list (isOfficialTally),
  `resultsreleasepackages/archived` (documentId, virtualSlug), `resultsreleases/{slug}/items`
  (attachmentBlobAddress → hubdocs.blob.core.windows.net). No auth.
- NTS/VIC (Niagara/Lewis): `https://vicapi.azurewebsites.net/api/` (from runtime-config.js) —
  `/SummaryResult/publicexport?countyId={Name}&electionId={id}&format=pdf|xlsx&detail=summary|district`
  returns OFFICIAL-banner reports; `/County/getallcounties`, `/SummaryResult/getenrelection` list.
  Back off 1–2 min on 429.
- Tompkins (ungated): `https://electionhistory.tompkinscountyny.gov/api/graphql_pr` (GraphQL; no 2026
  general in DB yet).
- Wix sites (Broome): file-widget URLs are client-side only; needs browser+base64 extraction.
