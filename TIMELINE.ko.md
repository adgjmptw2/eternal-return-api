# 이터널 리턴 경기 타임라인 API 가이드

`GET /v1/games/{gameId}/timeline`을 써 보고 정리한 글입니다. [공식 문서](https://developer.eternalreturn.io/static/media/OpenAPI_KR_20261216.html)만 봐서는 모르는 내용 위주입니다.

2026년 12월 23일 기준이고, 숫자는 끝난 경기 1,181판(랭크 1,077, 일반 104)에서 나온 값입니다. 그중 210판(4,773명)은 `/v1/games/{gameId}`와도 한 명씩 비교했습니다. 비공식 자료입니다. 키, 공통 오류, 코드 이름 찾기는 [실전 가이드](https://github.com/adgjmptw2/eternal-return-api/blob/main/GUIDE.ko.md)에 있습니다.

[English](https://github.com/adgjmptw2/eternal-return-api/blob/main/TIMELINE.md)

## 응답 내용

| 알 수 있음 | 알 수 없음 |
|---|---|
| 전설 이상 장비를 처음 낀 시각 | 킬, 데스, 어시스트 시각 |
| 특수 재료를 산 시각, 주운 시각 | 위치, 이동 경로, 지역 |
| 오브젝트를 처치한 팀과 시각 | 시간별 딜량, 레벨, 체력 |
| 항공 보급, 보리 상자, 키오스크 보급 상자에서 아이템을 처음 주운 팀 | 상자에서 나온 아이템 |
| 누가 누구를 언제 살렸는지 | 언제 죽었는지 |
| 1분마다 들고 있던 크레딧 | 영웅 이하 장비를 낀 시각 |

순위, 모드, 시작 시각, 경기 ID도 응답에 없습니다. `/v1/games/{gameId}`와 같이 써야 합니다.

응답의 `data` 안에 `gs`(경기 전체)와 `ts`(팀별)가 있습니다. 전체 형식은 아래 [TypeScript 예제](#typescript)에 있습니다.

## 조회되는 경기

| 경우 | 결과 |
|---|---|
| 랭크, 일반 | `200` |
| 코발트 프로토콜 | `404` (6판 모두) |
| 진행 중인 경기 | `404`, 끝나면 `200` |
| 2026년 11월 26일 23:31 전에 시작한 경기 | `404` |
| 없는 경기 ID | `404` |
| `0`, `-1`, `abc` 같은 잘못된 ID | `403 Wrong Parameters` |

- 위 코드는 모두 본문의 `code`입니다. **HTTP 상태는 200**으로 옵니다. 키가 없거나 틀릴 때만 HTTP 403입니다.
- 11월 26일 23시 31분 18초에 시작한 경기는 없고 53초에 시작한 경기부터 있습니다. 기준 시각은 랭크와 일반이 같습니다.
- `/v1/games`는 진행 중에도 끝난 팀의 행을 주지만, 타임라인은 경기가 끝나야 옵니다. 실시간으로 본 2판에서는 타임라인이 `/v1/games`의 1등 행보다 12~16초 먼저 나왔습니다. 끝난 직후에는 `/v1/games`에 1등 행이 아직 없을 수 있으니 잠시 뒤 다시 받으세요.
- 응답은 보통 19KB, gzip으로 3KB 정도입니다.

## 이름이 같은 필드

같은 이름이라도 위치에 따라 뜻이 다릅니다.

| 필드 | 뜻 |
|---|---|
| `ts[].t` | 팀 번호. 나머지 `t`는 시각(초)이고, `gs.rp[].t`만 페이즈 번호 |
| `gs.cc[].u[].c` | 보유 크레딧 |
| `ts[].us[].c` | 실험체 코드 |
| `ts[].kb` | 주인 없는 키오스크 보급 상자 중 팀이 처음 주운 것. `b`는 등급 |
| `ts[].us[].kb` | 플레이어가 산 특수 재료. `i`는 아이템 코드 |
| `us[].k`, `cr[].k` | 닉네임. `cr[].k`는 살아난 쪽 |

- 이벤트가 없으면 빈 배열이 아니라 **필드가 없습니다.** 오브젝트를 하나라도 처치한 팀은 43%뿐이라 `km`은 없는 때가 더 많습니다.
- `ts`는 팀 번호순이나 순위순이 아닙니다. `t`로 찾으세요.
- 이벤트 배열은 표본에서 모두 시간순입니다.

## 시각 맞추기

타임라인의 0초와 `/v1/games`의 `playTime` 0초는 다릅니다. `playTime`이 35~138초 더 길고(중앙값 약 1분), 차이는 경기마다 다릅니다. 한 경기 안에서는 같습니다. 브리핑룸에 있던 시간이 `playTime`에 들어가는 것으로 보입니다.

그래서 탈락 시각을 타임라인에 표시하려면 우승팀으로 차이를 구해서 빼야 합니다.

```text
차이      = 우승팀 playTime - gs.cc 마지막 t
탈락 시각 = 그 팀에서 가장 긴 playTime - 차이
```

사람 팀이 이긴 209판에서 확인한 결과입니다.

- 모든 경기에서 크레딧이 멈춘 구간과 1초 이내로 맞습니다. 크레딧 기록이 1분 간격이라 정확한 시점은 알 수 없고, 구간으로 비교한 값입니다.
- 2등 팀의 탈락 시각이 208판에서 경기가 끝난 시각과 같습니다.
- 순위가 바로 앞뒤인 두 팀 1,374쌍 중 2쌍만 순서가 뒤바뀝니다.

1등 행이 없는 경기와 AI 팀이 이긴 경기(210판 중 1판)에는 쓸 수 없습니다. 행이 없는 AI 팀이 이기면 끝난 경기에도 1등 행이 없습니다. 이때는 `가장 긴 timeSpentInBriefingRoom + 14`를 차이로 쓰면 비슷합니다. 위 209판 중 202판에서 3초 이내로 맞습니다.

`/v1/games`의 `totalVFCredits`(번 크레딧)와 `usedVFCredits`(쓴 크레딧)는 1분 단위 배열이고, 타임라인보다 **5초 늦게** 나뉩니다. `[m]` 칸은 m분 5초부터 (m+1)분 4초까지라서, 시각 `t`의 칸은 `floor((t - 5) / 60)`입니다.

## 크레딧(`gs.cc`)

- 그 시점의 보유 크레딧입니다. 포스 코어를 사면 350이 줄어서, 이 값만 그래프로 그리면 앞서는 팀의 크레딧이 적어 보입니다.
- 지금까지 번 크레딧은 `보유 크레딧 + 그때까지의 usedVFCredits 합`으로 구합니다. 보유 크레딧의 1분간 변화량은 88%가 같은 칸의 `totalVFCredits - usedVFCredits`와 10 이내로 맞습니다. 다음 분 첫 5초에 산 것은 이 칸에 들어가므로 그 가격만큼 차이가 납니다.
- **탈락한 플레이어도 끝까지 나옵니다.** 탈락한 뒤에는 값이 변하지 않습니다. 팀별로 비교할 때는 탈락 시각 이후 기록을 빼세요.
- 첫 기록은 0:59이고 60초마다 있습니다. 마지막 기록만 경기가 끝난 시각입니다. 1,181판 중 24판은 마지막 두 기록의 시각이 같고 값은 다릅니다. 마지막 것을 쓰세요.

## 페이즈(`gs.p`)

0~11페이즈의 시작 시각은 13.2~13.4 표본 전체에서 같습니다.

| 페이즈 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 초 | 0 | 145 | 255 | 395 | 515 | 645 | 755 | 855 | 965 | 1045 | 1125 | 1195 |

- 짝수 페이즈는 낮, 홀수 페이즈는 밤입니다. 알파는 3페이즈(2일차 밤), 오메가는 5페이즈(3일차 밤), 위클라인은 7페이즈(4일차 밤)에 나옵니다.
- 12페이즈부터는 경기마다 다릅니다. 12페이즈는 1195초쯤 두 팀 이하로 남아 있으면 1230초, 아니면 1245초에 시작합니다.
- 13페이즈는 3등 팀이 탈락할 때 시작합니다. 12페이즈 전에 이미 탈락했으면 12페이즈와 시각이 같습니다. 14페이즈는 13페이즈 60초 뒤입니다.
- 길이가 0초인 페이즈가 있어 `1230, 1230`처럼 같은 값이 이어질 수 있습니다. 시각 `t`의 페이즈는 `p[i] <= t`인 마지막 `i`로 찾으세요.
- 배열은 경기가 끝난 페이즈에서 멈춥니다. 길이는 6~15입니다.
- 패치로 바뀔 수 있으니 값을 고정하지 말고 `gs.p`를 읽으세요.

## 부활(`gs.rp`, `cr`)

`gs.rp[].t`는 "종료 페이즈"인데, **그 페이즈가 시작할 때** 끝난다는 뜻입니다. 2~4번은 `cr` 시각으로 확인한 내용이고, 1번은 추정입니다.

| `p` | 부활 방식 | 랭크 | 일반 |
|---|---|---|---|
| 1 | 무한 부활 | 2페이즈 전까지 | 3페이즈 전까지 |
| 2 | 자동 부활 | 4페이즈 전까지 | 4페이즈 전까지 |
| 3 | 크레딧 부활 | 8페이즈 전까지 | 8페이즈 전까지 |
| 4 | 루미 부활 | 11페이즈 전까지 | 11페이즈 전까지 |

- `cr`에는 크레딧 부활과 루미 부활이 함께 들어 있고 구분하는 값이 없습니다. 8페이즈가 시작하고(965초) 4초쯤 뒤에 부활이 크게 줄었다가 1000초쯤부터 다시 늘어나는데, 이후는 루미 부활로 보입니다. 8페이즈 시작 뒤 7초쯤까지는 진행 중이던 크레딧 부활이 섞입니다.
- 자동 부활은 기록되지 않습니다. 가장 이른 `cr`은 524초입니다.
- `cr`은 살린 사람 밑에 있습니다. 그 플레이어의 `cr` 개수는 `/v1/games`의 `creditRevivedOthersCount`와, `cr[].k`에 나온 횟수는 살아난 사람의 `creditRevivalCount`와 같습니다.

## 이벤트

**전설 장비(`us[].ei`)**
- 만든 시각이 아니라 처음 낀 시각입니다. 전설과 초월만 있습니다.
- 장비 칸은 5개지만 `ei`는 더 많을 수 있습니다. `ei`가 있는 플레이어의 19%는 같은 부위에 두 개 이상 있습니다. 완성 시각을 구하려면 `ItemWeapon`, `ItemArmor` 테이블로 부위를 찾아 묶으세요.
- 경기가 끝났을 때 낀 전설 이상 장비 15,612개는 모두 `ei`에 있습니다.

**재료 구매(`us[].kb`)**
- 특수 재료만 있습니다. `/v1/games`의 `itemTransferredConsole`에서 특수 재료만 추린 목록과 개수, 순서가 모두 같고, 타임라인에는 시각이 더 있습니다.
- 사고 나서 전설을 끼기까지 중앙값이 8초입니다. 구매 시각과 장착 시각은 거의 같은 정보입니다.

**재료 획득(`im`, `ic`)**
- 팀 단위라 누가 주웠는지는 모릅니다. `im`의 `t`는 잡은 시각이 아니라 주운 시각입니다.
- `im[].m`은 `/v2/data/Monster`의 `code`입니다. 늑대는 5, 변이 늑대는 16, 잠식 변이 늑대는 27로 따로 옵니다. `/v1/games`의 `killMonsters` 번호와 다릅니다.
- 채집(`ic`)은 표본에서 운석과 생명의 나무만 나옵니다.

**오브젝트 처치(`km`)**

| `m` | 오브젝트 | 가장 이른 처치 | 중앙값 | 경기당 |
|---|---|---|---|---|
| 8 | 알파 | 6:43 | 6:48 | 2마리 |
| 9 | 오메가 | 10:53 | 11:01 | 1마리 |
| 7 | 위클라인 | 14:24 | 14:37 | 1마리 |
| 10 | 감마 | 9:31 | 12:21 | 40%의 경기에만 |

- 감마를 빼면 나오자마자 잡히는 일이 많아 처치 시각은 경기마다 비슷합니다. 처치 시각보다 어느 팀이 잡았는지가 더 유용합니다.

**상자(`ab`, `bb`, `kb`)**
- 상자에서 아이템을 처음 주운 팀에만 기록됩니다.
- 표본에 나온 등급은 항공 보급이 4와 6, 보리 상자가 4와 5, 키오스크 보급 상자가 4~6입니다. 4가 영웅, 5가 전설, 6이 초월입니다.
- `bb`에는 영웅 이상 상자만 있습니다. `/v1/games`의 `getBoriReward`에는 희귀(3)도 있어서, 이 값이 있는 팀의 34%는 `bb`가 없습니다. 영웅 이상만 보면 4%입니다.

자주 쓰는 재료 코드: 운석 `401209`, 생명의 나무 `401208`, 미스릴 `401304`, 포스 코어 `401403`, VF 혈액 샘플 `401401`

## 기존 API와 합치기

- 타임라인에는 `userId`가 없습니다. 경기 ID와 닉네임으로 합치세요. 210판 4,773명이 모두 맞고, 팀 번호와 실험체도 같습니다.
- 닉네임은 경기 당시 닉네임입니다. 지금 닉네임으로 찾으면 안 맞을 수 있습니다.
- AI 플레이어도 보통 플레이어처럼 들어 있고 표시가 없습니다. `/v1/games`의 `mlbot`이 `true`인지 보세요. 예전에 있던 `isMLBot`은 이제 응답에 없습니다.

## 더 구할 수 있는 값

아래의 "차이"는 [시각 맞추기](#시각-맞추기)에서 구한 값입니다.

- **플레이어별 탈락 시각:** 그 플레이어의 `playTime - 차이`입니다. 팀보다 2초 이상 먼저 끝난 893명 모두 그 뒤로는 기록이 없습니다. 중간에 나간 시각도 이렇게 나옵니다. 부활한 죽음의 시각은 알 수 없습니다.
- **실제 시각:** 영상이나 방송과 맞출 때는 `startDtm + (우승팀 duration - gs.cc 마지막 t) + t`를 씁니다. `giveupDtm` 17건 중 15건이 2초 이내로 맞습니다. AI 팀이 이긴 경기에는 쓸 수 없습니다.
- **오브젝트를 처치한 플레이어:** 팀원의 `killMonsters`에서 `km[].m` 번호를 찾으세요. 7~10번은 두 API의 번호가 같습니다. 팀이 한 번만 처치한 919건 모두 한 명에게만 있습니다.
- **최종 장비를 완성한 시각:** `equipment`의 코드 다섯 개를 `ei`에서 찾아 가장 늦은 `t`를 쓰세요. 다섯 칸을 모두 전설 이상으로 끝낸 1,669명 중 509명은 그 전에 다른 장비로 다섯 칸을 채운 적이 있습니다.
- **경기 종료와 모드:** 타임라인이 `200`이면 끝난 경기입니다. `gs.rp`에서 `p`가 1인 항목의 `t`가 랭크는 2, 일반은 3입니다.

## 통계를 낼 때

- 오래 살아남은 팀일수록 이벤트가 많습니다. 랭크 110판에서 항공 보급을 2개 이상 먹은 팀은 TOP 3가 69%, 하나도 못 먹은 팀은 11%입니다. 보급 덕분이라고 단정할 수 없으니, 같은 시각에 살아 있던 팀끼리 비교하세요.
- 7팀 경기와 8팀 경기가 섞여 있습니다. 팀 수만으로도 TOP 3 비율이 43%와 38%로 다릅니다.
- AI가 있는 경기는 빼세요. 일반 100판 중 14판, 랭크 110판 중 3판에 있습니다.

## 예제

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
    if body["code"] == 404:  # HTTP 상태는 200이다
        return None
    if body["code"] != 200:
        raise RuntimeError(f"{body['code']} {body.get('message')}")
    return body


def load_game(game_id):
    timeline = get(f"/v1/games/{game_id}/timeline")
    if timeline is None:
        return None  # 진행 중, 코발트, 2026-11-26 이전 경기
    game, teams = timeline["data"]["gs"], timeline["data"]["ts"]
    rows = {r["nickname"]: r for r in get(f"/v1/games/{game_id}")["userGames"]}

    end = game["cc"][-1]["t"]
    winner = [r["playTime"] for r in rows.values() if r["gameRank"] == 1 and not r.get("mlbot")]
    offset = max(winner) - end if winner else None

    result = []
    for team in teams:
        members = [rows[u["k"]] for u in team["us"] if u["k"] in rows]
        if not members:
            continue  # 아직 /v1/games에 행이 없는 팀
        last = max(members, key=lambda m: m["playTime"])  # 중간에 나간 팀원의 행은 순위가 다를 수 있다
        out = None if offset is None else min(end, last["playTime"] - offset)
        result.append({
            "team": team["t"],
            "rank": last["gameRank"],
            "out": out,  # 타임라인 기준 탈락 시각(초)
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

`target`은 ES2022 이상이어야 합니다.

```ts
type At = { t: number }

export type Timeline = {
  gs: {
    p?: number[] // 페이즈 시작 시각(초)
    rp: { p: 1 | 2 | 3 | 4; t: number }[] // 부활 방식, 끝나는 페이즈
    cc: (At & { u: { k: string; c: number }[] })[] // c = 보유 크레딧
  }
  ts: {
    t: number // 팀 번호
    us: {
      k: string
      c: number // 실험체 코드
      ei?: (At & { i: number })[] // 전설 이상 첫 장착
      kb?: (At & { i: number })[] // 특수 재료 구매
      cr?: (At & { k: string })[] // 살린 팀원
    }[]
    im?: (At & { i: number; m: number })[] // 야생동물 재료
    ic?: (At & { i: number })[] // 채집
    km?: (At & { m: number })[] // 오브젝트 처치
    ab?: (At & { b: number })[] // 항공 보급
    bb?: (At & { b: number })[] // 보리 상자
    kb?: (At & { b: number })[] // 키오스크 보급 상자
  }[]
}

type Row = { nickname: string; teamNumber: number; gameRank: number; playTime: number; mlbot?: boolean }

/** 팀 번호별 탈락 시각(타임라인 기준 초). 1등 행이 없거나 AI 팀이 이겼으면 null. */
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

## 확인하지 못한 것

- 타임라인 보관 기간(`/v1/games`는 약 90일)
- 이벤트 모드 지원 여부
- 타임라인 0초가 게임 화면에서 정확히 언제인지
