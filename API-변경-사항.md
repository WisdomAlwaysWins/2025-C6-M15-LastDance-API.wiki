# LastDance API 변경사항 (작가 인증 & 반응 기능)

**배포 일자**: 2025년 11월 14일  
**서버**: Test 서버  
**주요 변경**: 작가 로그인 시스템, 작가 반응 기능, 푸시 알림, 이미지 매칭

---

## 📋 목차

- [[🆕 새로 추가된 API](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#-%EC%83%88%EB%A1%9C-%EC%B6%94%EA%B0%80%EB%90%9C-api)](#-새로-추가된-api)
- [[🔄 변경된 API (Breaking Changes)](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#-%EB%B3%80%EA%B2%BD%EB%90%9C-api-breaking-changes)](#-변경된-api-breaking-changes)
- [[📊 Schema 변경사항](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#-schema-%EB%B3%80%EA%B2%BD%EC%82%AC%ED%95%AD)](#-schema-변경사항)
- [[🔐 인증 헤더](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#-%EC%9D%B8%EC%A6%9D-%ED%97%A4%EB%8D%94)](#-인증-헤더)
- [[📱 iOS 연동 가이드](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#-ios-%EC%97%B0%EB%8F%99-%EA%B0%80%EC%9D%B4%EB%93%9C)](#-ios-연동-가이드)
- [[⚠️ 주의사항](https://claude.ai/chat/508e5124-bc5b-420c-b2ac-3f5c867d1e1c#%EF%B8%8F-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD)](#️-주의사항)

---

## 🆕 새로 추가된 API

### 1. 작가 인증 시스템

#### `POST /api/v1/artists/login` - 작가 로그인 ✨

6자리 로그인 코드로 작가 인증 및 UUID 획득

**Request:**
```http
POST /api/v1/artists/login
Content-Type: application/json

{
  "login_code": "aB3!x9"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "김작가",
  "bio": "현대미술 작가",
  "email": "artist@example.com"
}
```

**특징:**
- ✅ 로그인 코드: 숫자 + 영문 대소문자 + 특수문자 조합 (6자)
- ✅ UUID는 **로그인 시에만 제공** (보안 강화)
- ✅ 이후 모든 작가 API 요청에 `X-Artist-UUID` 헤더 사용

---

#### `POST /api/v1/artists/{artist_id}/regenerate-login-code` - 로그인 코드 재생성 ✨

**Request:**
```http
POST /api/v1/artists/1/regenerate-login-code
X-API-Key: your-admin-key
```

**Response (200 OK):**
```json
{
  "id": 1,
  "uuid": "a1b2c3d4-...",
  "name": "김작가",
  "login_code": "cD4#y7",
  "login_code_created_at": "2025-11-14T10:00:00Z"
}
```

---

#### `POST /api/v1/artists/batch/generate-login-codes` - 일괄 코드 생성 ✨

로그인 코드가 없는 모든 작가에게 코드를 생성합니다.

**Request:**
```http
POST /api/v1/artists/batch/generate-login-codes
X-API-Key: your-admin-key
```

**Response (200 OK):**
```json
{
  "message": "3명의 작가에게 로그인 코드를 생성했습니다",
  "count": 3
}
```

---

### 2. 작가 이모지 시스템 ✨

#### `POST /api/v1/reactions/{reaction_id}/artist-emoji` - 이모지 남기기

작가가 관람객의 반응에 이모지를 남깁니다. (반응당 1개만 가능)

**Request:**
```http
POST /api/v1/reactions/1/artist-emoji
Content-Type: application/json
X-Artist-UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890

{
  "emoji_type": "emoji_1"
}
```

**Parameters:**
- `emoji_type`: `emoji_1`, `emoji_2`, `emoji_3`, `emoji_4`, `emoji_5` 중 하나

**Response (201 Created):**
```json
{
  "id": 1,
  "artist_id": 1,
  "artist": {
    "id": 1,
    "name": "김작가"
  },
  "reaction_id": 1,
  "emoji_type": "emoji_1",
  "created_at": "2025-11-14T15:00:00Z"
}
```

**Error Responses:**
- `401`: 유효하지 않은 UUID
- `404`: 반응 또는 작가를 찾을 수 없음
- `409`: 이미 이모지를 남김

---

#### `DELETE /api/v1/reactions/{reaction_id}/artist-emoji` - 이모지 삭제

**Request:**
```http
DELETE /api/v1/reactions/1/artist-emoji
X-Artist-UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Response (204 No Content)**

---

### 3. 작가 메시지 시스템 ✨

#### `POST /api/v1/reactions/{reaction_id}/artist-messages` - 메시지 보내기

작가가 관람객의 반응에 메시지를 보냅니다. (10자 이내, 여러 번 가능)

**Request:**
```http
POST /api/v1/reactions/1/artist-messages
Content-Type: application/json
X-Artist-UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890

{
  "message": "감사합니다!"
}
```

**Response (201 Created):**
```json
{
  "id": 1,
  "artist_id": 1,
  "artist": {
    "id": 1,
    "uuid": "a1b2c3d4-...",
    "name": "김작가"
  },
  "reaction_id": 1,
  "message": "감사합니다!",
  "created_at": "2025-11-14T15:00:00Z"
}
```

**제약사항:**
- 메시지 길이: 최소 1자, 최대 10자
- 공백만으로 구성 불가
- 수정/삭제 불가 (히스토리 유지)
- 여러 번 보낼 수 있음

---

#### `GET /api/v1/reactions/{reaction_id}/artist-messages` - 메시지 목록 조회

**Request:**
```http
GET /api/v1/reactions/1/artist-messages
```

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "artist_id": 1,
    "artist": {
      "id": 1,
      "uuid": "a1b2c3d4-...",
      "name": "김작가"
    },
    "reaction_id": 1,
    "message": "감사합니다!",
    "created_at": "2025-11-14T15:00:00Z"
  }
]
```

---

### 4. 작품 이미지 매칭 ✨

#### `POST /api/v1/artworks/match` - 작품 이미지 매칭

업로드된 이미지와 유사한 작품을 데이터베이스에서 찾습니다.

**Request:**
```http
POST /api/v1/artworks/match
Content-Type: application/json

{
  "image_base64": "iVBORw0KGgoAAAANSUhEUgAA...",
  "threshold": 0.5
}
```

**Parameters:**
- `image_base64` (string, required): Base64로 인코딩된 작품 이미지
- `threshold` (number, optional): 유사도 임계값 (0.0 ~ 1.0, 기본값: 0.7, 권장값: 0.5)

**Response (200 OK):**
```json
{
  "matched": true,
  "total_matches": 3,
  "threshold": 0.5,
  "results": [
    {
      "artwork_id": 1,
      "title": "Water Lilies",
      "artist_id": 1,
      "artist_name": "Claude Monet",
      "thumbnail_url": "https://...",
      "similarity": 0.9773,
      "exhibitions": [
        {
          "id": 1,
          "title": "인상주의의 거장들",
          "venue_name": "국립현대미술관",
          "start_date": "2025-01-01",
          "end_date": "2025-12-31",
          "cover_image_url": "https://..."
        }
      ]
    }
  ]
}
```

**특징:**
- ✅ DINOv2 모델 사용
- ✅ 평균 응답 시간: 1.7초
- ✅ pgvector 기반 벡터 유사도 검색

---

### 5. 디바이스 & 푸시 알림 ✨

#### `POST /api/v1/devices/register-token` - 디바이스 토큰 등록

**Request:**
```http
POST /api/v1/devices/register-token
Content-Type: application/json

{
  "visitor_id": 1,
  "device_token": "apns-device-token-here"
}
```

**Response (200 OK):**
```json
{
  "message": "디바이스 토큰이 등록되었습니다"
}
```

---

#### `PUT /api/v1/devices/{device_id}` - 디바이스 상태 변경

**Request:**
```http
PUT /api/v1/devices/1
Content-Type: application/json

{
  "is_active": false
}
```

---

#### `DELETE /api/v1/devices/unregister-token/{device_token}` - 디바이스 토큰 삭제

**Request:**
```http
DELETE /api/v1/devices/unregister-token/apns-token
```

---

#### `GET /api/v1/devices/visitor/{visitor_id}` - 관람객 디바이스 목록

**Request:**
```http
GET /api/v1/devices/visitor/1
```

---

#### `GET /api/v1/devices/artist/{artist_id}` - 작가 디바이스 목록

**Request:**
```http
GET /api/v1/devices/artist/1
```

---

#### `POST /api/v1/devices/send-notification` - 푸시 알림 전송

**Request:**
```http
POST /api/v1/devices/send-notification
Content-Type: application/json

{
  "visitor_id": 1,
  "title": "새로운 알림",
  "body": "작가가 회신을 남겼습니다",
  "use_sandbox": true
}
```

---

#### `POST /api/v1/reactions/test-artist-reply-notification` - 알림 테스트

**Request:**
```http
POST /api/v1/reactions/test-artist-reply-notification
Content-Type: application/x-www-form-urlencoded

visitor_id=1&exhibition_title=테스트 전시회
```

---

## 🔄 변경된 API (Breaking Changes)

### 1. Artists API - UUID 보안 강화 ⚠️

#### `GET /api/v1/artists` - 작가 목록 조회

**Before (Production):**
```json
{
  "id": 1,
  "uuid": "a1b2c3d4-...",  // ❌ UUID 노출됨
  "name": "김작가",
  "bio": "현대미술 작가",
  "email": "artist@example.com",
  "created_at": "2025-11-14T12:00:00Z",
  "updated_at": null
}
```

**After (Test):**
```json
{
  "id": 1,
  // uuid 제거됨! ✅
  "name": "김작가",
  "bio": "현대미술 작가",
  "email": "artist@example.com",
  "created_at": "2025-11-14T12:00:00Z",
  "updated_at": null
}
```

**변경 이유:**
- 보안 강화: UUID는 로그인 시에만 제공
- `login_code`도 공개 API에서 제외

**영향받는 API:**
- `GET /api/v1/artists`
- `GET /api/v1/artists/{artist_id}`
- `GET /api/v1/artists/uuid/{uuid}`

---

### 2. Reactions API - 작가 반응 추가 ⚠️

#### `GET /api/v1/reactions/{reaction_id}` - 반응 상세 조회

**Before (Production):**
```json
{
  "id": 1,
  "artwork": {...},
  "visitor": {...},
  "comment": "너무 아름다워요",
  "image_url": "https://...",
  "tags": [...]
}
```

**After (Test):**
```json
{
  "id": 1,
  "artwork": {...},
  "visitor": {...},
  "visit": {...},  // ✨ NEW
  "comment": "너무 아름다워요",
  "image_url": "https://...",
  "tags": [...],
  "artist_emojis": [  // ✨ NEW
    {
      "id": 1,
      "artist_id": 1,
      "artist_name": "김작가",
      "emoji_type": "emoji_1",
      "created_at": "2025-11-14T15:00:00Z"
    }
  ],
  "artist_messages": [  // ✨ NEW
    {
      "id": 1,
      "artist_id": 1,
      "artist_name": "김작가",
      "message": "감사합니다!",
      "created_at": "2025-11-14T15:00:00Z"
    }
  ]
}
```

**추가된 필드:**
- `visit`: 방문 기록 요약 정보 (nullable)
- `artist_emojis`: 작가가 남긴 이모지 목록
- `artist_messages`: 작가가 남긴 메시지 목록 (오래된 순)

---

### 3. Artworks API - 추가 필드 ✅

#### `GET /api/v1/artworks` & `GET /api/v1/artworks/{id}`

**Before (Production):**
```json
{
  "id": 1,
  "title": "Water Lilies",
  "artist_id": 1,
  "description": "...",
  "year": 1906,
  "thumbnail_url": "https://...",
  "created_at": "2025-11-14T12:00:00Z"
}
```

**After (Test):**
```json
{
  "id": 1,
  "title": "Water Lilies",
  "artist_id": 1,
  "artist_name": "Claude Monet",  // ✨ NEW
  "description": "...",
  "year": 1906,
  "thumbnail_url": "https://...",
  "reaction_count": 5,  // ✨ NEW
  "created_at": "2025-11-14T12:00:00Z"
}
```

**추가된 필드:**
- `artist_name`: 작가 이름
- `reaction_count`: 해당 작품의 반응 개수

---

### 4. Exhibitions API - 추가 필드 ✅

#### `GET /api/v1/exhibitions` & `GET /api/v1/exhibitions/{id}`

**Before (Production):**
```json
{
  "id": 1,
  "title": "인상주의의 거장들",
  "description_text": "...",
  "start_date": "2025-01-01",
  "end_date": "2025-12-31",
  "venue_id": 1,
  "cover_image_url": "https://...",
  "created_at": "2025-11-14T12:00:00Z"
}
```

**After (Test):**
```json
{
  "id": 1,
  "title": "인상주의의 거장들",
  "description_text": "...",
  "start_date": "2025-01-01",
  "end_date": "2025-12-31",
  "venue_id": 1,
  "venue_name": "국립현대미술관",  // ✨ NEW
  "cover_image_url": "https://...",
  "artists": [  // ✨ NEW
    {
      "id": 1,
      "name": "Claude Monet"
    }
  ],
  "created_at": "2025-11-14T12:00:00Z"
}
```

**추가된 필드:**
- `venue_name`: 전시 장소 이름
- `artists`: 참여 작가 목록

---

### 5. Tags API - category 필드 변경 ⚠️

#### `GET /api/v1/tags` & `GET /api/v1/tags/{id}`

**Before (Production):**
```json
{
  "id": 1,
  "name": "감동적이에요",
  "category_id": 1,  // ❌ Integer ID만
  "color_hex": "#FF0000"
}
```

**After (Test):**
```json
{
  "id": 1,
  "name": "감동적이에요",
  "category": {  // ✅ 객체로 변경
    "id": 1,
    "name": "감정",
    "color_hex": "#FF6B6B"
  },
  "color_hex": "#FF0000"
}
```

**주의:**
- ⚠️ `category_id` 직접 참조하는 코드 수정 필요
- ✅ `category.id`로 변경

---

### 6. Visit Histories API - 추가 필드 ✅

#### `GET /api/v1/visit-histories` & `GET /api/v1/visit-histories/{id}`

**Before (Production):**
```json
{
  "id": 1,
  "visitor_id": 1,
  "exhibition_id": 1,
  "visited_at": "2025-11-14T10:00:00Z"
}
```

**After (Test):**
```json
{
  "id": 1,
  "visitor_id": 1,
  "visitor_name": "홍길동",  // ✨ NEW
  "exhibition_id": 1,
  "exhibition_title": "인상주의 전시",  // ✨ NEW
  "visited_at": "2025-11-14T10:00:00Z",
  "reaction_count": 3  // ✨ NEW (Detail only)
}
```

**추가된 필드:**
- `visitor_name`: 관람객 이름
- `exhibition_title`: 전시 제목
- `reaction_count`: 해당 방문에서 작성한 반응 개수 (상세 조회 시)
- `reactions`: 반응 목록 (상세 조회 시)
- `exhibition`: 전시 요약 정보 (상세 조회 시)

---

## 📊 Schema 변경사항

### 새로 추가된 Schema ✨

#### `ArtistLoginRequest`
```json
{
  "login_code": "string (6자)"
}
```

#### `ArtistLoginResponse`
```json
{
  "id": "integer",
  "uuid": "string",  // ✨ 로그인 시에만 제공
  "name": "string",
  "bio": "string | null",
  "email": "string | null"
}
```

#### `ArtistPublicResponse`
```json
{
  "id": "integer",
  // uuid 제거됨
  "name": "string",
  "bio": "string | null",
  "email": "string | null",
  "created_at": "datetime",
  "updated_at": "datetime | null"
}
```

#### `ArtistResponse` (관리자 전용 - 변경됨)
```json
{
  "id": "integer",
  "uuid": "string",
  "name": "string",
  "bio": "string | null",
  "email": "string | null",
  "login_code": "string (6자)",  // ✨ NEW
  "login_code_created_at": "datetime",  // ✨ NEW
  "created_at": "datetime",
  "updated_at": "datetime | null"
}
```

#### `ArtistReactionEmojiCreate`
```json
{
  "emoji_type": "string"  // emoji_1 ~ emoji_5
}
```

#### `ArtistReactionEmojiResponse`
```json
{
  "id": "integer",
  "artist_id": "integer",
  "artist": {
    "id": "integer",
    "name": "string"
  },
  "reaction_id": "integer",
  "emoji_type": "string",
  "created_at": "datetime"
}
```

#### `ArtistReactionEmojiInReaction`
```json
{
  "id": "integer",
  "artist_id": "integer",
  "artist_name": "string",
  "emoji_type": "string",
  "created_at": "datetime"
}
```

#### `ArtistReactionMessageCreate`
```json
{
  "message": "string (1-10자)"
}
```

#### `ArtistReactionMessageResponse`
```json
{
  "id": "integer",
  "artist_id": "integer",
  "artist": {
    "id": "integer",
    "uuid": "string",
    "name": "string"
  },
  "reaction_id": "integer",
  "message": "string",
  "created_at": "datetime"
}
```

#### `ArtistReactionMessageInReaction`
```json
{
  "id": "integer",
  "artist_id": "integer",
  "artist_name": "string",
  "message": "string",
  "created_at": "datetime"
}
```

#### `ArtistSimple`
```json
{
  "id": "integer",
  "name": "string"
}
```

#### `ArtistSummary`
```json
{
  "id": "integer",
  "name": "string"
}
```

#### `ArtworkMatchRequest`
```json
{
  "image_base64": "string",
  "threshold": "number (0.0-1.0, default: 0.7)"
}
```

#### `ArtworkMatchResponse`
```json
{
  "matched": "boolean",
  "total_matches": "integer",
  "threshold": "number",
  "results": [...]
}
```

#### `ArtworkMatchResult`
```json
{
  "artwork_id": "integer",
  "title": "string",
  "artist_id": "integer",
  "artist_name": "string",
  "thumbnail_url": "string | null",
  "similarity": "number",
  "exhibitions": ["ExhibitionSummary"]
}
```

#### `ArtworkSummary`
```json
{
  "id": "integer",
  "title": "string",
  "artist_name": "string",
  "year": "integer | null",
  "thumbnail_url": "string | null"
}
```

#### `DeviceTokenRegister`
```json
{
  "visitor_id": "integer | null",
  "artist_id": "integer | null",
  "device_token": "string"
}
```

#### `DeviceResponse`
```json
{
  "id": "integer",
  "visitor_id": "integer | null",
  "artist_id": "integer | null",
  "device_token": "string",
  "is_active": "integer",
  "created_at": "datetime",
  "updated_at": "datetime | null"
}
```

#### `DeviceUpdate`
```json
{
  "is_active": "boolean"
}
```

#### `NotificationSendRequest`
```json
{
  "visitor_id": "integer | null",
  "artist_id": "integer | null",
  "device_token": "string | null",
  "title": "string",
  "body": "string",
  "data": "object | null",
  "badge": "integer | null",
  "use_sandbox": "boolean (default: true)"
}
```

#### `ExhibitionSummary`
```json
{
  "id": "integer",
  "title": "string",
  "venue_name": "string",
  "start_date": "date",
  "end_date": "date",
  "cover_image_url": "string | null"
}
```

#### `ReactionSummary`
```json
{
  "id": "integer",
  "artwork_id": "integer",
  "artwork_title": "string",
  "comment": "string | null",
  "created_at": "datetime"
}
```

#### `VisitHistorySummary`
```json
{
  "id": "integer",
  "exhibition_id": "integer",
  "exhibition_title": "string",
  "visited_at": "datetime"
}
```

#### `VisitHistoryDetail`
```json
{
  "id": "integer",
  "visitor_id": "integer",
  "visitor_name": "string | null",
  "exhibition_id": "integer",
  "exhibition": "ExhibitionSummary",
  "visited_at": "datetime",
  "reactions": ["ReactionSummary"]
}
```

#### `TagCategoryBase`
```json
{
  "id": "integer",
  "name": "string",
  "color_hex": "string | null"
}
```

### 변경된 Schema ⚠️

#### `TagResponse`
```json
// Before
{
  "id": "integer",
  "name": "string",
  "category_id": "integer",  // ❌
  "color_hex": "string | null"
}

// After
{
  "id": "integer",
  "name": "string",
  "category": {  // ✅ 객체로 변경
    "id": "integer",
    "name": "string",
    "color_hex": "string | null"
  },
  "color_hex": "string | null"
}
```

#### `TagDetail`
```json
// Before
{
  "id": "integer",
  "name": "string",
  "category_id": "integer",  // ❌
  "color_hex": "string | null",
  "category": "TagCategoryResponse"
}

// After
{
  "id": "integer",
  "name": "string",
  "category": {  // ✅ 객체만 유지
    "id": "integer",
    "name": "string",
    "color_hex": "string | null"
  },
  "color_hex": "string | null"
}
```

#### `ReactionDetail`
```json
// Before
{
  "id": "integer",
  "artwork": "ArtworkResponse",
  "visitor": "VisitorResponse",
  "comment": "string | null",
  "image_url": "string | null",
  "tags": ["TagResponse"]
}

// After
{
  "id": "integer",
  "artwork": "ArtworkResponse",
  "visitor": "VisitorResponse",
  "visit": "VisitHistorySummary | null",  // ✨ NEW
  "comment": "string | null",
  "image_url": "string | null",
  "tags": ["TagResponse"],
  "artist_emojis": ["ArtistReactionEmojiInReaction"],  // ✨ NEW
  "artist_messages": ["ArtistReactionMessageInReaction"]  // ✨ NEW
}
```

#### `ReactionResponse`
```json
// Before
{
  "id": "integer",
  "artwork_id": "integer",
  "visitor_id": "integer",
  "visit_id": "integer | null",
  "comment": "string | null",
  "image_url": "string | null"
}

// After
{
  "id": "integer",
  "artwork_id": "integer",
  "artwork_title": "string",  // ✨ NEW
  "visitor_id": "integer",
  "visitor_name": "string | null",  // ✨ NEW
  "visit_id": "integer | null",
  "comment": "string | null",
  "image_url": "string | null",
  "tags": ["TagResponse"]  // ✨ NEW
}
```

---

## 🔐 인증 헤더

### Artist API 인증

작가 관련 API는 `X-Artist-UUID` 헤더를 사용합니다.

```http
X-Artist-UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**적용 대상:**
- `POST /api/v1/reactions/{id}/artist-emoji`
- `DELETE /api/v1/reactions/{id}/artist-emoji`
- `POST /api/v1/reactions/{id}/artist-messages`

### Admin API 인증

관리자 API는 기존과 동일하게 `X-API-Key` 헤더를 사용합니다.

```http
X-API-Key: your-admin-key
```

---

## 📱 iOS 연동 가이드

### 1. 작가 로그인 플로우

```swift
// 1. 로그인
let request = ArtistLoginRequest(loginCode: "aB3!x9")
let response = try await artistLogin(request)

// 2. UUID 저장 (Keychain 권장)
KeychainWrapper.standard.set(response.uuid, forKey: "artist_uuid")

// 3. 이후 API 호출 시 헤더 추가
var request = URLRequest(url: url)
request.addValue(artistUUID, forHTTPHeaderField: "X-Artist-UUID")
```

### 2. 작가 조회 모델 수정

```swift
// Before
struct Artist: Codable {
    let id: Int
    let uuid: String  // ❌
    let name: String
}

// After
// 공개 API용
struct ArtistPublic: Codable {
    let id: Int
    // uuid 제거
    let name: String
    let bio: String?
    let email: String?
}

// 로그인 응답용
struct ArtistLogin: Codable {
    let id: Int
    let uuid: String  // ✅ 로그인 시에만
    let name: String
    let bio: String?
    let email: String?
}
```

### 3. 태그 모델 수정

```swift
// Before
struct Tag: Codable {
    let id: Int
    let name: String
    let categoryId: Int  // ❌
    let colorHex: String?
}

// After
struct Tag: Codable {
    let id: Int
    let name: String
    let category: TagCategory  // ✅ 객체로 변경
    let colorHex: String?
}

struct TagCategory: Codable {
    let id: Int
    let name: String
    let colorHex: String?
}
```

### 4. 반응 상세 모델 수정

```swift
// Before
struct ReactionDetail: Codable {
    let id: Int
    let artwork: Artwork
    let visitor: Visitor
    let comment: String?
    let tags: [Tag]
}

// After
struct ReactionDetail: Codable {
    let id: Int
    let artwork: Artwork
    let visitor: Visitor
    let visit: VisitHistorySummary?  // ✨ NEW
    let comment: String?
    let imageUrl: String?
    let tags: [Tag]
    let artistEmojis: [ArtistEmoji]  // ✨ NEW
    let artistMessages: [ArtistMessage]  // ✨ NEW
}

struct ArtistEmoji: Codable {
    let id: Int
    let artistId: Int
    let artistName: String
    let emojiType: String
    let createdAt: Date
}

struct ArtistMessage: Codable {
    let id: Int
    let artistId: Int
    let artistName: String
    let message: String
    let createdAt: Date
}
```

---

## ⚠️ 주의사항

### 1. UUID 보안

- ✅ UUID는 **로그인 응답에서만** 제공
- ✅ 공개 API에서는 UUID 노출 안 됨
- ✅ Keychain에 안전하게 저장 권장

### 2. 이모지 제약

- 반응당 작가는 **1개의 이모지만** 남길 수 있음
- 중복 시도 시 `409 Conflict` 에러
- 삭제 후 재등록 가능

### 3. 메시지 제약

- 메시지 길이: **10자 이내**
- 공백만으로 구성 불가
- **수정/삭제 불가** (히스토리 유지)
- 여러 번 보낼 수 있음

### 4. Tag Schema 변경 (Breaking!)

- `category_id` → `category` 객체로 변경
- 기존 코드에서 `tag.categoryId` → `tag.category.id` 수정 필요

### 5. 추가된 필드들

다음 필드들이 기존 Response에 추가되었습니다:
- `ArtworkResponse`: `artist_name`, `reaction_count`
- `ExhibitionResponse`: `venue_name`, `artists`
- `ReactionResponse`: `artwork_title`, `visitor_name`, `tags`
- `ReactionDetail`: `visit`, `artist_emojis`, `artist_messages`
- `VisitHistoryResponse`: `visitor_name`, `exhibition_title`, `reaction_count`

---

## 📞 문의

문제가 발생하면 GitHub Issues 또는 팀 Slack으로 연락주세요!

---

**끝! 🎉**