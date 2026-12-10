# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-10T20:14:25Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`c0b4818f64a348d7bf22ee9a977db9e133c51f65`](https://github.com/NousResearch/hermes-agent/commit/c0b4818f64a348d7bf22ee9a977db9e133c51f65).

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

- Completed history pages: 862; declared history total: 86,137; independent Git ancestry: 86,137 commits.
- Resolved author records: 86,134; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 86,137 reachable commits.
- Initial GraphQL history: 86,134 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 84,523; no linked account on 1,611. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,135; unlinked author entries: 2,162.
- Linked account-commit credits: 91,549; accounts: 6,203. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 869; reported query cost: 869; remaining rate-limit points: 4338.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **438** · verified primary: **331** · verified coauthor-only: **107**.

Complete total: **438–441** · complete custom rank: **#18–19** · rank determined: **no**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 32,952 | 105 | 33,057–33,060 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 6,346 | 69 | 6,415–6,418 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [c2h5oh](https://github.com/c2h5oh) | 2,700 | 10 | 2,710–2,713 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 1,963 | 632 | 2,595–2,598 |
| 6 | #6 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 7 | #7 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,192 | 93 | 2,285–2,288 |
| 8 | #8 | [claude](https://github.com/claude) | 36 | 2,025 | 2,061–2,064 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,512 | 9 | 1,521–1,524 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 700 | 167 | 867–870 |
| 11 | #11 | [ghgoodreau](https://github.com/ghgoodreau) | 772 | 2 | 774–777 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 722 | 5 | 727–730 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 683 | 19 | 702–705 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 596 | 13 | 609–612 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 586 | 7 | 593–596 |
| 16 | #16–17 | [github-actions[bot]](https://github.com/github-actions[bot]) | 12 | 438 | 450–453 |
| 17 | #16–17 | [helix4u](https://github.com/helix4u) | 426 | 22 | 448–451 |
| 18 | #18–19 | [fangliquanflq](https://github.com/fangliquanflq) | 373 | 65 | 438–441 |
| 19 | #18–19 | [KoNit-K](https://github.com/KoNit-K) | 331 | 107 | 438–441 |
| 20 | #20 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 95 | 427–430 |
| 21 | #21 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 22 | #22 | [xxxigm](https://github.com/xxxigm) | 325 | 38 | 363–366 |
| 23 | #23 | [jonpol01](https://github.com/jonpol01) | 295 | 32 | 327–330 |
| 24 | #24 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 287 | 10 | 297–300 |
| 25 | #25 | [Adolanium](https://github.com/Adolanium) | 270 | 9 | 279–282 |
| 26 | #26 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 27 | #27–28 | [kvnloo](https://github.com/kvnloo) | 211 | 47 | 258–261 |
| 28 | #27–28 | [dokterdok](https://github.com/dokterdok) | 238 | 19 | 257–260 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 226 | 8 | 234–237 |
| 30 | #30–31 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 31 | #30–31 | [cursoragent](https://github.com/cursoragent) | 42 | 171 | 213–216 |
| 32 | #32 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 33 | #33 | [itpartypattaya](https://github.com/itpartypattaya) | 196 | 0 | 196–199 |
| 34 | #34 | [dskwe](https://github.com/dskwe) | 156 | 31 | 187–190 |
| 35 | #35–36 | [kokhlo](https://github.com/kokhlo) | 139 | 42 | 181–184 |
| 36 | #35–36 | [afourniernv](https://github.com/afourniernv) | 179 | 0 | 179–182 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 158 | 12 | 170–173 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 125 | 35 | 160–163 |
| 39 | #39–40 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 40 | #39–40 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 41 | #41–42 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 42 | #41–42 | [webtecnica](https://github.com/webtecnica) | 90 | 42 | 132–135 |
| 43 | #43 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 23 | 116–119 |
| 44 | #44 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 45 | #45 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 107 | 0 | 107–110 |
| 46 | #45–46 | [686f6c61](https://github.com/686f6c61) | 84 | 20 | 104–107 |
| 47 | #47–48 | [salch-cred](https://github.com/salch-cred) | 82 | 17 | 99–102 |
| 48 | #47–48 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 11 | 98–101 |
| 49 | #49–50 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 50 | #49–51 | [apoapostolov](https://github.com/apoapostolov) | 90 | 1 | 91–94 |
| 51 | #49–52 | [beardthelion](https://github.com/beardthelion) | 80 | 9 | 89–92 |
| 52 | #51–54 | [Sahil-SS9](https://github.com/Sahil-SS9) | 79 | 8 | 87–90 |
| 53 | #52–54 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 54 | #52–54 | [dyiapanis](https://github.com/dyiapanis) | 85 | 0 | 85–88 |
| 55 | #53–56 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 56 | #55–56 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 72 | 8 | 80–83 |
| 57 | #56–57 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 58 | #58–61 | [Froraut](https://github.com/Froraut) | 45 | 28 | 73–76 |
| 59 | #58–61 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 60 | #58–61 | [ehz0ah](https://github.com/ehz0ah) | 64 | 8 | 72–75 |
| 61 | #58–61 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 62 | #62–63 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 63 | #62–63 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 64 | #64–65 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 65 | #64–67 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 66 | #64–70 | [anpicasso](https://github.com/anpicasso) | 51 | 8 | 59–62 |
| 67 | #64–70 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 68 | #65–70 | [abundantbeing](https://github.com/abundantbeing) | 56 | 2 | 58–61 |
| 69 | #66–70 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 70 | #66–70 | [nftpoetrist](https://github.com/nftpoetrist) | 50 | 7 | 57–60 |
| 71 | #69–80 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 72 | #69–80 | [kouyichi](https://github.com/kouyichi) | 47 | 7 | 54–57 |
| 73 | #69–80 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 74 | #69–80 | [Xipong](https://github.com/Xipong) | 48 | 6 | 54–57 |
| 75 | #71–83 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 0 | 53–56 |
| 76 | #71–83 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 77 | #71–83 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 78 | #71–84 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 79 | #71–84 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 7 | 52–55 |
| 80 | #71–84 | [pierrenode](https://github.com/pierrenode) | 40 | 12 | 52–55 |
| 81 | #71–86 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 82 | #71–86 | [olric3015](https://github.com/olric3015) | 51 | 0 | 51–54 |
| 83 | #71–86 | [rewbs](https://github.com/rewbs) | 50 | 1 | 51–54 |
| 84 | #75–88 | [whyyagswhy](https://github.com/whyyagswhy) | 36 | 14 | 50–53 |
| 85 | #78–88 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 86 | #78–88 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 87 | #81–90 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 88 | #81–90 | [IAvecilla](https://github.com/IAvecilla) | 46 | 2 | 48–51 |
| 89 | #85–96 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 90 | #85–96 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 42 | 4 | 46–49 |
| 91 | #87–96 | [TarasShyn](https://github.com/TarasShyn) | 45 | 0 | 45–48 |
| 92 | #87–96 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 93 | #87–96 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 94 | #89–97 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 95 | #89–97 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
| 96 | #89–97 | [ooiuuii](https://github.com/ooiuuii) | 39 | 5 | 44–47 |
| 97 | #91–100 | [KeyArgo](https://github.com/KeyArgo) | 41 | 1 | 42–45 |
| 98 | #94–104 | [jackulau](https://github.com/jackulau) | 36 | 5 | 41–44 |
| 99 | #94–104 | [soyelmismo](https://github.com/soyelmismo) | 41 | 0 | 41–44 |
| 100 | #94–104 | [wesleysimplicio](https://github.com/wesleysimplicio) | 40 | 1 | 41–44 |
