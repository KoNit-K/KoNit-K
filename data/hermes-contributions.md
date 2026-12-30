# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-30T12:22:07Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`ce83d7d1db9ca569cdf5137d5a94a560175f9f4e`](https://github.com/NousResearch/hermes-agent/commit/ce83d7d1db9ca569cdf5137d5a94a560175f9f4e).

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

- Completed history pages: 1004; declared history total: 100,372; independent Git ancestry: 100,372 commits.
- Resolved author records: 100,369; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 100,372 reachable commits.
- Initial GraphQL history: 100,369 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 98,418; no linked account on 1,951. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,570; unlinked author entries: 2,600.
- Linked account-commit credits: 106,605; accounts: 6,957. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 1011; reported query cost: 1011; remaining rate-limit points: 4240.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **452** · verified primary: **338** · verified coauthor-only: **114**.

Complete total: **452–455** · complete custom rank: **#18–20** · rank determined: **no**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 38,872 | 120 | 38,992–38,995 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 7,578 | 81 | 7,659–7,662 |
| 3 | #3 | [c2h5oh](https://github.com/c2h5oh) | 5,075 | 13 | 5,088–5,091 |
| 4 | #4 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 2,488 | 995 | 3,483–3,486 |
| 6 | #6 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,754 | 163 | 2,917–2,920 |
| 7 | #7–8 | [claude](https://github.com/claude) | 36 | 2,374 | 2,410–2,413 |
| 8 | #7–8 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,610 | 11 | 1,621–1,624 |
| 10 | #10–11 | [liuhao1024](https://github.com/liuhao1024) | 729 | 181 | 910–913 |
| 11 | #10–11 | [ghgoodreau](https://github.com/ghgoodreau) | 902 | 6 | 908–911 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 782 | 5 | 787–790 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 722 | 25 | 747–750 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 634 | 13 | 647–650 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 600 | 7 | 607–610 |
| 16 | #16 | [helix4u](https://github.com/helix4u) | 482 | 22 | 504–507 |
| 17 | #17 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 469 | 11 | 480–483 |
| 18 | #18–20 | [KoNit-K](https://github.com/KoNit-K) | 338 | 114 | 452–455 |
| 19 | #18–20 | [github-actions[bot]](https://github.com/github-actions[bot]) | 13 | 438 | 451–454 |
| 20 | #18–20 | [fangliquanflq](https://github.com/fangliquanflq) | 377 | 73 | 450–453 |
| 21 | #21 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 97 | 429–432 |
| 22 | #22 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 23 | #23 | [xxxigm](https://github.com/xxxigm) | 328 | 39 | 367–370 |
| 24 | #24 | [Adolanium](https://github.com/Adolanium) | 348 | 9 | 357–360 |
| 25 | #25 | [jonpol01](https://github.com/jonpol01) | 309 | 41 | 350–353 |
| 26 | #26–27 | [itpartypattaya](https://github.com/itpartypattaya) | 274 | 0 | 274–277 |
| 27 | #26–27 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 28 | #28 | [100yenadmin](https://github.com/100yenadmin) | 256 | 9 | 265–268 |
| 29 | #29 | [dokterdok](https://github.com/dokterdok) | 240 | 20 | 260–263 |
| 30 | #30–31 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 31 | #30–31 | [cursoragent](https://github.com/cursoragent) | 43 | 172 | 215–218 |
| 32 | #32 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 33 | #33 | [dskwe](https://github.com/dskwe) | 159 | 34 | 193–196 |
| 34 | #34 | [afourniernv](https://github.com/afourniernv) | 189 | 0 | 189–192 |
| 35 | #35 | [kokhlo](https://github.com/kokhlo) | 141 | 42 | 183–186 |
| 36 | #36 | [briandevans](https://github.com/briandevans) | 160 | 14 | 174–177 |
| 37 | #37 | [Finn763](https://github.com/Finn763) | 129 | 35 | 164–167 |
| 38 | #38 | [geoza2000](https://github.com/geoza2000) | 146 | 0 | 146–149 |
| 39 | #39 | [LeonSGP43](https://github.com/LeonSGP43) | 109 | 33 | 142–145 |
| 40 | #39–40 | [chelsealong](https://github.com/chelsealong) | 123 | 16 | 139–142 |
| 41 | #41–42 | [webtecnica](https://github.com/webtecnica) | 92 | 42 | 134–137 |
| 42 | #41–42 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 43 | #43 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 25 | 118–121 |
| 44 | #44–45 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 45 | #44–45 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 110 | 0 | 110–113 |
| 46 | #45–46 | [686f6c61](https://github.com/686f6c61) | 87 | 20 | 107–110 |
| 47 | #46–47 | [salch-cred](https://github.com/salch-cred) | 85 | 19 | 104–107 |
| 48 | #48–49 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 13 | 100–103 |
| 49 | #48–50 | [Sahil-SS9](https://github.com/Sahil-SS9) | 90 | 9 | 99–102 |
| 50 | #48–51 | [apoapostolov](https://github.com/apoapostolov) | 96 | 1 | 97–100 |
| 51 | #49–51 | [dyiapanis](https://github.com/dyiapanis) | 96 | 0 | 96–99 |
| 52 | #52–54 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 53 | #52–54 | [Froraut](https://github.com/Froraut) | 53 | 38 | 91–94 |
| 54 | #52–54 | [beardthelion](https://github.com/beardthelion) | 81 | 9 | 90–93 |
| 55 | #55 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 56 | #55–58 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 57 | #56–58 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 73 | 8 | 81–84 |
| 58 | #56–58 | [rewbs](https://github.com/rewbs) | 78 | 2 | 80–83 |
| 59 | #58–60 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 60 | #59–61 | [anpicasso](https://github.com/anpicasso) | 68 | 8 | 76–79 |
| 61 | #59–63 | [ehz0ah](https://github.com/ehz0ah) | 66 | 8 | 74–77 |
| 62 | #60–63 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 63 | #61–63 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 64 | #64–68 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 65 | #64–68 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 66 | #64–69 | [KeyArgo](https://github.com/KeyArgo) | 64 | 1 | 65–68 |
| 67 | #64–70 | [kouyichi](https://github.com/kouyichi) | 57 | 7 | 64–67 |
| 68 | #64–70 | [nftpoetrist](https://github.com/nftpoetrist) | 57 | 7 | 64–67 |
| 69 | #64–72 | [catduckgnaf](https://github.com/catduckgnaf) | 63 | 0 | 63–66 |
| 70 | #66–73 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 71 | #67–76 | [abundantbeing](https://github.com/abundantbeing) | 59 | 2 | 61–64 |
| 72 | #67–76 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 73 | #69–77 | [TarasShyn](https://github.com/TarasShyn) | 60 | 0 | 60–63 |
| 74 | #70–79 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 75 | #70–79 | [necoweb3](https://github.com/necoweb3) | 51 | 8 | 59–62 |
| 76 | #70–79 | [olric3015](https://github.com/olric3015) | 59 | 0 | 59–62 |
| 77 | #71–79 | [metamindedu](https://github.com/metamindedu) | 56 | 2 | 58–61 |
| 78 | #73–81 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 79 | #73–81 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 53 | 4 | 57–60 |
| 80 | #77–86 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 3 | 55–58 |
| 81 | #77–86 | [Xipong](https://github.com/Xipong) | 49 | 6 | 55–58 |
| 82 | #78–88 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 1 | 54–57 |
| 83 | #78–88 | [pierrenode](https://github.com/pierrenode) | 41 | 13 | 54–57 |
| 84 | #80–91 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 8 | 53–56 |
| 85 | #80–91 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 86 | #80–91 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 87 | #80–93 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 88 | #80–93 | [whyyagswhy](https://github.com/whyyagswhy) | 37 | 15 | 52–55 |
| 89 | #82–95 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 90 | #82–95 | [pefontana](https://github.com/pefontana) | 50 | 1 | 51–54 |
| 91 | #82–95 | [sprmn24](https://github.com/sprmn24) | 44 | 7 | 51–54 |
| 92 | #84–97 | [IAvecilla](https://github.com/IAvecilla) | 48 | 2 | 50–53 |
| 93 | #84–97 | [srojk34](https://github.com/srojk34) | 45 | 5 | 50–53 |
| 94 | #87–97 | [Frowtek](https://github.com/Frowtek) | 44 | 5 | 49–52 |
| 95 | #87–97 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 96 | #89–97 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 97 | #89–97 | [ooiuuii](https://github.com/ooiuuii) | 41 | 7 | 48–51 |
| 98 | #96–101 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 99 | #96–101 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 100 | #98–102 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
