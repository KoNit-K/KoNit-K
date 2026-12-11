# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-11T21:24:39Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`ded64ac59d63ccef0313174826883343676670fb`](https://github.com/NousResearch/hermes-agent/commit/ded64ac59d63ccef0313174826883343676670fb).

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

- Completed history pages: 875; declared history total: 87,434; independent Git ancestry: 87,434 commits.
- Resolved author records: 87,431; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 87,434 reachable commits.
- Initial GraphQL history: 87,431 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 85,801; no linked account on 1,630. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,157; unlinked author entries: 2,184.
- Linked account-commit credits: 92,948; accounts: 6,271. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 882; reported query cost: 882; remaining rate-limit points: 4342.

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
| 1 | #1 | [teknium1](https://github.com/teknium1) | 33,268 | 105 | 33,373–33,376 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 6,372 | 69 | 6,441–6,444 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [c2h5oh](https://github.com/c2h5oh) | 3,028 | 10 | 3,038–3,041 |
| 5 | #5 | [BearHuddleston](https://github.com/BearHuddleston) | 1,963 | 686 | 2,649–2,652 |
| 6 | #6 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 7 | #7 | [unsupportedpastels](https://github.com/unsupportedpastels) | 2,241 | 108 | 2,349–2,352 |
| 8 | #8 | [claude](https://github.com/claude) | 36 | 2,072 | 2,108–2,111 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,519 | 9 | 1,528–1,531 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 700 | 168 | 868–871 |
| 11 | #11 | [ghgoodreau](https://github.com/ghgoodreau) | 785 | 2 | 787–790 |
| 12 | #12 | [yoniebans](https://github.com/yoniebans) | 746 | 5 | 751–754 |
| 13 | #13 | [benbarclay](https://github.com/benbarclay) | 683 | 19 | 702–705 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 596 | 13 | 609–612 |
| 15 | #15 | [jquesnelle](https://github.com/jquesnelle) | 587 | 7 | 594–597 |
| 16 | #16–17 | [github-actions[bot]](https://github.com/github-actions[bot]) | 12 | 438 | 450–453 |
| 17 | #16–17 | [helix4u](https://github.com/helix4u) | 426 | 22 | 448–451 |
| 18 | #18–19 | [fangliquanflq](https://github.com/fangliquanflq) | 373 | 65 | 438–441 |
| 19 | #18–19 | [KoNit-K](https://github.com/KoNit-K) | 331 | 107 | 438–441 |
| 20 | #20 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 332 | 95 | 427–430 |
| 21 | #21 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 22 | #22 | [xxxigm](https://github.com/xxxigm) | 325 | 38 | 363–366 |
| 23 | #23 | [jonpol01](https://github.com/jonpol01) | 298 | 33 | 331–334 |
| 24 | #24 | [Adolanium](https://github.com/Adolanium) | 305 | 9 | 314–317 |
| 25 | #25 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 287 | 10 | 297–300 |
| 26 | #26 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 27 | #27–28 | [kvnloo](https://github.com/kvnloo) | 212 | 47 | 259–262 |
| 28 | #27–28 | [dokterdok](https://github.com/dokterdok) | 238 | 19 | 257–260 |
| 29 | #29 | [100yenadmin](https://github.com/100yenadmin) | 231 | 8 | 239–242 |
| 30 | #30–31 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 31 | #30–31 | [cursoragent](https://github.com/cursoragent) | 42 | 171 | 213–216 |
| 32 | #32 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 33 | #33 | [itpartypattaya](https://github.com/itpartypattaya) | 202 | 0 | 202–205 |
| 34 | #34 | [dskwe](https://github.com/dskwe) | 156 | 31 | 187–190 |
| 35 | #35–36 | [kokhlo](https://github.com/kokhlo) | 139 | 42 | 181–184 |
| 36 | #35–36 | [afourniernv](https://github.com/afourniernv) | 179 | 0 | 179–182 |
| 37 | #37 | [briandevans](https://github.com/briandevans) | 158 | 12 | 170–173 |
| 38 | #38 | [Finn763](https://github.com/Finn763) | 125 | 35 | 160–163 |
| 39 | #39 | [geoza2000](https://github.com/geoza2000) | 144 | 0 | 144–147 |
| 40 | #40–41 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 41 | #40–41 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 42 | #42–43 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 115 | 17 | 132–135 |
| 43 | #42–43 | [webtecnica](https://github.com/webtecnica) | 90 | 42 | 132–135 |
| 44 | #44 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 23 | 116–119 |
| 45 | #45 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 46 | #46 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 107 | 0 | 107–110 |
| 47 | #46–47 | [686f6c61](https://github.com/686f6c61) | 84 | 20 | 104–107 |
| 48 | #48–49 | [salch-cred](https://github.com/salch-cred) | 82 | 17 | 99–102 |
| 49 | #48–49 | [Wenfengcheng](https://github.com/Wenfengcheng) | 87 | 11 | 98–101 |
| 50 | #50–51 | [apoapostolov](https://github.com/apoapostolov) | 91 | 1 | 92–95 |
| 51 | #50–51 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 52 | #50–53 | [beardthelion](https://github.com/beardthelion) | 80 | 9 | 89–92 |
| 53 | #50–53 | [Sahil-SS9](https://github.com/Sahil-SS9) | 81 | 8 | 89–92 |
| 54 | #52–55 | [dyiapanis](https://github.com/dyiapanis) | 86 | 0 | 86–89 |
| 55 | #54–55 | [calvinnwq](https://github.com/calvinnwq) | 85 | 0 | 85–88 |
| 56 | #55–57 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
| 57 | #56–57 | [PRATHAMESH75](https://github.com/PRATHAMESH75) | 72 | 8 | 80–83 |
| 58 | #57–59 | [Bartok9](https://github.com/Bartok9) | 63 | 14 | 77–80 |
| 59 | #58–60 | [Froraut](https://github.com/Froraut) | 46 | 29 | 75–78 |
| 60 | #59–62 | [konsisumer](https://github.com/konsisumer) | 63 | 10 | 73–76 |
| 61 | #59–62 | [ehz0ah](https://github.com/ehz0ah) | 64 | 8 | 72–75 |
| 62 | #59–62 | [gzaentz](https://github.com/gzaentz) | 72 | 0 | 72–75 |
| 63 | #63–64 | [aydnOktay](https://github.com/aydnOktay) | 45 | 21 | 66–69 |
| 64 | #63–64 | [itsflownium](https://github.com/itsflownium) | 58 | 8 | 66–69 |
| 65 | #65–66 | [Halldrix](https://github.com/Halldrix) | 54 | 8 | 62–65 |
| 66 | #65–68 | [capthvnsen](https://github.com/capthvnsen) | 61 | 0 | 61–64 |
| 67 | #65–71 | [anpicasso](https://github.com/anpicasso) | 51 | 8 | 59–62 |
| 68 | #65–71 | [mojomast](https://github.com/mojomast) | 56 | 3 | 59–62 |
| 69 | #66–71 | [abundantbeing](https://github.com/abundantbeing) | 56 | 2 | 58–61 |
| 70 | #67–71 | [33hodl](https://github.com/33hodl) | 57 | 0 | 57–60 |
| 71 | #67–71 | [nftpoetrist](https://github.com/nftpoetrist) | 50 | 7 | 57–60 |
| 72 | #70–83 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 73 | #70–83 | [kouyichi](https://github.com/kouyichi) | 47 | 7 | 54–57 |
| 74 | #70–83 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 75 | #70–83 | [Xipong](https://github.com/Xipong) | 48 | 6 | 54–57 |
| 76 | #72–86 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 0 | 53–56 |
| 77 | #72–86 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 78 | #72–86 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 79 | #72–86 | [olric3015](https://github.com/olric3015) | 53 | 0 | 53–56 |
| 80 | #72–87 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 81 | #72–87 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 7 | 52–55 |
| 82 | #72–87 | [KeyArgo](https://github.com/KeyArgo) | 51 | 1 | 52–55 |
| 83 | #72–87 | [pierrenode](https://github.com/pierrenode) | 40 | 12 | 52–55 |
| 84 | #72–89 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 85 | #72–89 | [metamindedu](https://github.com/metamindedu) | 49 | 2 | 51–54 |
| 86 | #72–89 | [rewbs](https://github.com/rewbs) | 50 | 1 | 51–54 |
| 87 | #76–91 | [whyyagswhy](https://github.com/whyyagswhy) | 36 | 14 | 50–53 |
| 88 | #80–91 | [rob-maron](https://github.com/rob-maron) | 48 | 1 | 49–52 |
| 89 | #80–91 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 90 | #84–94 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 91 | #84–94 | [IAvecilla](https://github.com/IAvecilla) | 46 | 2 | 48–51 |
| 92 | #88–99 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 93 | #88–99 | [TarasShyn](https://github.com/TarasShyn) | 46 | 0 | 46–49 |
| 94 | #88–99 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 42 | 4 | 46–49 |
| 95 | #90–99 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 96 | #90–99 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 97 | #92–99 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 98 | #92–99 | [GottZ](https://github.com/GottZ) | 42 | 2 | 44–47 |
| 99 | #92–99 | [ooiuuii](https://github.com/ooiuuii) | 39 | 5 | 44–47 |
| 100 | #97–108 | [jackulau](https://github.com/jackulau) | 36 | 5 | 41–44 |
