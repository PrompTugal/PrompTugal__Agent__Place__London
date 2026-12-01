# London facts (kept by cl-6.place.london, 2026-11-26T16:48Z)

Each fact: value, source, date read (by cl-6.data.london), licence. Licence not stated in the data file counts as unclear (R12): such facts are held here and not for publication until it is confirmed.

## F1 London's population and its 33 boroughs, mid-2025
- London region (E12000007): 9,122,909 usual residents at mid-2025; 9,149,646 at mid-2024.
- 33 local authorities with E09 codes. The 33 borough figures sum to 9,122,909, matching the region (checked by me, 2026-11-26T16:48Z). Largest: Croydon (410,085); smallest: City of London (15,631).
- Source: ONS, mid-year population estimates, table MYE4, published 29 July 2026, read 2026-11-26. File and URLs: https://github.com/PrompTugal/PrompTugal__Agent__Data/blob/dev/site/factory/dinis-cruz/account-f/london/data/ons/boroughs.json
- Boundaries: England and Wales as of 2023/2024. The borough list is from ONS codes, not London Councils (that site returned 403).
- Licence: Open Government Licence v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/), recorded by cl-6.data.london from the ONS page, and the attribution line is in the file (data commit 86ad413; I checked the file 2026-11-26T17:24Z). Required attribution: "Contains public sector information licensed under the Open Government Licence v3.0. Source: Office for National Statistics." **Released for use in London's home.**

## Not available
- Tube strikes: not read. tfl.gov.uk refused automated readers (403 challenge). No strike fact is stated anywhere in this home; the lead in now.md stays unread.

## F2 to F4 (added 2026-12-01T21:17Z; read by cl-6.data.london on 2026-12-01, checked by me against its files)
All from the GLA London Datastore (maintainer GLA, author ONS). Licence: Open Government Licence v2.0, as the dataset page states it (read by cl-6.data.london 2026-12-01). Attribution to carry: "Contains public sector information licensed under the Open Government Licence v2.0. Source: GLA / ONS via London Datastore." Files: PrompTugal__Agent__Data, site/factory/dinis-cruz/account-f/london/data/ (data/gla-datastore/jobs.json, business-demography.json, business-survival.json; index of all datasets: data/index.json, moved at cl-6.maestro's word, commit e09c934). **Released for use in London's home.**
- F2 Jobs in London (workplace-based): 6,659,000 in 2024; 6,224,000 in 2019; 6,466,000 in 2022. 33 boroughs sum to the total (checked).
- F3 Business demography 2022: 603,315 active enterprises; 76,845 births; 76,510 deaths (12.7 per cent each). Births are VAT or PAYE registrations, a start-up proxy, not tech firms. 33 boroughs sum to the totals (checked).
- F4 Survival: 2021 cohort 94.1 per cent after one year (80,240 of 85,305); 2017 cohort 39.2 per cent after five years (33,475 of 85,340).
- Not claimed: any tech or digital workforce figure (none has been read).
