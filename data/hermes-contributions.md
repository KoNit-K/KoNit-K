# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-31T12:53:03Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`1d9b2d23e73d62144fd0242435a1d01eabaa5c7e`](https://github.com/NousResearch/hermes-agent/commit/1d9b2d23e73d62144fd0242435a1d01eabaa5c7e).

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

- Completed history pages: 1020; declared history total: 101,920; independent Git ancestry: 101,920 commits.
- Resolved author records: 101,917; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 101,920 reachable commits.
- Initial GraphQL history: 101,917 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 100,189; no linked account on 1,728. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,284; unlinked author entries: 2,313.
- Linked account-commit credits: 108,587; accounts: 7,046. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 1027; reported query cost: 1027; remaining rate-limit points: 4723.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **460** · verified primary: **342** · verified coauthor-only: **118**.

Complete total: **460–463** · complete custom rank: **#18** · rank determined: **yes**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 39,575 | 125 | 39,700–39,703 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 7,760 | 81 | 7,841–7,844 |
| 3 | #3 | [c2h5oh](https://github.com/c2h5oh) | 5,331 | 13 | 5,344–5,347 |
| 4 | #4 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 2,538 | 1,036 | 3,574–3,577 |
| 6 | #6 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,900 | 165 | 3,065–3,068 |
| 7 | #7 | [claude](https://github.com/claude) | 36 | 2,379 | 2,415–2,418 |
| 8 | #8 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,611 | 11 | 1,622–1,625 |
| 10 | #10 | [ghgoodreau](https://github.com/ghgoodreau) | 939 | 13 | 952–955 |
| 11 | #11 | [liuhao1024](https://github.com/liuhao1024) | 731 | 184 | 915–918 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 785 | 5 | 790–793 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 723 | 25 | 748–751 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 634 | 13 | 647–650 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 600 | 7 | 607–610 |
| 16 | #16 | [helix4u](https://github.com/helix4u) | 482 | 22 | 504–507 |
| 17 | #17 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 469 | 11 | 480–483 |
| 18 | #18 | [KoNit-K](https://github.com/KoNit-K) | 342 | 118 | 460–463 |
| 19 | #19–20 | [fangliquanflq](https://github.com/fangliquanflq) | 377 | 75 | 452–455 |
| 20 | #19–20 | [github-actions[bot]](https://github.com/github-actions[bot]) | 14 | 438 | 452–455 |
| 21 | #21 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 97 | 429–432 |
| 22 | #22 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 23 | #23 | [xxxigm](https://github.com/xxxigm) | 329 | 39 | 368–371 |
| 24 | #24 | [Adolanium](https://github.com/Adolanium) | 348 | 9 | 357–360 |
| 25 | #25 | [jonpol01](https://github.com/jonpol01) | 310 | 41 | 351–354 |
| 26 | #26 | [kvnloo](https://github.com/kvnloo) | 235 | 68 | 303–306 |
| 27 | #27–28 | [itpartypattaya](https://github.com/itpartypattaya) | 274 | 0 | 274–277 |
| 28 | #27–28 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 257 | 10 | 267–270 |
| 30 | #30 | [dokterdok](https://github.com/dokterdok) | 240 | 20 | 260–263 |
| 31 | #31–32 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 32 | #31–32 | [cursoragent](https://github.com/cursoragent) | 43 | 172 | 215–218 |
| 33 | #33 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 34 | #34 | [dskwe](https://github.com/dskwe) | 161 | 34 | 195–198 |
| 35 | #35 | [afourniernv](https://github.com/afourniernv) | 189 | 0 | 189–192 |
| 36 | #36 | [kokhlo](https://github.com/kokhlo) | 142 | 42 | 184–187 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 160 | 14 | 174–177 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 129 | 35 | 164–167 |
| 39 | #39 | [geoza2000](https://github.com/geoza2000) | 146 | 0 | 146–149 |
| 40 | #40–41 | [LeonSGP43](https://github.com/LeonSGP43) | 109 | 33 | 142–145 |
| 41 | #40–41 | [chelsealong](https://github.com/chelsealong) | 124 | 16 | 140–143 |
| 42 | #42 | [webtecnica](https://github.com/webtecnica) | 92 | 43 | 135–138 |
| 43 | #42–43 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 44 | #44 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 25 | 118–121 |
| 45 | #45–46 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 46 | #45–47 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 110 | 0 | 110–113 |
| 47 | #45–47 | [686f6c61](https://github.com/686f6c61) | 88 | 20 | 108–111 |
| 48 | #48 | [salch-cred](https://github.com/salch-cred) | 85 | 19 | 104–107 |
| 49 | #49–50 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 13 | 100–103 |
| 50 | #49–51 | [Sahil-SS9](https://github.com/Sahil-SS9) | 90 | 9 | 99–102 |
| 51 | #49–53 | [apoapostolov](https://github.com/apoapostolov) | 96 | 1 | 97–100 |
| 52 | #50–53 | [dyiapanis](https://github.com/dyiapanis) | 96 | 0 | 96–99 |
| 53 | #51–53 | [Froraut](https://github.com/Froraut) | 55 | 40 | 95–98 |
| 54 | #53–55 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 55 | #54–55 | [beardthelion](https://github.com/beardthelion) | 81 | 10 | 91–94 |
| 56 | #56 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 57 | #56–59 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 58 | #57–59 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 73 | 8 | 81–84 |
| 59 | #57–60 | [rewbs](https://github.com/rewbs) | 78 | 2 | 80–83 |
| 60 | #58–61 | [Bartok9](https://github.com/Bartok9) | 63 | 15 | 78–81 |
| 61 | #60–62 | [anpicasso](https://github.com/anpicasso) | 68 | 8 | 76–79 |
| 62 | #61–64 | [ehz0ah](https://github.com/ehz0ah) | 66 | 8 | 74–77 |
| 63 | #61–64 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 64 | #62–64 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 65 | #65–69 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 66 | #65–69 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 67 | #65–70 | [KeyArgo](https://github.com/KeyArgo) | 64 | 1 | 65–68 |
| 68 | #65–70 | [kouyichi](https://github.com/kouyichi) | 58 | 7 | 65–68 |
| 69 | #65–71 | [nftpoetrist](https://github.com/nftpoetrist) | 57 | 7 | 64–67 |
| 70 | #65–73 | [catduckgnaf](https://github.com/catduckgnaf) | 63 | 0 | 63–66 |
| 71 | #67–75 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 72 | #69–77 | [abundantbeing](https://github.com/abundantbeing) | 59 | 2 | 61–64 |
| 73 | #69–77 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 74 | #70–78 | [necoweb3](https://github.com/necoweb3) | 51 | 9 | 60–63 |
| 75 | #70–78 | [TarasShyn](https://github.com/TarasShyn) | 60 | 0 | 60–63 |
| 76 | #71–80 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 77 | #71–80 | [olric3015](https://github.com/olric3015) | 59 | 0 | 59–62 |
| 78 | #72–80 | [metamindedu](https://github.com/metamindedu) | 56 | 2 | 58–61 |
| 79 | #74–84 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 80 | #74–84 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 53 | 4 | 57–60 |
| 81 | #78–88 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 3 | 55–58 |
| 82 | #78–88 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 2 | 55–58 |
| 83 | #78–88 | [pierrenode](https://github.com/pierrenode) | 41 | 14 | 55–58 |
| 84 | #78–88 | [Xipong](https://github.com/Xipong) | 49 | 6 | 55–58 |
| 85 | #79–89 | [whyyagswhy](https://github.com/whyyagswhy) | 39 | 15 | 54–57 |
| 86 | #81–92 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 8 | 53–56 |
| 87 | #81–92 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 88 | #81–92 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 89 | #81–94 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 90 | #85–96 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 91 | #85–96 | [pefontana](https://github.com/pefontana) | 50 | 1 | 51–54 |
| 92 | #85–96 | [sprmn24](https://github.com/sprmn24) | 44 | 7 | 51–54 |
| 93 | #86–98 | [IAvecilla](https://github.com/IAvecilla) | 48 | 2 | 50–53 |
| 94 | #86–98 | [srojk34](https://github.com/srojk34) | 45 | 5 | 50–53 |
| 95 | #89–98 | [Frowtek](https://github.com/Frowtek) | 44 | 5 | 49–52 |
| 96 | #89–98 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 97 | #90–98 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 98 | #90–98 | [ooiuuii](https://github.com/ooiuuii) | 41 | 7 | 48–51 |
| 99 | #97–103 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 100 | #97–103 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
