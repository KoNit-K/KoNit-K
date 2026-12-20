# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-20T10:33:47Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`4b35918beedb2c9705520472c2c39399da566790`](https://github.com/NousResearch/hermes-agent/commit/4b35918beedb2c9705520472c2c39399da566790).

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

- Completed history pages: 929; declared history total: 92,891; independent Git ancestry: 92,891 commits.
- Resolved author records: 92,888; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 92,891 reachable commits.
- Initial GraphQL history: 92,888 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 91,249; no linked account on 1,639. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,171; unlinked author entries: 2,198.
- Linked account-commit credits: 98,826; accounts: 6,528. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 936; reported query cost: 936; remaining rate-limit points: 4291.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **439** · verified primary: **331** · verified coauthor-only: **108**.

Complete total: **439–442** · complete custom rank: **#18–19** · rank determined: **no**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 35,718 | 112 | 35,830–35,833 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 6,787 | 71 | 6,858–6,861 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [c2h5oh](https://github.com/c2h5oh) | 4,154 | 13 | 4,167–4,170 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 2,086 | 827 | 2,913–2,916 |
| 6 | #6 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,345 | 130 | 2,475–2,478 |
| 7 | #7 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 8 | #8 | [claude](https://github.com/claude) | 36 | 2,184 | 2,220–2,223 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,543 | 10 | 1,553–1,556 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 704 | 174 | 878–881 |
| 11 | #11 | [ghgoodreau](https://github.com/ghgoodreau) | 844 | 2 | 846–849 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 780 | 5 | 785–788 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 722 | 25 | 747–750 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 616 | 13 | 629–632 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 594 | 7 | 601–604 |
| 16 | #16 | [helix4u](https://github.com/helix4u) | 481 | 22 | 503–506 |
| 17 | #17 | [github-actions[bot]](https://github.com/github-actions[bot]) | 12 | 438 | 450–453 |
| 18 | #18–19 | [fangliquanflq](https://github.com/fangliquanflq) | 375 | 66 | 441–444 |
| 19 | #18–19 | [KoNit-K](https://github.com/KoNit-K) | 331 | 108 | 439–442 |
| 20 | #20 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 96 | 428–431 |
| 21 | #21 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 22 | #22 | [xxxigm](https://github.com/xxxigm) | 328 | 38 | 366–369 |
| 23 | #23 | [jonpol01](https://github.com/jonpol01) | 303 | 36 | 339–342 |
| 24 | #24 | [Adolanium](https://github.com/Adolanium) | 312 | 9 | 321–324 |
| 25 | #25 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 288 | 11 | 299–302 |
| 26 | #26–27 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 27 | #26–27 | [kvnloo](https://github.com/kvnloo) | 220 | 53 | 273–276 |
| 28 | #28 | [dokterdok](https://github.com/dokterdok) | 240 | 20 | 260–263 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 241 | 9 | 250–253 |
| 30 | #30 | [itpartypattaya](https://github.com/itpartypattaya) | 232 | 0 | 232–235 |
| 31 | #31–32 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 32 | #31–32 | [cursoragent](https://github.com/cursoragent) | 42 | 171 | 213–216 |
| 33 | #33 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 34 | #34–35 | [dskwe](https://github.com/dskwe) | 156 | 31 | 187–190 |
| 35 | #34–35 | [afourniernv](https://github.com/afourniernv) | 185 | 0 | 185–188 |
| 36 | #35–36 | [kokhlo](https://github.com/kokhlo) | 140 | 42 | 182–185 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 158 | 13 | 171–174 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 125 | 35 | 160–163 |
| 39 | #39 | [geoza2000](https://github.com/geoza2000) | 146 | 0 | 146–149 |
| 40 | #40–41 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 41 | #40–41 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 42 | #42–43 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 43 | #42–43 | [webtecnica](https://github.com/webtecnica) | 90 | 42 | 132–135 |
| 44 | #44 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 24 | 117–120 |
| 45 | #45–46 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 46 | #45–46 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 109 | 0 | 109–112 |
| 47 | #46–47 | [686f6c61](https://github.com/686f6c61) | 86 | 20 | 106–109 |
| 48 | #47–48 | [salch-cred](https://github.com/salch-cred) | 84 | 19 | 103–106 |
| 49 | #49 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 12 | 99–102 |
| 50 | #50–51 | [apoapostolov](https://github.com/apoapostolov) | 94 | 1 | 95–98 |
| 51 | #50–51 | [Sahil-SS9](https://github.com/Sahil-SS9) | 86 | 9 | 95–98 |
| 52 | #50–52 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 53 | #52–54 | [beardthelion](https://github.com/beardthelion) | 80 | 9 | 89–92 |
| 54 | #52–54 | [dyiapanis](https://github.com/dyiapanis) | 89 | 0 | 89–92 |
| 55 | #55 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 56 | #55–57 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 57 | #56–57 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 73 | 8 | 81–84 |
| 58 | #58–59 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 59 | #58–61 | [Froraut](https://github.com/Froraut) | 46 | 30 | 76–79 |
| 60 | #58–63 | [anpicasso](https://github.com/anpicasso) | 66 | 8 | 74–77 |
| 61 | #58–63 | [ehz0ah](https://github.com/ehz0ah) | 66 | 8 | 74–77 |
| 62 | #59–63 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 63 | #60–63 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 64 | #64–66 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 65 | #64–66 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 66 | #64–66 | [KeyArgo](https://github.com/KeyArgo) | 64 | 1 | 65–68 |
| 67 | #66–70 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 68 | #66–70 | [rewbs](https://github.com/rewbs) | 60 | 2 | 62–65 |
| 69 | #67–71 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 70 | #67–71 | [abundantbeing](https://github.com/abundantbeing) | 58 | 2 | 60–63 |
| 71 | #67–74 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 72 | #70–78 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 73 | #70–78 | [kouyichi](https://github.com/kouyichi) | 50 | 7 | 57–60 |
| 74 | #70–78 | [nftpoetrist](https://github.com/nftpoetrist) | 50 | 7 | 57–60 |
| 75 | #71–81 | [TarasShyn](https://github.com/TarasShyn) | 56 | 0 | 56–59 |
| 76 | #72–85 | [olric3015](https://github.com/olric3015) | 55 | 0 | 55–58 |
| 77 | #72–85 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 51 | 4 | 55–58 |
| 78 | #72–85 | [Xipong](https://github.com/Xipong) | 49 | 6 | 55–58 |
| 79 | #72–87 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 80 | #72–87 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 1 | 54–57 |
| 81 | #72–87 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 82 | #75–89 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 83 | #75–89 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 84 | #75–89 | [metamindedu](https://github.com/metamindedu) | 51 | 2 | 53–56 |
| 85 | #75–89 | [pierrenode](https://github.com/pierrenode) | 41 | 12 | 53–56 |
| 86 | #76–90 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 87 | #76–90 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 7 | 52–55 |
| 88 | #79–92 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 89 | #79–92 | [whyyagswhy](https://github.com/whyyagswhy) | 37 | 14 | 51–54 |
| 90 | #82–93 | [IAvecilla](https://github.com/IAvecilla) | 48 | 2 | 50–53 |
| 91 | #86–93 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 92 | #86–93 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 93 | #88–94 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 94 | #91–99 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 95 | #93–100 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 96 | #93–100 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 97 | #94–100 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 98 | #94–100 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
| 99 | #94–100 | [ooiuuii](https://github.com/ooiuuii) | 39 | 5 | 44–47 |
| 100 | #94–103 | [soyelmismo](https://github.com/soyelmismo) | 43 | 0 | 43–46 |
