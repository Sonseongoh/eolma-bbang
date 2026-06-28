# eolma-bbang

얼마빵은 친구끼리 말로만 하던 약속과 장난 내기를 카드로 만들고, 인증하고, 결과를 남기는 폐쇄형 소셜 약속 게임 앱이다.

> 콜했으면 지켜라.

## Overview

얼마빵은 돈을 거는 베팅 앱이 아니다.
친구 사이에서 자주 나오는 "커피빵", "밥빵", "운동빵" 같은 가벼운 약속을 기록하고, 사진으로 인증하고, 결과를 재미있게 남기는 앱이다.

핵심은 다음 세 가지다.

- 말로 한 약속을 카드로 기록한다.
- 참여자가 인증하고 친구들이 판정한다.
- 결과와 전적이 친구방 안에 쌓인다.

## Problem

친구끼리 장난처럼 한 약속은 대부분 기록이 남지 않아 흐지부지 끝난다.

예시:

- 내일 헬스장 간다
- 늦으면 커피 산다
- 이번 주 술 안 먹는다
- 시험 점수 낮은 사람이 밥 산다
- 진 팀 팬이 프사 바꾼다

얼마빵은 이런 "말뿐인 약속"을 친구끼리 재미있게 박제하고 인증하게 만든다.

## Product Direction

- 불특정 다수 매칭이 아닌 폐쇄형 친구방 기반이다.
- 앱 안에서 실제 돈을 보관, 송금, 정산하지 않는다.
- 돈보다 인증, 기록, 벌칙, 놀림, 전적을 중심으로 한다.
- 카카오톡 공유를 통해 친구를 자연스럽게 초대한다.
- 진지한 습관 앱보다 친구 단톡방 같은 가벼운 톤을 지향한다.

## Target Users

1차 타깃:

- 20~30대 친구
- 커플
- 회사 동료
- 대학생
- 동아리 구성원

주요 사용 상황:

- 친구끼리 커피빵
- 회사 동료끼리 지각빵
- 커플끼리 운동빵
- 대학생끼리 과제빵
- 동아리끼리 벌칙빵
- 경기 결과 예측
- 금주, 다이어트, 공부, 운동 인증

## Core Experience

### 1. Friend Rooms

친한 친구끼리만 들어오는 폐쇄형 공간.

- 친구방 생성
- 초대 링크 공유
- 방 이름 설정
- 멤버 목록
- 방 안에서만 카드와 결과 확인

### 2. Bet Cards

약속 또는 내기를 카드 형태로 만든다.

입력 항목:

- 제목
- 참여자
- 조건
- 마감 시간
- 인증 방식
- 벌칙
- 공개 범위

예시:

```txt
제목: 내일 8시 헬스장 가기
조건: 오전 8시 30분 전까지 헬스장 사진 인증
참여자: 민수, 지훈
벌칙: 실패한 사람이 커피 사기
마감: 내일 오전 8시 30분
인증: 사진 인증
```

### 3. Call / No Call

상대방이 동의해야 얼마빵이 성립된다.

상태값:

- 대기중
- 콜
- 노콜
- 진행중
- 성공
- 실패
- 무효

### 4. Proof

약속 시간이 되면 참여자가 인증을 올린다.

초기 MVP 인증 방식:

- 사진 인증
- 친구 승인

향후 확장 가능:

- 영상 인증
- 텍스트 인증
- 위치 인증
- 시간 인증

### 5. Voting

친구방 멤버가 인증을 보고 결과를 판정한다.

- 성공
- 실패
- 애매함
- 무효

초기 MVP 판정 방식:

- 단순 투표 방식

### 6. Result Cards

결과가 확정되면 공유 가능한 결과 카드가 생성된다.

예시:

```txt
[얼마빵 결과]

민수 헬스빵 성공
지훈 커피빵 패배

콜했으면 지켜라.
```

결과 카드는 카카오톡이나 인스타 스토리에 공유할 수 있도록 만든다.

### 7. Records

친구끼리의 약속 이행 기록과 전적을 남긴다.

- 총 얼마빵 수
- 성공 횟수
- 실패 횟수
- 무효 횟수
- 약속 이행률
- 친구별 승패
- 가장 많이 진 사람
- 가장 많이 성공한 사람

## MVP Scope

### Included in v1

- 회원가입 없이 닉네임으로 시작
- 친구방 만들기
- 초대 링크 공유
- 얼마빵 카드 만들기
- 상대방 콜/노콜
- 사진 인증
- 성공/실패 판정
- 결과 카드 생성
- 친구방 피드

### Excluded from v1

- 실제 송금
- 앱 내 지갑
- 포인트 현금화
- AI 판정
- 카카오 로그인
- 복잡한 랭킹
- 유료 결제
- 불특정 다수 매칭
- 스포츠 베팅
- 자동 정산

## Validation Questions

이 프로젝트의 초기 목표는 완성형 앱이 아니라 아래 질문들을 검증하는 것이다.

핵심 검증 질문:

- 사람들이 진짜 친구에게 얼마빵 링크를 보낼까?

추가 검증 질문:

- 친구가 콜 버튼을 누를까?
- 사람들이 인증 사진을 올릴까?
- 결과 카드를 공유하고 싶어 할까?
- 친구방에서 반복적으로 새 얼마빵을 만들까?
- 돈 없이도 재미가 유지될까?

## First MVP Flow

```txt
친구방 생성
-> 얼마빵 카드 생성
-> 카톡 공유
-> 콜
-> 인증
-> 판정
-> 결과 카드 공유
```

이 흐름이 자연스럽게 작동하면 1차 MVP는 성공이다.

## Legal / Operating Principles

- 앱이 돈을 보관하지 않는다.
- 앱이 돈을 송금하지 않는다.
- 앱이 승자에게 금전 보상을 지급하지 않는다.
- 앱이 수수료를 받으며 내기를 중개하지 않는다.
- 불특정 다수 간 금전 내기를 제공하지 않는다.
- 벌칙은 친구끼리 정한 사회적 약속으로만 기록한다.
- 미성년자 사용 가능성을 고려해 현금성 기능은 넣지 않는다.

## Tone & Voice

얼마빵은 너무 진지하면 안 된다.
친구 단톡방처럼 가볍고 직관적인 말투를 사용한다.

예시 문구:

```txt
콜했으면 지켜라
말만 하지 말고 눌러
이거 안 하면 커피빵
입만 산 사람 +1
증거 없으면 실패
친구들이 보고 있다
오늘도 패배 적립
노콜은 인정 안 함
```

## Differentiators

1. 한국식 "빵" 문화에 최적화된 컨셉
2. 돈보다 친구 사이의 기록과 놀림 중심
3. 폐쇄형 친구방 기반 구조
4. 카카오톡 공유에 최적화된 유입 흐름
5. 결과 카드 중심의 바이럴 구조
6. 약속 인증과 소셜 게임의 결합
7. 실제 돈을 다루지 않아 운영 리스크가 낮음

## Suggested Tech Stack

Frontend:

- Expo
- React Native
- TypeScript

Backend:

- Supabase

Libraries:

- Expo Router
- Supabase JS
- Expo Image Picker
- Expo Notifications
- React Native Reanimated
- React Native View Shot

Storage:

- Supabase Database
- Supabase Storage

## Initial Data Model

### users

```txt
id
nickname
profile_image_url
created_at
```

### rooms

```txt
id
name
invite_code
created_by
created_at
```

### room_members

```txt
id
room_id
user_id
role
joined_at
```

### bets

```txt
id
room_id
title
description
creator_id
target_user_id
penalty
deadline
status
created_at
```

### bet_participants

```txt
id
bet_id
user_id
response_status
created_at
```

### proofs

```txt
id
bet_id
user_id
image_url
text
created_at
```

### votes

```txt
id
bet_id
user_id
vote_result
created_at
```

### results

```txt
id
bet_id
winner_user_id
loser_user_id
final_status
created_at
```

## Final Definition

얼마빵은 친구끼리 말로만 하던 약속과 장난 내기를 카드로 박제하고, 인증하고, 결과를 남기는 폐쇄형 소셜 약속 게임 앱이다.

돈을 거는 앱이 아니라, 친구 사이의 약속을 재미있게 지키게 만드는 앱이다.

슬로건:

```txt
얼마빵
콜했으면 지켜라.
```
