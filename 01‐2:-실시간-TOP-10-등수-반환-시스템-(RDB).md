# Game Ranking System Architecture

- 실시간 게임 랭킹 시스템 아키텍처 설계
- Redis 사용 불가능 가정
- 이벤트 기반 아키텍처와 아웃박스 패턴을 활용

## 주요 기능

* [API 설계서](https://www.notion.so/artesuh/TOP-10-1f0e1ea9c279803f9705f1d42393363c?pvs=4)

## 핵심 컴포넌트

1. **원천 데이터 테이블**: 모든 사용자의 최신 점수 정보를 저장
2. **아웃박스 테이블**: 점수 변경 이벤트를 기록하여 시스템 복원력 제공
3. **TOP10 순위 테이블**: 상위 10명의 사용자 순위 정보만 저장

### 1. 원천 데이터 테이블 (GameRecord)
```sql
CREATE TABLE game_record (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id VARCHAR(50) NOT NULL,
    nickname VARCHAR(100) NOT NULL,
    profile_image_url VARCHAR(255),
    score INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_score (score DESC)
);
```

### 2. 아웃박스 테이블 (ScoreEvent)
```sql
CREATE TABLE score_event (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id VARCHAR(50) NOT NULL,
    score INT NOT NULL,
    event_type VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP,
    INDEX idx_status (status)
);
```

### 3. TOP10 순위 테이블 (TopRanking)
```sql
CREATE TABLE top_ranking (
    rank INT PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,
    nickname VARCHAR(100) NOT NULL,
    profile_image_url VARCHAR(255),
    score INT NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id)
);
```

## 데이터 흐름


```
1. 사용자 점수 발생
2. 최소 TOP10 점수와 비교 → 분기 처리
   a. 최소 점수보다 높음 → 아웃박스 + TOP10 테이블 즉시 업데이트
   b. 최소 점수보다 낮음 → 아웃박스만 업데이트
3. 사용자에게 현재 순위 응답 → 게임 완료 피드백
4. 백그라운드 프로세스 → 아웃박스 이벤트 처리
```

### 1. 점수 등록 프로세스
1. 클라이언트가 게임 점수 등록 요청
2. GameRankingController에서 요청 수신
3. GameRankingService에서 처리:
   - 아웃박스 테이블에 이벤트 기록
   - TOP10 최소 점수와 비교
   - 최소 점수보다 높을 경우 TOP10 테이블 즉시 업데이트
4. 사용자에게 현재 순위 응답

### 2. 백그라운드 프로세스
1. 아웃박스 테이블 모니터링
2. 미처리 이벤트 확인
3. 이벤트 처리:
   - TOP10 테이블 업데이트
   - 이벤트 상태 업데이트
4. 실패한 이벤트 재시도

## 아키텍처 특징

- 이벤트 기반 아키텍처로 시스템 복원력 확보
- 아웃박스 패턴으로 데이터 일관성 보장
- TOP10 테이블 분리로 조회 성능 최적화
- 백그라운드 프로세스로 비동기 처리

## 기술 스택

- Java 17
- Spring Boot 3.x
- MySQL 8
- Spring Data JPA
- Spring Events
- Swagger 3

## 알림 시스템

![discord alert](https://i.postimg.cc/MHNZR7SQ/2025-05-15-8-14-09.png)

* Discord 알림을 활용: 순위 변동 시의 알림 적용

## 모니터링 (추후 고려 사항)

- 이벤트 처리 상태 모니터링
- TOP10 테이블 업데이트 지연 모니터링
- 시스템 복원력 메트릭 수집