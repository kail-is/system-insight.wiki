# Game Ranking System

- 실시간 게임 랭킹 시스템 (TOP 10의 점수 반환)
- Redis의 ZSET을 활용하여 DB IO 감소 / 실시간 반환성 증대

## 주요 기능

* [API 설계서](https://www.notion.so/artesuh/TOP-10-1f0e1ea9c279803f9705f1d42393363c?pvs=4)

### 1. 게임 점수 등록
```http
POST /game/scores
Content-Type: application/json

{
  "nickname": "PlayerOne",
  "userId": "khs",
  "profileImageUrl": "https://cdn.example.com/images/player1.png",
  "score": 150
}
```

### 2. TOP 10 랭킹 조회
```http
GET /game-ranking/top10
```

응답 예시:
```json
[
  {
    "rank": 1,
    "nickname": "DragonSlayer",
    "profileImageUrl": "https://cdn.example.com/images/dragon.png",
    "totalScore": 980,
    "lastPlayedAt": "2024-03-27T12:45:00Z"
  }
]
```


## 주요 흐름도

### 1. 점수 등록 흐름
1. 클라이언트가 게임 점수 등록 요청
2. GameRankingController에서 요청 수신
3. GameRankingService에서 처리:
   - Redis ZSET에 점수 등록 (RANKING_KEY)
   - Redis Hash에 사용자 프로필 정보 저장
   - JPA를 통해 GameRecord 영구 저장
4. 캐시 무효화 (@CacheEvict)

### 2. 랭킹 조회 흐름

1. 클라이언트가 TOP 10 랭킹 조회 요청
2. GameRankingController에서 요청 수신
3. GameRankingService에서 처리:
   - Redis ZSET에서 TOP 10 조회
   - Redis에 데이터가 없는 경우:
     - Database에서 GameRecord 조회
     - Redis에 데이터 복원
   - 사용자 프로필 정보 조회
4. 랭킹 정보 응답

## 아키텍처

- 헥사고날 아키텍처 적용
- Redis ZSET을 활용한 실시간 랭킹 구현
- JPA를 통한 영구 데이터 저장
- Redis 캐싱 전략 (TTL: 1시간)
- 추후 캐시 스탬피드 / Rate Limit을 고려할 수 있음


## 기술 스택

- Java 17
- Spring Boot 3.x
- Redis 7
- MySQL 8
- JPA
- Swagger 3

## API 문서

* Swagger UI를 통해 API 문서 확인 가능 
```
http://localhost:8080/swagger-ui.html
```