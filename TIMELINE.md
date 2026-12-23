# Eternal Return match timeline API: field guide

Notes from using `GET /v1/games/{gameId}/timeline`. The [official docs](https://developer.eternalreturn.io/static/media/OpenAPI_KR_20261216.html) (Korean) describe every field; this page is mostly about what they leave out.

Checked on December 23, 2026, on 1,181 finished games (1,077 ranked, 104 normal). 210 of them (4,773 players) were also compared row by row with `/v1/games/{gameId}`. Unofficial. Keys, common errors and code lookups are in the [field guide](https://github.com/adgjmptw2/eternal-return-api/blob/main/GUIDE.md).

[한국어](https://github.com/adgjmptw2/eternal-return-api/blob/main/TIMELINE.ko.md)

## Response contents

| In the response | Not in the response |
|---|---|
| When a player first equipped each Legendary or better item | When kills, deaths and assists happened |
| When special materials were bought or picked up | Positions, routes, areas |
| Which team killed an objective, and when | Damage, level or HP over time |
| Which team first picked up an item from an air supply, Bori box or kiosk drop | What was in the box |
| Who revived whom, and when | When a player died |
| Credits held, once a minute | When Epic and lower items were equipped |

It also has no rank, mode, start time or game id. Use it together with `/v1/games/{gameId}`.

Inside `data`, `gs` is the whole game and `ts` has one entry per team. The full shape is in the [TypeScript example](#typescript).

## Supported games

| Game | Result |
|---|---|
| Ranked, normal | `200` |
| Cobalt Protocol | `404` (6 of 6 games) |
| Still running | `404`, then `200` once it ends |
| Started before 23:31 on November 26, 2026 (KST) | `404` |
| Unknown game id | `404` |
| Bad id, such as `0`, `-1` or `abc` | `403 Wrong Parameters` |

- These are the `code` in the body. **The HTTP status is 200.** Only a missing or wrong key gives HTTP 403.
- A game that started at 23:31:18 on November 26 has no timeline, and one that started at 23:31:53 does. The cutoff is the same for ranked and normal.
- `/v1/games` returns rows for teams that are out while the game is still running. The timeline appears only after the game ends. In 2 games checked live, the timeline appeared 12 to 16 seconds before the rank 1 rows showed up in `/v1/games`. Right after a game, those rows can still be missing, so fetch them again a little later.
- A response is about 19 KB, or 3 KB gzipped.

## Same name, different meaning

| Field | Meaning |
|---|---|
| `ts[].t` | Team number. Every other `t` is a time in seconds, except `gs.rp[].t`, which is a phase number |
| `gs.cc[].u[].c` | Credits held |
| `ts[].us[].c` | Character code |
| `ts[].kb` | Ownerless kiosk drops the team was first to loot. `b` is the grade |
| `ts[].us[].kb` | Special materials the player bought. `i` is the item code |
| `us[].k`, `cr[].k` | Nickname. In `cr[]`, the player who was revived |

- With no events, **the field is missing**, not an empty array. Only 43% of teams killed an objective, so `km` is missing more often than not.
- `ts` is not sorted by team number or rank. Look teams up by `t`.
- Event arrays were always in time order.

## Lining up the clocks

Second 0 of the timeline is not second 0 of `playTime` in `/v1/games`. `playTime` is 35 to 138 seconds longer (median about 1 minute). The gap differs from game to game but is the same for everyone in one game. It looks like `playTime` includes the time in the briefing room.

To put a team's elimination on the timeline, take the gap from the winning team:

```text
gap         = winner's playTime - last gs.cc t
elimination = longest playTime in the team - gap
```

On the 209 games a human team won:

- In every game it was within 1 second of the interval in which credits stop changing. Credits are recorded once a minute, so this only gives an interval, not an exact time.
- In 208 games the runner-up was eliminated at the exact end of the game.
- Of 1,374 pairs of consecutively ranked teams, 2 were in the wrong order.

It does not work for a game without a rank 1 row, or when an AI team wins (1 of 210 games). When an AI team without rows wins, even a finished game has no rank 1 row. In those games, `longest timeSpentInBriefingRoom + 14` is a close substitute for the gap: within 3 seconds in 202 of the 209 games above.

`totalVFCredits` (earned) and `usedVFCredits` (spent) in `/v1/games` are per-minute arrays that run **5 seconds behind** the timeline. Slot `[m]` covers m:05 to (m+1):04, so the slot for time `t` is `floor((t - 5) / 60)`.

## Credits (`gs.cc`)

- These are the credits held at that moment. Buying a Force Core drops the value by 350, so a chart of it alone can make a leading team look low on credits.
- Credits earned so far = credits held + the sum of `usedVFCredits` so far. The change in credits held over a minute was within 10 of `totalVFCredits - usedVFCredits` for that slot 88% of the time. A purchase in the first 5 seconds of the next minute is already in this slot, so the result is off by its price.
- **Eliminated players stay in every snapshot**, frozen at their last value. Drop them after elimination when comparing teams.
- The first snapshot is at 0:59, then one every 60 seconds. The last one is at the end of the game. In 24 of 1,181 games the last two have the same time but different values. Use the last one.

## Phases (`gs.p`)

Phases 0 to 11 started at the same second in every game from 13.2 to 13.4.

| Phase | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Second | 0 | 145 | 255 | 395 | 515 | 645 | 755 | 855 | 965 | 1045 | 1125 | 1195 |

- Even phases are day and odd phases are night. Alpha appears in phase 3 (night 2), Omega in phase 5 (night 3) and Wickeline in phase 7 (night 4).
- From phase 12 on it varies. Phase 12 starts at 1230 if no more than two teams are left at about 1195, otherwise at 1245.
- Phase 13 starts when the third-place team is eliminated. If that happened before phase 12, both have the same time. Phase 14 is 60 seconds after phase 13.
- A phase can last 0 seconds, so values can repeat (`1230, 1230`). The phase at time `t` is the last `i` with `p[i] <= t`.
- The array stops at the phase the game ended in. Its length was 6 to 15.
- A patch can change these numbers, so read `gs.p` instead of hardcoding them.

## Revives (`gs.rp`, `cr`)

The docs call `gs.rp[].t` the end phase. The revive type ends **when that phase starts**. The times in `cr` confirm this for types 2 to 4; type 1 is assumed to work the same way.

| `p` | Revive type | Ranked | Normal |
|---|---|---|---|
| 1 | Unlimited | Before phase 2 | Before phase 3 |
| 2 | Automatic | Before phase 4 | Before phase 4 |
| 3 | Credit | Before phase 8 | Before phase 8 |
| 4 | Lumi | Before phase 11 | Before phase 11 |

- `cr` holds both credit revives and Lumi revives, with nothing to tell them apart. About 4 seconds after phase 8 starts (965 s) revives drop sharply, then pick up again from about 1000 s. The later ones appear to be Lumi revives. Credit revives already under way still finish up to about 7 seconds into phase 8.
- Automatic revives are not recorded. The earliest `cr` was at 524 s.
- `cr` sits under the reviver. The length of a player's `cr` always matched their `creditRevivedOthersCount` in `/v1/games`, and the times a player appears in `cr[].k` matched their `creditRevivalCount`.

## Events

**Legendary items (`us[].ei`)**

- The time is when the item was first equipped, not crafted. Only Legendary and Mythic items are listed.
- There are five equipment slots, but `ei` can be longer. 19% of players with `ei` had two or more items for one slot. To find when a build was complete, look up slots in the `ItemWeapon` and `ItemArmor` tables and group by them.
- All 15,612 Legendary or better items equipped at the end of a game were in `ei`.

**Materials bought (`us[].kb`)**

- Special materials only. The items and their order match the special materials in `itemTransferredConsole` in `/v1/games`; the timeline adds the time.
- The median gap from buying one to equipping a Legendary is 8 seconds, so the two times say nearly the same thing.

**Materials picked up (`im`, `ic`)**

- Recorded per team, not per player. `t` in `im` is when the material was picked up, not when the animal died.
- `im[].m` is the `code` in `/v2/data/Monster`. A wolf is 5, a mutant wolf 16 and a corrupted mutant wolf 27. These are not the numbers in `killMonsters` in `/v1/games`.
- `ic` only had meteorites and trees of life.

**Objective kills (`km`)**

| `m` | Objective | Earliest kill | Median | Per game |
|---|---|---|---|---|
| 8 | Alpha | 6:43 | 6:48 | 2 |
| 9 | Omega | 10:53 | 11:01 | 1 |
| 7 | Wickeline | 14:24 | 14:37 | 1 |
| 10 | Gamma | 9:31 | 12:21 | In 40% of games |

- Except for Gamma, objectives often die as soon as they appear, so the time barely changes between games. Which team got the kill is more useful.

**Boxes (`ab`, `bb`, `kb`)**

- Only the first team to pick up an item from the box is recorded.
- Grades seen: 4 and 6 for air supplies, 4 and 5 for Bori boxes, 4 to 6 for kiosk drops. 4 is Epic, 5 Legendary and 6 Mythic.
- `bb` only has Epic or better boxes. `getBoriReward` in `/v1/games` also counts Rare (3) ones, so 34% of teams with a `getBoriReward` have no `bb`. With an Epic or better reward it is 4%.

Material codes: Meteorite `401209`, Tree of Life `401208`, Mythril `401304`, Force Core `401403`, VF Blood Sample `401401`

## Joining with `/v1/games`

- There is no `userId`. Join on game id and nickname. All 4,773 players in 210 games matched, with the same team number and character.
- The nickname is the one from the time of the game, so a current nickname may not match.
- AI players are listed like anyone else, with no flag. Check `mlbot` in `/v1/games`. The older `isMLBot` field is no longer in the response.

## What else you can work out

"Gap" below is the value from [Lining up the clocks](#lining-up-the-clocks).

- **When each player was out:** their own `playTime - gap`. All 893 players who ended 2 seconds or more before their team have no later events. This also gives the time a player left. Deaths they were revived from have no time.
- **Real time:** to line up with a video or stream, use `startDtm + (winner's duration - last gs.cc t) + t`. It was within 2 seconds of `giveupDtm` in 15 of 17 cases. It does not work when an AI team wins.
- **Who killed an objective:** look up the `km[].m` number in each teammate's `killMonsters`. Numbers 7 to 10 are the same in both APIs. In all 919 cases where a team killed one once, exactly one player has it.
- **When the final build was done:** find the five `equipment` codes in `ei` and take the latest `t`. Of 1,669 players who ended with five Legendary or better items, 509 had filled all five slots earlier with a different set.
- **Finished or not, and the mode:** a `200` means the game is over. In `gs.rp`, the entry with `p` 1 has `t` 2 in ranked and 3 in normal games.

## Statistics

- Teams that live longer have more events. In 110 ranked games, 69% of teams with two or more air supplies placed in the top 3, against 11% of teams with none. That alone does not mean the air supplies caused it, so compare teams that were alive at the same time.
- Games have 7 or 8 teams, so the share of teams in the top 3 is 43% or 38% to begin with.
- Leave out games with AI players: 14 of 100 normal games and 3 of 110 ranked games.

## Examples

### Python

```python
import os
import requests

session = requests.Session()
session.headers["x-api-key"] = os.environ["ER_API_KEY"]


def get(path):
    res = session.get("https://open-api.bser.io" + path, timeout=30)
    res.raise_for_status()
    body = res.json()
    if body["code"] == 404:  # the HTTP status is 200
        return None
    if body["code"] != 200:
        raise RuntimeError(f"{body['code']} {body.get('message')}")
    return body


def load_game(game_id):
    timeline = get(f"/v1/games/{game_id}/timeline")
    if timeline is None:
        return None  # still running, Cobalt, or before 2026-11-26
    game, teams = timeline["data"]["gs"], timeline["data"]["ts"]
    rows = {r["nickname"]: r for r in get(f"/v1/games/{game_id}")["userGames"]}

    end = game["cc"][-1]["t"]
    winner = [r["playTime"] for r in rows.values() if r["gameRank"] == 1 and not r.get("mlbot")]
    offset = max(winner) - end if winner else None

    result = []
    for team in teams:
        members = [rows[u["k"]] for u in team["us"] if u["k"] in rows]
        if not members:
            continue  # no rows in /v1/games yet
        last = max(members, key=lambda m: m["playTime"])  # a teammate who left early can have a different rank
        out = None if offset is None else min(end, last["playTime"] - offset)
        result.append({
            "team": team["t"],
            "rank": last["gameRank"],
            "out": out,  # elimination, in timeline seconds
            "ai": all(m.get("mlbot") for m in members),
            "objectives": team.get("km", []),
            "players": [
                {"name": u["k"], "character": u["c"], "legendary": u.get("ei", []),
                 "bought": u.get("kb", []), "revived": u.get("cr", [])}
                for u in team["us"]
            ],
        })
    return sorted(result, key=lambda t: t["rank"])
```

### TypeScript

Needs `target` ES2022 or later.

```ts
type At = { t: number }

export type Timeline = {
  gs: {
    p?: number[] // phase start, seconds
    rp: { p: 1 | 2 | 3 | 4; t: number }[] // revive type, end phase
    cc: (At & { u: { k: string; c: number }[] })[] // c = credits held
  }
  ts: {
    t: number // team number
    us: {
      k: string
      c: number // character code
      ei?: (At & { i: number })[] // first equip, Legendary or better
      kb?: (At & { i: number })[] // special materials bought
      cr?: (At & { k: string })[] // teammates revived
    }[]
    im?: (At & { i: number; m: number })[] // materials from animals
    ic?: (At & { i: number })[] // gathered
    km?: (At & { m: number })[] // objective kills
    ab?: (At & { b: number })[] // air supplies
    bb?: (At & { b: number })[] // Bori boxes
    kb?: (At & { b: number })[] // kiosk drops
  }[]
}

type Row = { nickname: string; teamNumber: number; gameRank: number; playTime: number; mlbot?: boolean }

/** Elimination per team number, in timeline seconds. Null without a rank 1 row or when an AI team wins. */
export function teamExits(data: Timeline, rows: Row[]): Map<number, number> | null {
  const end = data.gs.cc.at(-1)!.t
  const winner = rows.filter((r) => r.gameRank === 1 && !r.mlbot).map((r) => r.playTime)
  if (winner.length === 0) return null
  const offset = Math.max(...winner) - end
  const exits = new Map<number, number>()
  for (const r of rows) {
    exits.set(r.teamNumber, Math.max(exits.get(r.teamNumber) ?? 0, Math.min(end, r.playTime - offset)))
  }
  return exits
}
```

## Not checked

- How long timelines are kept. `/v1/games` keeps about 90 days.
- Whether event modes have them.
- What exactly happens in the game at second 0 of the timeline.
