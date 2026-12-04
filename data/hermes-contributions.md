# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-04T05:42:24Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`b84ddd3d83c211413dfca08a2768b920b3cc2145`](https://github.com/NousResearch/hermes-agent/commit/b84ddd3d83c211413dfca08a2768b920b3cc2145).

**Author attribution is incomplete for 3 commits.** Verified totals are lower bounds; unknown contributions have not been assigned to anyone or treated as zero. Complete-count and rank bounds are shown below.

## Method

- Scan the complete unfiltered history of the pinned default-branch head, including merge and empty commits.
- Read every available GitHub `Commit.authors` connection completely, including nested pagination. The first author is primary; the others are coauthors.
- Independently enumerate the exact reachable commit set with Git. Resolved author records and explicitly unresolved SHAs must form a disjoint, complete partition of that set.
- Classify a missing commit as unresolved only when both object-by-oid and full-SHA expression lookups return explicit null objects in valid repository responses. Other errors still fail the run.
- Group linked accounts by stable GitHub user ID. Count each account once per commit SHA; primary authorship takes precedence over coauthorship.
- Include every linked account, including linked bots. Exclude unlinked authors without guessing identities from names or emails; those unlinked entries may include bots.
- Keep verified totals and their competition ranks (1, 2, 2, 4) for sorting. Display complete-rank bounds; ties in verified totals use case-folded login, then stable user ID.
- Resolve account associations afresh on each run. The commit set is pinned; account associations are observed during the scan and can change later.

References: [GitHub Commit.authors and history](https://docs.github.com/en/graphql/reference/commits#commit) · [GitActor.user](https://docs.github.com/en/graphql/reference/git#gitactor) · [generator source](../scripts/update_hermes_contributions.py) · [complete JSON](hermes-contributions.json).

## Completeness and attribution

- Completed history pages: 817; declared history total: 81,615; independent Git ancestry: 81,615 commits.
- Resolved author records: 81,612; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 81,615 reachable commits.
- Initial GraphQL history: 81,612 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 80,006; no linked account on 1,606. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,121; unlinked author entries: 2,144.
- Linked account-commit credits: 86,792; accounts: 6,026. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 824; reported query cost: 824; remaining rate-limit points: 4396.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **436** · verified primary: **329** · verified coauthor-only: **107**.

Complete total: **436–439** · complete custom rank: **#18–19** · rank determined: **no**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 31,807 | 99 | 31,906–31,909 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 6,149 | 68 | 6,217–6,220 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 5 | #5 | [c2h5oh](https://github.com/c2h5oh) | 2,010 | 4 | 2,014–2,017 |
| 6 | #6 | [claude](https://github.com/claude) | 33 | 1,973 | 2,006–2,009 |
| 7 | #7 | [unsupportedpastels](https://github.com/unsupportedpastels) | 1,600 | 54 | 1,654–1,657 |
| 8 | #8 | [BearHuddleston](https://github.com/BearHuddleston) | 1,066 | 572 | 1,638–1,641 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,438 | 9 | 1,447–1,450 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 693 | 166 | 859–862 |
| 11 | #11 | [yoniebans](https://github.com/yoniebans) | 702 | 5 | 707–710 |
| 12 | #12 | [benbarclay](https://github.com/benbarclay) | 682 | 19 | 701–704 |
| 13 | #13 | [ghgoodreau](https://github.com/ghgoodreau) | 661 | 1 | 662–665 |
| 14 | #14 | [jquesnelle](https://github.com/jquesnelle) | 582 | 7 | 589–592 |
| 15 | #15 | [austinpickett](https://github.com/austinpickett) | 511 | 13 | 524–527 |
| 16 | #16 | [github-actions[bot]](https://github.com/github-actions[bot]) | 12 | 438 | 450–453 |
| 17 | #17 | [helix4u](https://github.com/helix4u) | 423 | 22 | 445–448 |
| 18 | #18–19 | [fangliquanflq](https://github.com/fangliquanflq) | 373 | 65 | 438–441 |
| 19 | #18–19 | [KoNit-K](https://github.com/KoNit-K) | 329 | 107 | 436–439 |
| 20 | #20 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 331 | 94 | 425–428 |
| 21 | #21 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 22 | #22 | [xxxigm](https://github.com/xxxigm) | 322 | 38 | 360–363 |
| 23 | #23 | [jonpol01](https://github.com/jonpol01) | 292 | 32 | 324–327 |
| 24 | #24 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 271 | 8 | 279–282 |
| 25 | #24–25 | [Adolanium](https://github.com/Adolanium) | 267 | 9 | 276–279 |
| 26 | #25–26 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 27 | #27 | [dokterdok](https://github.com/dokterdok) | 238 | 19 | 257–260 |
| 28 | #28 | [kvnloo](https://github.com/kvnloo) | 205 | 44 | 249–252 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 216 | 6 | 222–225 |
| 30 | #30–31 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 31 | #30–31 | [cursoragent](https://github.com/cursoragent) | 42 | 171 | 213–216 |
| 32 | #32 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 33 | #33–36 | [kokhlo](https://github.com/kokhlo) | 139 | 42 | 181–184 |
| 34 | #33–36 | [dskwe](https://github.com/dskwe) | 149 | 31 | 180–183 |
| 35 | #33–36 | [itpartypattaya](https://github.com/itpartypattaya) | 180 | 0 | 180–183 |
| 36 | #33–36 | [afourniernv](https://github.com/afourniernv) | 179 | 0 | 179–182 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 157 | 11 | 168–171 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 124 | 35 | 159–162 |
| 39 | #39–40 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 40 | #39–40 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 41 | #41–42 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 114 | 17 | 131–134 |
| 42 | #41–42 | [webtecnica](https://github.com/webtecnica) | 89 | 42 | 131–134 |
| 43 | #43 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 23 | 116–119 |
| 44 | #44 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 45 | #45–46 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 106 | 0 | 106–109 |
| 46 | #45–46 | [686f6c61](https://github.com/686f6c61) | 84 | 20 | 104–107 |
| 47 | #47–48 | [salch-cred](https://github.com/salch-cred) | 82 | 17 | 99–102 |
| 48 | #47–48 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 11 | 98–101 |
| 49 | #49 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 50 | #49–51 | [apoapostolov](https://github.com/apoapostolov) | 88 | 1 | 89–92 |
| 51 | #49–51 | [beardthelion](https://github.com/beardthelion) | 80 | 9 | 89–92 |
| 52 | #50–54 | [Sahil-SS9](https://github.com/Sahil-SS9) | 78 | 8 | 86–89 |
| 53 | #52–55 | [calvinnwq](https://github.com/calvinnwq) | 84 | 0 | 84–87 |
| 54 | #52–55 | [dyiapanis](https://github.com/dyiapanis) | 84 | 0 | 84–87 |
| 55 | #53–56 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 56 | #55–56 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 72 | 8 | 80–83 |
| 57 | #56–57 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 58 | #58–60 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 59 | #58–60 | [ehz0ah](https://github.com/ehz0ah) | 64 | 8 | 72–75 |
| 60 | #58–60 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 61 | #61–63 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 62 | #61–63 | [Froraut](https://github.com/Froraut) | 43 | 23 | 66–69 |
| 63 | #61–63 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 64 | #64–65 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 65 | #64–65 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 66 | #66–67 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 67 | #66–67 | [anpicasso](https://github.com/anpicasso) | 49 | 8 | 57–60 |
| 68 | #66–77 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 69 | #66–77 | [mojomast](https://github.com/mojomast) | 51 | 3 | 54–57 |
| 70 | #66–77 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 71 | #66–77 | [Xipong](https://github.com/Xipong) | 48 | 6 | 54–57 |
| 72 | #68–79 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 0 | 53–56 |
| 73 | #68–79 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 74 | #68–79 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 75 | #68–79 | [nftpoetrist](https://github.com/nftpoetrist) | 46 | 7 | 53–56 |
| 76 | #68–81 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 77 | #68–81 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 7 | 52–55 |
| 78 | #68–84 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 79 | #68–84 | [olric3015](https://github.com/olric3015) | 51 | 0 | 51–54 |
| 80 | #72–86 | [pierrenode](https://github.com/pierrenode) | 39 | 11 | 50–53 |
| 81 | #72–86 | [whyyagswhy](https://github.com/whyyagswhy) | 36 | 14 | 50–53 |
| 82 | #76–86 | [rewbs](https://github.com/rewbs) | 48 | 1 | 49–52 |
| 83 | #76–86 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 84 | #76–86 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 85 | #78–89 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 86 | #78–89 | [kouyichi](https://github.com/kouyichi) | 43 | 5 | 48–51 |
| 87 | #82–94 | [abundantbeing](https://github.com/abundantbeing) | 44 | 2 | 46–49 |
| 88 | #82–94 | [IAvecilla](https://github.com/IAvecilla) | 44 | 2 | 46–49 |
| 89 | #82–94 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 90 | #85–94 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 91 | #85–94 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 92 | #87–96 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 93 | #87–96 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
| 94 | #87–96 | [ooiuuii](https://github.com/ooiuuii) | 39 | 5 | 44–47 |
| 95 | #90–99 | [KeyArgo](https://github.com/KeyArgo) | 41 | 1 | 42–45 |
| 96 | #90–99 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 38 | 4 | 42–45 |
| 97 | #92–102 | [jackulau](https://github.com/jackulau) | 36 | 5 | 41–44 |
| 98 | #92–102 | [soyelmismo](https://github.com/soyelmismo) | 41 | 0 | 41–44 |
| 99 | #92–102 | [wesleysimplicio](https://github.com/wesleysimplicio) | 40 | 1 | 41–44 |
| 100 | #95–109 | [andrexibiza](https://github.com/andrexibiza) | 23 | 16 | 39–42 |
