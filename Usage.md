# API 명세서
1. Match
2. Player
3. Report
4. Share

## 1. Match

### [admin] 매치 조회 (페이징)

`GET` `/matches`

- Parameters
    - size : 한 페이지에 조회할 매치 개수
    - page : 조회할 페이지 번호

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": {
        "displayPagesNum": int,
        "paginationStartNum": int,
        "paginationEndNum": int,
        "content": MatchRes[]
    }
}
```

**403**

```json
{
    "status": 403,
    "success": false,
    "result": {
        "message": "접근 권한이 없습니다."
    }
}
```

### [admin] 매치 삭제

`DELETE` `/matches/{id}`

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": {
        "id": string
    }
}
```

**403**

```json
{
    "status": 403,
    "success": false,
    "result": {
        "message": "접근 권한이 없습니다."
    }
}
```

### 플레이어 매치 조회

`GET` `/matches/player/{nickname}`

- Parameters
    - size : 한 페이지에 조회할 매치 개수
    - page : 조회할 페이지 번호

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": {
        "player": string,
        "matches": {
            "displayPagesNum": int,
            "paginationStartNum": int,
            "paginationEndNum": int,
            "content": MatchStatsRes[]
    }
}
```

### Model

- MatchRes
    
    ```json
    {
        "id": string,
        "gameMode": {
            "eng": string,
            "kor": string
        },
        "MapName": {
            "eng": string,
            "kor": string
        },
        "MatchType": {
            "eng": string,
            "kor": string
        },
        "duration": int,
        "customMatch": boolean,
        "rosters": int,
        "createdAt": yyyy-MM-dd'T'hh:mm:ss
    }
    ```
    

- MatchStatsRes
    
    ```json
    {
        "match": MatchRes,
        "roster": RosterRes,
        "stats": PariticipantRes
    }
    ```
    

- RosterRes
    
    ```json
    {
        "won": boolean,
        "participants": ParticipantRes
    }
    ```
    

- ParticipantRes
    
    ```json
    {
        "name": string,
        "rank": int,
        "kills": int,
        "assists": int,
        "damageDealt": float,
        "revives": int,
    }
    ```
    

## 2. Player

### 전적 갱신

`PATCH` `/players/{nickname}`

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": null
}
```

**404**

```json
{
    "status": 404,
    "success": false,
    "result": {
        "message": "해당 플레이어를 찾을 수 없습니다."
    }
}
```

## 3. Report

### 매치 분석

`GET` `/report/match/{matchId}/player/{nickname}`

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": {
        "matchInfo": MatchInfoRes,
        "matchResult": MatchResultRes,
        "data": AnalyzerRes
    }
}
```

**404**

```json
{
    "status": 404,
    "success": false,
    "result": {
        "message": "해당 매치를 찾을 수 없습니다."
    }
}
```

```json
{
    "status": 404,
    "success": false,
    "result": {
        "message": "잘못된 플레이어 이름입니다."
    }
}
```

### Model

- MatchInfoRes
    
    ```json
    {
        "id": string,
        "matchType": {
            "eng": string,
            "kor": string
        },
        "mapName": {
            "eng": string,
            "kor": string
        },
        "gameMode": {
            "eng": string,
            "kor": string
        },
        "createdAt": yyyy-MM-dd'T'hh:mm:ss,
        "duration": int
    }
    ```
    
- MatchResultRes
    
    ```json
    {
        "rank": int,
        "rosters": int,
        "member": string[],
        "kills": int,
        "assists": int,
        "damageDealt": float,
        "revives": int
    }
    ```
    
- AnalyzerRes
    
    ```json
    {
        "killLog": KillLogRes[],
        "damageLog": DamageLogRes[],
        "player": int,
        "bot": int,
        "victimPlayerDamageDealt": {
            victimName: {
                attackerName: float
            }
        },
        "victimDamageLog": {
            victimName: DamageLogRes[]
        },
        "charts": {
            "phaseDamageChart": {
                "datasets": {
                    "data": float[]
                }
            },
            "contributeDamageChart": {
                "datasets": {
                    "data": float[],
                    "label": string
                }[],
                "labels": string[]
            }
        }
    }
    ```
    
- KillLogRes
    
    ```json
    {
        "timestamp": yyyy-MM-dd'T'hh:mm:ss,
        "victim": CharacterRes,
        "dBNOMaker": CharacterRes,
        "dBNOInfo": DamageInfoRes,
        "finisher": CharacterRes,
        "finishInfo": DamageInfoRes,
        "killer": CharacterRes,
        "killInfo": DamageInfoRes,
        "suicide": boolean
    }
    ```
    
- DamageLogRes
    
    ```json
    {
        "timestamp": yyyy-MM-dd'T'hh:mm:ss,
        "attacker": CharacterRes,
        "victim": CharacterRes,
        "damageTypeCategory": {
            "eng": string,
            "kor": string
        },
        "damageReason": {
            "eng": string,
            "kor": string
        },
        "damageCauserName": {
            "eng": string,
            "kor": string
        },
        "damage": float,
        "phase": int
    }
    ```
    
- CharacterRes
    
    ```json
    {
        "name": string,
        "teamId": int,
        "health": float,
        "ranking": int,
        "accountId": string,
        "bot": boolean
    }
    ```
    
- DamageInfoRes
    
    ```json
    {
        "damageReason": {
            "eng": string,
            "kor": string
        },
        "damageTypeCategory": {
            "eng": string,
            "kor": string
        },
        "damageCauserName": {
            "eng": string,
            "kor": string
        },
        "distance": float
    }
    ```

## 4. Share
### 링크 공유
`POST` `/share`

***Request***

```json
{
    "link": "/report/~"
}
```

***Response***

**200**

```json
{
    "status": 200,
    "success": true,
    "result": {
        "path": "/share/bf9da~"
    }
}
```

### 숏링크 검색
`GET` `/share/{id}`

***Response***

**200**
```json
{
    "status": 200,
    "success": true,
    "result": {
        "path": "/report/~~",
    }
}
```

# 페이지 사용법

## 유저 검색
![홈페이지](https://github.com/menuhwang/pubg-analyzer/blob/main/assets/home.png)

배틀그라운드 닉네임으로 유저를 검색해주세요.

## 전적 갱신
![매치_조회_페이지](https://github.com/menuhwang/pubg-analyzer/blob/main/assets/matches.png)

처음 조회하는 유저, 또는 최근 매치를 조회하기 위해서 파란색 전적 갱신 버튼을 눌러 전적을 갱신해주세요.

첫 전적 갱신의 경우 1분이상 소요될 수 있습니다.

## 북마크

전적 갱신 우측에 노란 북마크 버튼을 눌러 북마크에 추가할 수 있습니다.

홈페이지에서 추가된 북마크를 확인할 수 있습니다.

## 경기 분석

매치 조회 페이지에서 분석을 원하는 매치의 파란색 화살표를 클릭하면 해당 매치의 분석 결과를 확인 할 수 있습니다.

경기 분석이 처음 진행되는 경우 30초 이상 소요될 수 있습니다.

![매치_결과_분석_페이지](https://github.com/menuhwang/pubg-analyzer/blob/main/assets/analyze.png)

페이지 하단에 피해자 닉네임을 클릭하여 세부 데미지 로그를 확인할 수 있습니다.

또한, '전체 데미지 로그'를 클릭하여 매치 전체의 내 데미지 로그를 확인 할 수 있습니다.