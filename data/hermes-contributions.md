# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-28T13:50:58Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`e6c1b41d535341833d0733aba2e7fcc2decce707`](https://github.com/NousResearch/hermes-agent/commit/e6c1b41d535341833d0733aba2e7fcc2decce707).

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

- Completed history pages: 980; declared history total: 97,922; independent Git ancestry: 97,922 commits.
- Resolved author records: 97,919; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 97,922 reachable commits.
- Initial GraphQL history: 97,919 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 96,208; no linked account on 1,711. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,250; unlinked author entries: 2,278.
- Linked account-commit credits: 104,198; accounts: 6,829. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 987; reported query cost: 987; remaining rate-limit points: 4275.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **446** · verified primary: **335** · verified coauthor-only: **111**.

Complete total: **446–449** · complete custom rank: **#19** · rank determined: **yes**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 38,051 | 116 | 38,167–38,170 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 7,249 | 80 | 7,329–7,332 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [c2h5oh](https://github.com/c2h5oh) | 4,233 | 13 | 4,246–4,249 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 2,388 | 911 | 3,299–3,302 |
| 6 | #6 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,699 | 157 | 2,856–2,859 |
| 7 | #7 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 8 | #8 | [claude](https://github.com/claude) | 36 | 2,360 | 2,396–2,399 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,610 | 11 | 1,621–1,624 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 709 | 176 | 885–888 |
| 11 | #11 | [ghgoodreau](https://github.com/ghgoodreau) | 875 | 4 | 879–882 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 782 | 5 | 787–790 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 722 | 25 | 747–750 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 634 | 13 | 647–650 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 600 | 7 | 607–610 |
| 16 | #16 | [helix4u](https://github.com/helix4u) | 482 | 22 | 504–507 |
| 17 | #17 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 469 | 11 | 480–483 |
| 18 | #18 | [github-actions[bot]](https://github.com/github-actions[bot]) | 13 | 438 | 451–454 |
| 19 | #19 | [KoNit-K](https://github.com/KoNit-K) | 335 | 111 | 446–449 |
| 20 | #20 | [fangliquanflq](https://github.com/fangliquanflq) | 375 | 67 | 442–445 |
| 21 | #21 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 97 | 429–432 |
| 22 | #22 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 23 | #23 | [xxxigm](https://github.com/xxxigm) | 328 | 38 | 366–369 |
| 24 | #24–25 | [Adolanium](https://github.com/Adolanium) | 336 | 9 | 345–348 |
| 25 | #24–25 | [jonpol01](https://github.com/jonpol01) | 305 | 38 | 343–346 |
| 26 | #26 | [kvnloo](https://github.com/kvnloo) | 227 | 58 | 285–288 |
| 27 | #27–28 | [itpartypattaya](https://github.com/itpartypattaya) | 274 | 0 | 274–277 |
| 28 | #27–28 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 255 | 9 | 264–267 |
| 30 | #30 | [dokterdok](https://github.com/dokterdok) | 240 | 20 | 260–263 |
| 31 | #31–32 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 32 | #31–32 | [cursoragent](https://github.com/cursoragent) | 43 | 171 | 214–217 |
| 33 | #33 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 34 | #34–35 | [afourniernv](https://github.com/afourniernv) | 189 | 0 | 189–192 |
| 35 | #34–35 | [dskwe](https://github.com/dskwe) | 157 | 32 | 189–192 |
| 36 | #36 | [kokhlo](https://github.com/kokhlo) | 140 | 42 | 182–185 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 158 | 13 | 171–174 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 128 | 35 | 163–166 |
| 39 | #39 | [geoza2000](https://github.com/geoza2000) | 146 | 0 | 146–149 |
| 40 | #40–41 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 41 | #40–41 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 42 | #42–43 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 43 | #42–43 | [webtecnica](https://github.com/webtecnica) | 90 | 42 | 132–135 |
| 44 | #44 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 25 | 118–121 |
| 45 | #45–46 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 46 | #45–46 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 110 | 0 | 110–113 |
| 47 | #47 | [686f6c61](https://github.com/686f6c61) | 86 | 20 | 106–109 |
| 48 | #47–48 | [salch-cred](https://github.com/salch-cred) | 84 | 19 | 103–106 |
| 49 | #48–50 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 13 | 100–103 |
| 50 | #49–52 | [Sahil-SS9](https://github.com/Sahil-SS9) | 89 | 9 | 98–101 |
| 51 | #49–52 | [apoapostolov](https://github.com/apoapostolov) | 96 | 1 | 97–100 |
| 52 | #50–52 | [dyiapanis](https://github.com/dyiapanis) | 96 | 0 | 96–99 |
| 53 | #53 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 54 | #53–54 | [beardthelion](https://github.com/beardthelion) | 80 | 9 | 89–92 |
| 55 | #55 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 56 | #55–59 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 57 | #56–59 | [Froraut](https://github.com/Froraut) | 49 | 32 | 81–84 |
| 58 | #56–59 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 73 | 8 | 81–84 |
| 59 | #56–59 | [rewbs](https://github.com/rewbs) | 78 | 2 | 80–83 |
| 60 | #59–61 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 61 | #60–62 | [anpicasso](https://github.com/anpicasso) | 68 | 8 | 76–79 |
| 62 | #60–64 | [ehz0ah](https://github.com/ehz0ah) | 66 | 8 | 74–77 |
| 63 | #61–64 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 64 | #62–64 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 65 | #65–68 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 66 | #65–68 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 67 | #65–69 | [KeyArgo](https://github.com/KeyArgo) | 64 | 1 | 65–68 |
| 68 | #65–70 | [nftpoetrist](https://github.com/nftpoetrist) | 57 | 7 | 64–67 |
| 69 | #65–73 | [catduckgnaf](https://github.com/catduckgnaf) | 63 | 0 | 63–66 |
| 70 | #67–74 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 71 | #68–76 | [abundantbeing](https://github.com/abundantbeing) | 59 | 2 | 61–64 |
| 72 | #68–76 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 73 | #68–76 | [kouyichi](https://github.com/kouyichi) | 54 | 7 | 61–64 |
| 74 | #69–77 | [TarasShyn](https://github.com/TarasShyn) | 60 | 0 | 60–63 |
| 75 | #70–79 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 76 | #70–79 | [olric3015](https://github.com/olric3015) | 59 | 0 | 59–62 |
| 77 | #71–79 | [metamindedu](https://github.com/metamindedu) | 56 | 2 | 58–61 |
| 78 | #74–80 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 79 | #74–80 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 53 | 4 | 57–60 |
| 80 | #77–87 | [Xipong](https://github.com/Xipong) | 49 | 6 | 55–58 |
| 81 | #78–88 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 82 | #78–88 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 1 | 54–57 |
| 83 | #78–88 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 84 | #80–91 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 8 | 53–56 |
| 85 | #80–91 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 86 | #80–91 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 87 | #80–91 | [pierrenode](https://github.com/pierrenode) | 41 | 12 | 53–56 |
| 88 | #80–92 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 89 | #81–94 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 90 | #81–94 | [pefontana](https://github.com/pefontana) | 50 | 1 | 51–54 |
| 91 | #81–94 | [whyyagswhy](https://github.com/whyyagswhy) | 37 | 14 | 51–54 |
| 92 | #84–95 | [IAvecilla](https://github.com/IAvecilla) | 48 | 2 | 50–53 |
| 93 | #88–95 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 94 | #88–95 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 95 | #89–96 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 96 | #93–101 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 97 | #95–102 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 98 | #95–102 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 99 | #96–103 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 100 | #96–103 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
