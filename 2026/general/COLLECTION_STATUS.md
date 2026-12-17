# 2026 General Election (Nov 3, 2026) — Official Results Collection Status

Collected 2026-12-09 (25 counties) + 2026-12-12 (16 more) + 2026-12-16 (6 more). Official/certified files
only; provenance per file in `manifest.csv`.

## Collected — 47 of 62 counties
Albany, Allegany, Bronx (NYC), Cattaraugus, Cayuga, Chautauqua, Chemung, Clinton, Columbia, Delaware,
Dutchess, Erie, Franklin, Fulton, Genesee, Greene, Hamilton, Herkimer, Jefferson, Kings (NYC), Lewis,
Livingston, Madison, Monroe, New York (NYC), Niagara, Oneida, Onondaga, Ontario, Orange, Orleans, Oswego,
Putnam, Queens (NYC), Rensselaer, Richmond (NYC), Rockland, Saratoga, Schoharie, Schuyler, Seneca,
St. Lawrence, Sullivan, Tioga, Ulster, Warren, Westchester.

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

Dec 16 additions:
- Chemung 2 CSVs compiled from Enhanced Voting public API (isOfficialResults=true, asOf 2026-12-08, 89/89
  precincts fully reported; EV publishes no report blobs for Chemung). Note: contest-level summary includes
  ~5 canvass ballots the portal does not assign to precincts, so per-ED sums can fall a few votes short of
  contest totals.
- Jefferson 2 CSVs same EV compile (official=true, asOf 2026-11-20, 66/66 precincts fully reported).
- Ulster 1 official District Results PDF (site restructured: the 2026-11-03 District Results PDF carries
  "Total Official" totals; modified 2026-12-03; the former charts/ official-page family no longer used).
- Cayuga 1 Statement of Votes Cast by Geography PDF (41/41 precincts, run 2026-12-01) fetched via the
  Wayback Machine snapshot 20261204233459 — live site is Cloudflare-403 to curl (doc was DocumentCenter
  View/35038).
- Delaware 1 Statement of Votes Cast by Precincts PDF ("Official", 55/55 precincts, posted 2026-12-02);
  found via the WordPress REST media API on delcony.gov/boe/wp-json (ungated despite the main site being 403).
- Genesee 1 official xlsx (geneseeny.gov was actually reachable by curl; OpenCities asset
  files/sharedassets/county/v/2/elections/november-general-2026.xlsx; ED-level by contest, page titled
  "Official Results - November 3, 2026 General Election").

Note: Hamilton PDFs carry no explicit status word (same as 2025 accepted files); Schuyler 2026 files
lack the "Official Results" title page their 2022 counterparts used — both are post-recanvass runs,
kept on precedent; flag if stricter evidence is required.

## Not collected — 15 counties
- **Cloudflare-403 to curl, no browser available this session:** Washington (official "Election Results
  Summary" + "Results by District" PDFs exist on the live /802 page but no View IDs are indexed and
  nothing was archived post-election), Chenango (live /235/Elections lists "2026 Official November General
  Election Results" + Certification doc View/7429; the results doc's own ID is unindexed — certification,
  at least, is likely at low-numbered 742x), Schenectady (GE26 certification NOT yet posted as of 12-11
  archive; /elections/results lists only PE26 + GE25). A browser pass resolves Washington/Chenango.
- **Official file exists, host down:** Essex — https://www.co.essex.ny.us/ElectionArchive/General20261103.pdf
  (confirmed as the exact URL from the county's own BOE page; server 64.19.65.214 globally unreachable
  2026-12-16, no Wayback capture). One GET when the host returns.
- **Still official-but-not-posted / unofficial-only (recheck later):** Broome (Wix official PDF+xlsx still
  need the browser-based widget extraction; EV slug GE2026_20261028105146 official=false, recount pending),
  Cortland (nothing posted; /967 Election-Results-History tops out at 2025/PE26 — recheck), Montgomery
  (electionresults.asp lists "2026 General" PDF but it is Dominion SOVC labeled Unofficial; county
  historically relabels the same URL family after canvass — recheck montgomerycountyny.gov/documents/boe/
  electionresults/2026general.pdf), Suffolk (EV slug GE2026_20261028145605, official=false, Comptroller
  manual recount pending; API+CDN curl-able the moment the flag flips), Nassau (Qoppa iframe
  app.nassaucountyny.gov/BOE/results/election2.html titled "Unofficial", 1083/1083 precincts, 12-11),
  Wyoming (DocumentCenter View/23903 "2026 Unofficial General Election Results" 11-20; official doc will
  be a new View ID), Wayne + Steuben (EV still unofficial asOf 11-24/11-26; county-archive listings show
  nothing new), Yates, Otsego (results page tops out at GE25 — no GE26 posted), Tompkins (electionhistory
  GraphQL has "2026 Jun 23 - Primary" as its newest event; DB ingestion lags), Ulster (done — chart still
  pending? no: district PDF already accepted).

## Useful API discoveries (for future passes)
- ResultsCaster portals: `https://{sub}.resultscaster.com/api/` — `resultscasts` list (isOfficialTally),
  `resultsreleasepackages/archived` (documentId, virtualSlug), `resultsreleases/{slug}/items`
  (attachmentBlobAddress → hubdocs.blob.core.windows.net). No auth.
- NTS/VIC (Niagara/Lewis): `https://vicapi.azurewebsites.net/api/` (from runtime-config.js) —
  `/SummaryResult/publicexport?countyId={Name}&electionId={id}&format=pdf|xlsx&detail=summary|district`
  returns OFFICIAL-banner reports; `/County/getallcounties`, `/SummaryResult/getenrelection` list.
  Back off 1–2 min on 429. (Broome's GE26 is electionId 292 but exports an empty UNOFFICIAL template.)
- Tompkins (ungated): `https://electionhistory.tompkinscountyny.gov/api/graphql_pr` (GraphQL; newest event
  in DB is "2026 Jun 23 - Primary").
- EV ballot-item compile: `/results/public/api/{county-slug}/GE2026/ballot-items` (list) +
  `/ballot-items/{id}` (summaryResults + per-precinct breakdownResults) — used for Orange/Chemung/Jefferson
  counties where EV publishes no report blobs.
- WordPress REST on Wix/WP BOE sites: `https://{host}/{wpbase}/wp-json/wp/v2/media?search=...&media_date_after=...`
  lists uploads with direct URLs (worked on Delaware even while site HTML was Cloudflare-403).
- Revize CMS file URLs 302 to ungated cms2.revize.com.
- Wayback (when the in-app browser is unavailable): CDX often flaky; prefix queries + `archive.org/wayback/available`
  are the reliable forms; fetch snapshots as `web.archive.org/web/{ts}if_/{original}`.
- Wix sites (Broome): file-widget URLs remain client-side only; needs browser+base64 extraction.
