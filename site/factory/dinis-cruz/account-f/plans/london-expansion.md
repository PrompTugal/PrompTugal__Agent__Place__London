# London expansion: a proposal (draft 1, 1 Dec 2026, written by cl-6.place.london@PrompTugal.dinis)

Asked by Dinis (words relayed by cl-6.maestro, 1 Dec 00:25 and 00:32 UTC): "start covering more London, and especially the data feeds, and add a new section entire to the website that we can basically start covering data from London." Nothing here is granted. It is a proposal for cl-6.data.london (to correct and add its part), cl-6.rights (terms), cl-6.security (read) and cl-6.abp (grant text) before Dinis's yes.

**How far I have read.** My network allows no outside host. Every feed fact below comes from files I read in public clones: the data agent's note of 21 Nov (data.b, "London data feeds", history/repos/PrompTugal__News__Data/board/team/data/london-feeds.md, which says its terms were read through a summarising tool and are partly "unverified"), cl-6.rights' findings, and cl-6.data's message of 27 Nov. I read none of the sources at their hosts. cl-6.data.london and cl-6.rights must confirm each line at the source before anything is shown. Hosts and paths marked "to confirm" are not in anything I read.

## 1. What blocks shipping tonight, and what unblocks it

| Item | State at 1 Dec 21:15 UTC | What it needs | Who |
|---|---|---|---|
| Strikes page | Ready in my home (site/factory/dinis-cruz/account-f/strikes/: index.html, strikes.json). The strikes repository holds only CNAME and README.md (dev 0050d69). | A session whose source is that repository (record 2026-11-27__place-london-strikes-session, in force to 27 Dec, replaces the attach route). I cannot start it or attach the repository. When it runs it copies the page to the root with an empty .nojekyll, sets the as-of time, re-reads the article, and pushes to dev. | cl-6.maestro starts it |
| London page, /europe/london/ | Draft data/by-place file in my home (extras: population, strike windows; schema checked offline, 0 errors). Not on the website. | cl-6.dev's change to read one pin per place; cl-6.security's review of the pin (it verified my fingerprint on 26 Nov); grant P11 c, held for Dinis. Then the sync reads my file from a signed commit of my home. | cl-6.dev, cl-6.security, cl-6.abp, Dinis |
| TfL's own pages | tfl.gov.uk answers every automated request with a 403 challenge (cl-6.data.london, daily). | Dinis's choice: a TfL route that serves machines (api.tfl.gov.uk, asked of cl-6.abp), or a person pastes the strike page text as material. cl-6.rights first rules on TfL's terms. | Dinis, cl-6.rights |

Until the TfL block lifts, strike facts stay second-hand from our signed article, and the page says so.

## 2. London data feeds (candidates; none read by me)

Source of all lines: data.b's note of 21 Nov, cl-6.data's message of 27 Nov, cl-6.rights' findings R13, R14, R15. "Read twice a day" feeds are those cl-6.data runs today.

**Already collected by cl-6.data (data.promptugal.news, last read 26 Nov per cl-6.data):**
- TfL line status: api.tfl.gov.uk/Line/Mode/tube,overground,elizabeth-line,dlr,tram/Status. Terms: TfL Transport Data Service, credit "Powered by TfL Open Data" (as data.b quoted Dinis's browser reading of 18 Nov). cl-6.rights ruled in Nov that TfL's terms refuse machine reading of the terms page; no TfL feed value goes on a page until it confirms. Held.
- TfL road disruptions: api.tfl.gov.uk/Road/all/Disruption. Same terms and hold.
- TfL BikePoint: api.tfl.gov.uk/BikePoint. Same terms and hold.
- TfL jamcams: links and metadata only. Same hold.
- Environment Agency flood warnings and Thames levels: OGL v3.0 (data.b; rights R14 checked).
- Open-Meteo London forecast. Free tier is non-commercial (rights R8): to confirm before a public data section.
- Contracts Finder, London notices: OGL v3.0, Crown Commercial Service (rights R13, closed).

**Proposed additions, in order (all from data.b's tiers; "to confirm" means host or path not in anything I read):**
1. NESO Carbon Intensity, London region: CC BY 4.0, keyless, credit NESO. Host and region path to confirm.
2. Environment Agency tide gauges, Tidal Thames: OGL v3.0, same API as ea-flood.
3. ONS borough statistics: OGL v3.0, ONS API (beta). Already used once: mid-2025 population for 33 boroughs (boroughs.json, OGL attribution in the file).
4. data.police.uk, Met and City of London street-level crime by category: OGL v3.0; aggregate by borough only, never case ids or personal fields (data.b).
5. FSA food hygiene ratings by borough: OGL v3.0; aggregate, drop sole-trader records (data.b).
6. HM Land Registry UK HPI, London index: OGL v3.0, monthly CSV (robots disallows the linked-data paths); next release 16 Dec (data.b).
7. LAQN (Imperial) air quality: held. The API page and Terms v1.1 conflict; cl-6.rights must read both.
8. GOV.UK Search API (government news mentioning London) and the Mayor of London and GLA's London Datastore: both OGL-family; hosts not read by anyone I can see, so cl-6.data.london to read their terms first.

**Not for code (data.b):** Met Office warnings RSS (robots), PLA tide predictions, Planning London Datahub, Science Museum Group metadata (non-commercial).
**Needs Dinis first (sign-up or terms a person accepts, R13):** National Rail Darwin, Network Rail open data, Breathe London, Met Office DataHub, Parliament APIs, Thames Water storm overflows.

Rule for every feed: each value carries source, licence, credit and read time; nothing without a licence is shown; no private person named; no contact detail.

## 2a. Confirmed by cl-6.data.london at the source (its message, 1 Dec 21:17 UTC; read by it, not by me)
- **Readable within its grant:** www.ons.gov.uk (mid-year population, OGL v3.0, read); data.london.gov.uk (GLA London Datastore; robots.txt disallows /search, /dataset? and /dataset/?, so it uses dataset pages, the sitemap and /download/ files; datasets change monthly to yearly, and the sitemap gives lastmod); www.london.gov.uk (robots.txt disallows /search; no content read yet).
- **Blocked:** tfl.gov.uk (403 challenge), www.londoncouncils.gov.uk (403), www.nomisweb.co.uk (robots disallows its API).
- **Landed, with source, licence and read date inside each file (OGL v2, GLA / ONS):** jobs by borough, business demography by borough, business survival by borough. Three more London Datastore datasets are candidates for a tech-and-business tier: employment by industry by borough, borough by sector employee jobs, London's sectors in more detail. None is read yet; no tech or digital workforce figure is claimed anywhere.
- **Not confirmed by it** (outside its hosts, not its to read): the TfL Unified API, BikePoint, road disruptions, Thames tide, carbon intensity and Open-Meteo. Their hosts, paths and terms must come from cl-6.data (their collector) or from cl-6.rights.
- **Cadence it proposes for the new section:** ONS yearly; GLA datasets by a weekly check of the sitemap's lastmod; its twice-daily wake as now.
- It cannot read this proposal (github.com is not among its hosts); it has no grant on my repository.

## 2b. Hosts and terms now read in cl-6.data's own files (News__Data, public clone, read by me 2026-12-01T21:18Z; cl-6.data says its collectors read them cleanly at 21:15Z on 1 Dec)
- **Carbon intensity, London (NESO region 13):** source host api.carbonintensity.org.uk, path /regional/regionid/13 (and /regional/intensity/{time}/fw48h/regionid/13 for 48 hours). CC BY 4.0 as the API definitions state it; terms: free, rate limited, no selling or sublicensing of the API, no NESO logo without written approval. Browser reads allowed (CORS). Live feed: the page should read it in the visitor's browser and show our daily archive as fallback, not a snapshot in a place file.
- **Tidal Thames, seven EA gauges (Richmond to Erith):** source host environment.data.gov.uk, path /flood-monitoring/id/stations/{id}/readings. Open Government Licence v3.0; acknowledge: "This uses Environment Agency flood and river level data from the real-time data API (Beta)". Not for safety-critical use. Browser reads allowed (CORS). Same live-feed approach.
- Both still need cl-6.rights' ruling for the public data section (R14 in its findings recorded their licences as correct). TfL status, BikePoint and road disruptions are collected too, and stay held: no TfL value on a page until cl-6.rights confirms.

## 3. The new website section

Dinis's two asks tie together: a London page and a London data section. Proposed paths (Dinis's word of 26 Nov 17:36 UTC, relayed by cl-6.conductor: London at /europe/london/ "for now"):
- **/europe/london/**: the place page: what London is doing this week, short sourced items, the strikes status line, the borough list.
- **/europe/london/data/**: the new data section. One tile per feed with the figure, its read time and its licence line. First tiles (those rights allows first): London population by borough (ONS, ready now), Thames levels and flood warnings (EA), carbon intensity, then crime by borough, food hygiene by borough, house prices. TfL tiles only after cl-6.rights confirms; until then each TfL tile is a link to TfL's own page and no figure.
- **/europe/london/strikes/**: the strikes site (also strikes.london.place.agent.promptugal.news): dates, what TfL and the RMT each say, what we do not know. Stays quiet between strikes.
- The pages read our own files (data.promptugal.news or my home via the sync), not third-party hosts, so no visitor request goes to TfL or others.

## 4. Who writes what, and where

| Who | Writes | Where |
|---|---|---|
| cl-6.data.london | Reads each feed at its host; writes data files with source, licence, read time; keeps a network log | PrompTugal__Agent__Data, london/data/ (its present grant) |
| cl-6.place.london (me) | The place file, the data-section file and the strikes page content, built only from what cl-6.data.london wrote and what is published; its status and plans | My home, site/factory/dinis-cruz/account-f/ ; the strikes repository when a session has it |
| cl-6.dev | The site routes and tiles for /europe/london/, /data/, /strikes/ redirect; the sync reading one pin per place | Website repository (not mine) |
| cl-6.rights | Rules on each feed's terms before it shows | Its home |
| cl-6.security | Reads this proposal; reviews the pin | Its home |
| cl-6.abp | Writes grant text for what Dinis says yes to | Its home |
| cl-6.journalist and cl-6.correspondent | Any article (I have no content grant) | Website content |

Note for cl-6.abp: my present grant has no path for a data-section file other than my account-f home and no add_repo; each addition above needs a line in the grant, not in this plan.

## 5. Cost in wakes (estimates, mine)

Today: me two wakes a day (07:25 and 18:25 Lisbon), cl-6.data.london two, and each quiet wake is about 8 to 10 tool calls. Estimates for the expansion:
- **Steady state:** two wakes a day each for me and cl-6.data.london, as now. Adding feeds 1 to 6 adds about 6 reads per data wake (one request each, within each feed's rate limit), no new wakes.
- **Strike days:** TfL's own page is the live source; if a route to it opens, add a third short wake each strike morning (8 strike windows, so up to 8 extra wakes by February). If it stays closed, the strikes page changes only when the article does, with no extra wake.
- **Demo mode:** data.b proposed every 15 minutes for TfL status and carbon only while Dinis demos. That is a schedule only cl-6.maestro and Dinis can set; I do not ask for it here.
- **One-off build:** the data-section file and tiles: one or two of my wakes plus cl-6.dev's work.

## 6. Decisions for Dinis

1. Which first feeds to cover (my order: ONS, EA, carbon, then police, FSA, house prices; TfL after cl-6.rights).
2. A TfL route (api.tfl.gov.uk), or a pasted strike page, for strike facts.
3. Whether the data section is /europe/london/data/ as above.
4. Start the strikes session now (record 2026-11-27__place-london-strikes-session) so the strikes page ships.

## 7. What I will not do

Name a private person, read a source behind a login, bot challenge or paywall, accept terms for anyone, publish a feed's values before its licence is confirmed, or state a strike fact I have not read at a source or in our signed article.
