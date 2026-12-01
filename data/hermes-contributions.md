# Hermes Agent contribution audit

This is a **custom primary-plus-coauthor ranking**, not GitHub Insights or the REST contributors ranking.

Generated: 2026-12-01T23:11:16Z

Source: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), default branch `main`, pinned commit [`3c52b8aa672059f5520b708dc218091945616b08`](https://github.com/NousResearch/hermes-agent/commit/3c52b8aa672059f5520b708dc218091945616b08).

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

- Completed history pages: 798; declared history total: 79,759; independent Git ancestry: 79,759 commits.
- Resolved author records: 79,756; unresolved commit objects: 3. Their disjoint SHA sets exactly cover all 79,759 reachable commits.
- Initial GraphQL history: 79,756 unique commits; duplicate history rows: 3; resolved by direct SHA queries: 0.
- Among resolved commits only: at least one linked account on 78,169; no linked account on 1,587. Unresolved commit objects are not included in either figure.
- Among resolved commits only: any unlinked author on 2,099; unlinked author entries: 2,122.
- Linked account-commit credits: 84,540; accounts: 5,950. A commit credited to multiple accounts contributes once to each account.
- GraphQL requests: 805; reported query cost: 805; remaining rate-limit points: 4798.

## Uncertainty bounds

There are **U = 3** unresolved commit objects. Each account's complete total lies between its verified total and that total plus U. An unresolved commit can credit multiple accounts, so it is not allocated as one exclusive credit.

The best possible rank is 1 plus the number of other known totals strictly above the account's upper total. The worst possible rank is 1 plus the number of other upper totals strictly above its known total. When the known total is below U, previously unseen accounts may also exceed it; the available evidence provides no finite worst-rank guarantee, shown as `unverified` and `rank_max: null`.

A rank is exact only when its lower and upper bounds coincide. Unknown authorship is never interpreted as zero contribution. The JSON `rank` field ranks known credits only; `rank_min`, `rank_max`, and `rank_is_exact` govern the displayed complete rank.

Unresolved commit SHAs: [`722acd66f62f7617a0df3b5af919d257a35fc258`](https://github.com/NousResearch/hermes-agent/commit/722acd66f62f7617a0df3b5af919d257a35fc258), [`8239ec483323d7f447a7fe708d58b77ed405916f`](https://github.com/NousResearch/hermes-agent/commit/8239ec483323d7f447a7fe708d58b77ed405916f), [`aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b`](https://github.com/NousResearch/hermes-agent/commit/aa0beef6848bd9cdcf1a7015cebc8dfc6170cf5b).

## KoNit-K

Verified commits: **431** · verified primary: **325** · verified coauthor-only: **106**.

Complete total: **431–434** · complete custom rank: **#18** · rank determined: **yes**. Primary/coauthor SHA evidence is retained in the [complete JSON](hermes-contributions.json).

## First 100 contributor rows

Rows are ordered by verified totals and include positions 5–20 where present. Row position and the known-credit rank are not substituted for an uncertain complete rank.

| Known-credit position | Complete rank | Account | Verified primary | Verified coauthor-only | Complete total |
| ---: | ---: | --- | ---: | ---: | ---: |
| 1 | #1 | [teknium1](https://github.com/teknium1) | 31,311 | 98 | 31,409–31,412 |
| 2 | #2 | [kshitijk4poor](https://github.com/kshitijk4poor) | 6,100 | 68 | 6,168–6,171 |
| 3 | #3 | [OutThisLife](https://github.com/OutThisLife) | 4,589 | 36 | 4,625–4,628 |
| 4 | #4 | [ethernet8023](https://github.com/ethernet8023) | 2,404 | 4 | 2,408–2,411 |
| 5 | #5 | [c2h5oh](https://github.com/c2h5oh) | 1,925 | 0 | 1,925–1,928 |
| 6 | #6 | [claude](https://github.com/claude) | 33 | 1,613 | 1,646–1,649 |
| 7 | #7 | [unsupportedpastels](https://github.com/unsupportedpastels) | 1,588 | 53 | 1,641–1,644 |
| 8 | #8 | [BearHuddleston](https://github.com/BearHuddleston) | 860 | 565 | 1,425–1,428 |
| 9 | #9 | [alt-glitch](https://github.com/alt-glitch) | 1,394 | 9 | 1,403–1,406 |
| 10 | #10 | [liuhao1024](https://github.com/liuhao1024) | 679 | 158 | 837–840 |
| 11 | #11 | [yoniebans](https://github.com/yoniebans) | 701 | 5 | 706–709 |
| 12 | #12 | [benbarclay](https://github.com/benbarclay) | 670 | 19 | 689–692 |
| 13 | #13 | [jquesnelle](https://github.com/jquesnelle) | 580 | 7 | 587–590 |
| 14 | #14 | [austinpickett](https://github.com/austinpickett) | 504 | 13 | 517–520 |
| 15 | #15 | [github-actions[bot]](https://github.com/github-actions[bot]) | 12 | 438 | 450–453 |
| 16 | #16 | [helix4u](https://github.com/helix4u) | 423 | 22 | 445–448 |
| 17 | #17 | [fangliquanflq](https://github.com/fangliquanflq) | 371 | 64 | 435–438 |
| 18 | #18 | [KoNit-K](https://github.com/KoNit-K) | 325 | 106 | 431–434 |
| 19 | #19 | [JoaoMarcos44](https://github.com/JoaoMarcos44) | 331 | 93 | 424–427 |
| 20 | #20 | [hermes-seaeye[bot]](https://github.com/hermes-seaeye[bot]) | 401 | 1 | 402–405 |
| 21 | #21 | [xxxigm](https://github.com/xxxigm) | 320 | 38 | 358–361 |
| 22 | #22 | [jonpol01](https://github.com/jonpol01) | 284 | 32 | 316–319 |
| 23 | #23 | [victor-kyriazakos](https://github.com/victor-kyriazakos) | 271 | 8 | 279–282 |
| 24 | #24–25 | [Adolanium](https://github.com/Adolanium) | 266 | 9 | 275–278 |
| 25 | #24–25 | [erosika](https://github.com/erosika) | 267 | 6 | 273–276 |
| 26 | #26 | [dokterdok](https://github.com/dokterdok) | 238 | 19 | 257–260 |
| 27 | #27 | [kvnloo](https://github.com/kvnloo) | 204 | 42 | 246–249 |
| 28 | #28 | [100yenadmin](https://github.com/100yenadmin) | 216 | 6 | 222–225 |
| 29 | #29–30 | [0xbyt4](https://github.com/0xbyt4) | 203 | 12 | 215–218 |
| 30 | #29–30 | [cursoragent](https://github.com/cursoragent) | 42 | 171 | 213–216 |
| 31 | #31 | [HexLab98](https://github.com/HexLab98) | 193 | 13 | 206–209 |
| 32 | #32–33 | [afourniernv](https://github.com/afourniernv) | 179 | 0 | 179–182 |
| 33 | #32–33 | [kokhlo](https://github.com/kokhlo) | 137 | 41 | 178–181 |
| 34 | #34 | [itpartypattaya](https://github.com/itpartypattaya) | 174 | 0 | 174–177 |
| 35 | #35–36 | [dskwe](https://github.com/dskwe) | 139 | 31 | 170–173 |
| 36 | #35–36 | [briandevans](https://github.com/briandevans) | 157 | 11 | 168–171 |
| 37 | #37 | [Finn763](https://github.com/Finn763) | 123 | 35 | 158–161 |
| 38 | #38–39 | [LeonSGP43](https://github.com/LeonSGP43) | 108 | 31 | 139–142 |
| 39 | #38–39 | [chelsealong](https://github.com/chelsealong) | 121 | 16 | 137–140 |
| 40 | #40–41 | [DavidMetcalfe](https://github.com/DavidMetcalfe) | 114 | 17 | 131–134 |
| 41 | #40–41 | [webtecnica](https://github.com/webtecnica) | 89 | 42 | 131–134 |
| 42 | #42 | [Tranquil-Flow](https://github.com/Tranquil-Flow) | 93 | 22 | 115–118 |
| 43 | #43 | [SHL0MS](https://github.com/SHL0MS) | 98 | 13 | 111–114 |
| 44 | #44–45 | [TakeshiTGAL](https://github.com/TakeshiTGAL) | 106 | 0 | 106–109 |
| 45 | #44–45 | [686f6c61](https://github.com/686f6c61) | 84 | 20 | 104–107 |
| 46 | #46 | [salch-cred](https://github.com/salch-cred) | 82 | 17 | 99–102 |
| 47 | #47–48 | [Wenfengcheng](https://github.com/Wenfengcheng) | 84 | 10 | 94–97 |
| 48 | #47–48 | [ygd58](https://github.com/ygd58) | 57 | 35 | 92–95 |
| 49 | #49–54 | [apoapostolov](https://github.com/apoapostolov) | 85 | 1 | 86–89 |
| 50 | #49–54 | [beardthelion](https://github.com/beardthelion) | 77 | 9 | 86–89 |
| 51 | #49–54 | [Sahil-SS9](https://github.com/Sahil-SS9) | 78 | 8 | 86–89 |
| 52 | #49–54 | [ghgoodreau](https://github.com/ghgoodreau) | 85 | 0 | 85–88 |
| 53 | #49–55 | [calvinnwq](https://github.com/calvinnwq) | 84 | 0 | 84–87 |
| 54 | #49–55 | [dyiapanis](https://github.com/dyiapanis) | 84 | 0 | 84–87 |
| 55 | #52–56 | [shannonsands](https://github.com/shannonsands) | 82 | 0 | 82–85 |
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
| 67 | #66–71 | [anpicasso](https://github.com/anpicasso) | 48 | 8 | 56–59 |
| 68 | #66–76 | [AhmetArif0](https://github.com/AhmetArif0) | 52 | 2 | 54–57 |
| 69 | #66–76 | [mojomast](https://github.com/mojomast) | 51 | 3 | 54–57 |
| 70 | #66–76 | [necoweb3](https://github.com/necoweb3) | 48 | 6 | 54–57 |
| 71 | #66–76 | [Xipong](https://github.com/Xipong) | 48 | 6 | 54–57 |
| 72 | #67–79 | [EloquentBrush0x](https://github.com/EloquentBrush0x) | 53 | 0 | 53–56 |
| 73 | #67–79 | [frizikk](https://github.com/frizikk) | 47 | 6 | 53–56 |
| 74 | #67–79 | [jarrett-del](https://github.com/jarrett-del) | 53 | 0 | 53–56 |
| 75 | #68–80 | [bbednarski9](https://github.com/bbednarski9) | 52 | 0 | 52–55 |
| 76 | #68–80 | [Christopher-Schulze](https://github.com/Christopher-Schulze) | 45 | 7 | 52–55 |
| 77 | #68–82 | [entropidelic](https://github.com/entropidelic) | 51 | 0 | 51–54 |
| 78 | #68–82 | [nftpoetrist](https://github.com/nftpoetrist) | 44 | 7 | 51–54 |
| 79 | #68–82 | [olric3015](https://github.com/olric3015) | 51 | 0 | 51–54 |
| 80 | #72–83 | [pierrenode](https://github.com/pierrenode) | 39 | 11 | 50–53 |
| 81 | #75–84 | [sprmn24](https://github.com/sprmn24) | 42 | 7 | 49–52 |
| 82 | #75–84 | [whyyagswhy](https://github.com/whyyagswhy) | 36 | 13 | 49–52 |
| 83 | #77–88 | [embwl0x](https://github.com/embwl0x) | 43 | 5 | 48–51 |
| 84 | #80–90 | [rewbs](https://github.com/rewbs) | 46 | 1 | 47–50 |
| 85 | #81–91 | [IAvecilla](https://github.com/IAvecilla) | 44 | 2 | 46–49 |
| 86 | #81–91 | [kouyichi](https://github.com/kouyichi) | 41 | 5 | 46–49 |
| 87 | #81–91 | [rob-maron](https://github.com/rob-maron) | 45 | 1 | 46–49 |
| 88 | #81–91 | [srojk34](https://github.com/srojk34) | 44 | 2 | 46–49 |
| 89 | #83–93 | [Teknium](https://github.com/Teknium) | 18 | 27 | 45–48 |
| 90 | #83–93 | [YAN-XBT](https://github.com/YAN-XBT) | 45 | 0 | 45–48 |
| 91 | #84–94 | [Frowtek](https://github.com/Frowtek) | 41 | 3 | 44–47 |
| 92 | #85–98 | [GottZ](https://github.com/GottZ) | 41 | 2 | 43–46 |
| 93 | #85–98 | [ooiuuii](https://github.com/ooiuuii) | 38 | 5 | 43–46 |
| 94 | #89–98 | [tuancookiez-hub](https://github.com/tuancookiez-hub) | 38 | 4 | 42–45 |
| 95 | #91–101 | [abundantbeing](https://github.com/abundantbeing) | 39 | 2 | 41–44 |
| 96 | #91–101 | [jackulau](https://github.com/jackulau) | 36 | 5 | 41–44 |
| 97 | #91–101 | [soyelmismo](https://github.com/soyelmismo) | 41 | 0 | 41–44 |
| 98 | #91–101 | [wesleysimplicio](https://github.com/wesleysimplicio) | 40 | 1 | 41–44 |
| 99 | #94–106 | [andrexibiza](https://github.com/andrexibiza) | 23 | 16 | 39–42 |
| 100 | #94–106 | [mnajafian-nv](https://github.com/mnajafian-nv) | 38 | 1 | 39–42 |
