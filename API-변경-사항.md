# LastDance API 변경사항 (Test 서버)

## 📋 개요

**배포 일자**: 2025년 11월 11일  
**서버**: Test 서버 (http://3.35.190.213:8000)  
**주요 변경**: 이미지 매칭 기능 추가 및 성능 최적화

---

## 🆕 추가된 API

### POST `/api/v1/artworks/match` - 작품 이미지 매칭

업로드된 이미지와 유사한 작품을 데이터베이스에서 찾습니다.

#### ⚡ 특징
- **AI 기반 이미지 매칭**: DINOv2 모델 사용
- **빠른 응답 속도**: 평균 1.7초 (기존 24초 → 93% 개선)
- **높은 인식률**: 테스트 결과 100% (12/12)
- **실시간 검색**: pgvector 기반 벡터 유사도 검색

---

#### 📥 Request

**Endpoint**: `POST /api/v1/artworks/match`

**Headers**:
```
Content-Type: application/json
```

**Body**:
```json
{
  "image_base64": "iVBORw0KGgoAAAANSUhEUgAA...",  // Required
  "threshold": 0.5                                // Optional (기본값: 0.7)
}
```

**Parameters**:
- `image_base64` (string, required): Base64로 인코딩된 작품 이미지
- `threshold` (number, optional): 유사도 임계값 (0.0 ~ 1.0)
  - 기본값: `0.7`
  - **권장값: `0.5`** (테스트 결과 기반)
  - 낮을수록 더 많은 작품 매칭 (관대)
  - 높을수록 정확한 작품만 매칭 (엄격)

---

#### 📤 Response (200 OK)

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
      "thumbnail_url": "https://s3.amazonaws.com/...",
      "similarity": 0.9773,
      "exhibitions": [
        {
          "id": 1,
          "title": "인상주의의 거장들",
          "venue_name": "국립현대미술관"
        }
      ]
    },
    {
      "artwork_id": 5,
      "title": "Impression Sunrise",
      "artist_id": 1,
      "artist_name": "Claude Monet",
      "thumbnail_url": "https://s3.amazonaws.com/...",
      "similarity": 0.7245,
      "exhibitions": [
        {
          "id": 1,
          "title": "인상주의의 거장들",
          "venue_name": "국립현대미술관"
        }
      ]
    }
  ]
}
```

**Response Fields**:
- `matched` (boolean): 매칭 성공 여부 (threshold 이상인 작품이 있는지)
- `total_matches` (integer): 매칭된 작품 총 개수
- `threshold` (number): 사용된 임계값
- `results` (array): 매칭 결과 목록 (유사도 높은 순으로 정렬)
  - `artwork_id`: 작품 ID
  - `title`: 작품 제목
  - `artist_id`: 작가 ID
  - `artist_name`: 작가 이름
  - `thumbnail_url`: 썸네일 URL
  - `similarity`: 유사도 점수 (0.0 ~ 1.0, 1.0이 완벽히 일치)
  - `exhibitions`: 해당 작품이 전시된 전시 목록

---

#### 🚨 Error Responses

**400 Bad Request** - 잘못된 요청
```json
{
  "detail": "이미지 데이터가 유효하지 않습니다"
}
```

**422 Validation Error** - 유효성 검증 실패
```json
{
  "detail": [
    {
      "loc": ["body", "threshold"],
      "msg": "ensure this value is less than or equal to 1.0",
      "type": "value_error.number.not_le"
    }
  ]
}
```

**500 Internal Server Error** - 서버 오류
```json
{
  "detail": "이미지 매칭 중 오류가 발생했습니다"
}
```

---

## 📱 iOS 연동 예시

### Swift 코드 예시

```swift
struct ArtworkMatchRequest: Encodable {
    let imageBase64: String
    let threshold: Double?
    
    enum CodingKeys: String, CodingKey {
        case imageBase64 = "image_base64"
        case threshold
    }
}

struct ArtworkMatchResponse: Decodable {
    let matched: Bool
    let totalMatches: Int
    let threshold: Double
    let results: [ArtworkMatchResult]
    
    enum CodingKeys: String, CodingKey {
        case matched
        case totalMatches = "total_matches"
        case threshold
        case results
    }
}

struct ArtworkMatchResult: Decodable {
    let artworkId: Int
    let title: String
    let artistId: Int
    let artistName: String
    let thumbnailUrl: String?
    let similarity: Double
    let exhibitions: [ExhibitionSummary]
    
    enum CodingKeys: String, CodingKey {
        case artworkId = "artwork_id"
        case title
        case artistId = "artist_id"
        case artistName = "artist_name"
        case thumbnailUrl = "thumbnail_url"
        case similarity
        case exhibitions
    }
}

// 사용 예시
func matchArtwork(image: UIImage) async throws -> ArtworkMatchResponse {
    guard let imageData = image.jpegData(compressionQuality: 0.8) else {
        throw NetworkError.invalidImage
    }
    
    let base64String = imageData.base64EncodedString()
    let request = ArtworkMatchRequest(
        imageBase64: base64String,
        threshold: 0.5  // 권장값
    )
    
    let url = URL(string: "http://3.35.190.213:8000/api/v1/artworks/match")!
    var urlRequest = URLRequest(url: url)
    urlRequest.httpMethod = "POST"
    urlRequest.setValue("application/json", forHTTPHeaderField: "Content-Type")
    urlRequest.httpBody = try JSONEncoder().encode(request)
    
    let (data, response) = try await URLSession.shared.data(for: urlRequest)
    
    guard let httpResponse = response as? HTTPURLResponse,
          httpResponse.statusCode == 200 else {
        throw NetworkError.serverError
    }
    
    return try JSONDecoder().decode(ArtworkMatchResponse.self, from: data)
}
```

---

## 🔄 변경된 API

### 1. API 문서 한글화

모든 엔드포인트의 Summary가 한글로 변경되었습니다.

**변경 전** → **변경 후**:
- `Get Artists` → `작가 목록 조회`
- `Create Artist` → `작가 생성`
- `Get Artworks` → `작품 목록 조회`
- `Create Artwork` → `작품 생성`
- `Get Exhibitions` → `전시 목록 조회`
- 등등...

**영향**: 
- ✅ API 기능 변경 없음
- ✅ 문서 가독성 개선

---

### 2. Response Body 개선

기존 API의 Response에 **편의 필드**가 추가되었습니다.

#### 📦 ArtworkResponse (작품 목록/상세)

**추가된 필드**:
```json
{
  "artist_name": "Claude Monet",  // ✨ 새로 추가 (기존: artist 객체에서만 조회 가능)
  "reaction_count": 5              // ✨ 새로 추가 (해당 작품의 반응 개수)
}
```

**장점**:
- 작가 이름을 바로 표시 가능 (중첩 객체 접근 불필요)
- 작품별 인기도 표시 가능

---

#### 📦 ExhibitionResponse (전시 목록/상세)

**추가된 필드**:
```json
{
  "venue_name": "국립현대미술관",  // ✨ 새로 추가 (기존: venue 객체에서만 조회 가능)
  "artists": [                      // ✨ 새로 추가 (참여 작가 목록)
    {
      "id": 1,
      "name": "Claude Monet",
      "profile_image_url": "https://..."
    }
  ]
}
```

**장점**:
- 전시 장소를 바로 표시 가능
- 참여 작가 목록 즉시 확인

---

#### 📦 ReactionResponse (반응 목록/상세)

**추가된 필드**:
```json
{
  "visitor_name": "홍길동",         // ✨ 새로 추가
  "artwork_title": "Water Lilies",  // ✨ 새로 추가
  "tags": [                          // ✨ 새로 추가 (태그 상세 정보)
    {
      "id": 1,
      "name": "감동적이에요",
      "category": {
        "id": 1,
        "name": "감정"
      }
    }
  ]
}
```

**장점**:
- 관람객 이름 바로 표시
- 작품 제목 바로 표시
- 태그 상세 정보 즉시 확인

---

#### 📦 TagResponse (태그 목록/상세)

**변경된 필드**:
```json
{
  // ❌ 제거: "category_id": 1
  
  // ✅ 추가: category 객체
  "category": {
    "id": 1,
    "name": "감정",
    "color_hex": "#FF6B6B"
  }
}
```

**장점**:
- 카테고리 정보를 바로 사용 가능
- ID만 있어서 추가 조회 필요 없음

---

#### 📦 VisitHistoryResponse (방문 기록 목록)

**추가된 필드**:
```json
{
  "visitor_name": "홍길동",          // ✨ 새로 추가
  "exhibition_title": "인상주의 전시", // ✨ 새로 추가
  "reaction_count": 3                 // ✨ 새로 추가 (해당 방문의 반응 개수)
}
```

**장점**:
- 관람객 이름, 전시 제목 바로 표시
- 방문별 활동도 파악 가능

---

### ⚠️ Breaking Changes

#### 1. Reaction 생성 API - Request 형식 변경

**POST `/api/v1/reactions`** - Content-Type 변경

**Before (Prod)**:
```json
POST /api/v1/reactions
Content-Type: application/json

{
  "artwork_id": 1,
  "visitor_id": 1,
  "visit_id": 1,
  "comment": "너무 아름다워요",
  "image_url": "https://s3.amazonaws.com/...",  // URL 문자열
  "tag_ids": [1, 2, 3]                          // Integer 배열
}
```

**After (Test)**:
```
POST /api/v1/reactions
Content-Type: multipart/form-data

artwork_id: 1
visitor_id: 1
visit_id: 1
comment: 너무 아름다워요
image: (binary file)                             // 파일 직접 업로드
tag_ids: "1,2,3"                                 // 쉼표 구분 문자열
```

**주요 변경**:
- `Content-Type: application/json` → `multipart/form-data`
- `image_url` (String) → `image` (File binary)
- `tag_ids` (Integer[]) → `tag_ids` (String, 쉼표 구분)
- `image` 필드가 **필수**로 변경

**Swift 코드 수정 예시**:
```swift
// Before
struct ReactionCreate: Encodable {
    let artworkId: Int
    let visitorId: Int
    let visitId: Int?
    let comment: String?
    let imageUrl: String?      // ← URL 문자열
    let tagIds: [Int]?         // ← Integer 배열
}

// JSON으로 전송
let data = try JSONEncoder().encode(request)


// After
func createReaction(
    artworkId: Int,
    visitorId: Int,
    visitId: Int?,
    comment: String?,
    image: UIImage,          // ← 이미지 직접
    tagIds: [Int]?
) async throws {
    var formData = MultipartFormData()
    
    // 필수 필드
    formData.append("\(artworkId)".data(using: .utf8)!, withName: "artwork_id")
    formData.append("\(visitorId)".data(using: .utf8)!, withName: "visitor_id")
    
    // 선택 필드
    if let visitId = visitId {
        formData.append("\(visitId)".data(using: .utf8)!, withName: "visit_id")
    }
    if let comment = comment {
        formData.append(comment.data(using: .utf8)!, withName: "comment")
    }
    
    // 이미지 (필수!)
    let imageData = image.jpegData(compressionQuality: 0.8)!
    formData.append(imageData, withName: "image", fileName: "photo.jpg", mimeType: "image/jpeg")
    
    // 태그 (쉼표 구분 문자열)
    if let tagIds = tagIds, !tagIds.isEmpty {
        let tagIdsString = tagIds.map { "\($0)" }.joined(separator: ",")
        formData.append(tagIdsString.data(using: .utf8)!, withName: "tag_ids")
    }
    
    // multipart/form-data로 전송
    // ...
}
```

**장점**:
- 이미지를 S3에 먼저 업로드할 필요 없음
- 한 번의 요청으로 반응 생성 + 이미지 업로드
- 클라이언트 코드 간소화

**단점**:
- 기존 코드 수정 필요
- multipart/form-data 구현 필요

---

#### 2. TagResponse의 category_id 제거

**Before (Prod)**:
```json
{
  "id": 1,
  "name": "감동적이에요",
  "category_id": 1,  // ← Integer ID만 제공
  "color_hex": "#FF0000"
}
```

**After (Test)**:
```json
{
  "id": 1,
  "name": "감동적이에요",
  "category": {      // ← 객체로 변경
    "id": 1,
    "name": "감정",
    "color_hex": "#FF6B6B"
  },
  "color_hex": "#FF0000"
}
```

**영향**:
- ⚠️ `category_id` 직접 참조하는 코드 수정 필요
- ✅ `category.id`로 변경

**Swift 코드 수정 예시**:
```swift
// Before
let categoryId = tag.categoryId

// After  
let categoryId = tag.category.id
let categoryName = tag.category.name  // 추가 정보 사용 가능!
```

---

### 호환성 정리

| 변경 유형 | API | 영향 | 대응 필요 |
|----------|-----|------|----------|
| 필드 추가 | Artwork, Exhibition, Reaction, VisitHistory | ✅ 호환 | ❌ 불필요 |
| 필드 변경 | Tag (category_id → category) | ⚠️ Breaking | ✅ **필수** |
| 기타 | 나머지 전체 | ✅ 호환 | ❌ 불필요 |

---

## 🎯 호환성

### ⚠️ Breaking Changes (2개)

**1. Reaction 생성 API**

**영향받는 API**:
- `POST /api/v1/reactions` (반응 생성)

**필수 수정**:
- Content-Type: `application/json` → `multipart/form-data`
- image_url (String) → image (File)
- tag_ids (Integer[]) → tag_ids (String)

**수정 이유**
- 모든 사진들이 전부 서버에 올라가니까 S3 스토리지 용량이 점점 커지고 관리하기도 어려워서 이미지 매칭 자체는 base64 형태로 진행하고 반응을 저장할 때 파일 자체를 전송받아 S3 스토리지에 저장하는 것으로 진행

---

**2. TagResponse**

**영향받는 API**:
- `GET /api/v1/tags` (태그 목록 조회)
- `GET /api/v1/tags/{tag_id}` (태그 상세 조회)
- `GET /api/v1/reactions` (반응 목록 - tags 필드 포함)
- `GET /api/v1/reactions/{reaction_id}` (반응 상세 - tags 필드 포함)

---

### ✅ 호환되는 변경사항

**추가된 필드** (기존 코드 영향 없음):
- ArtworkResponse: `artist_name`, `reaction_count`
- ExhibitionResponse: `venue_name`, `artists`
- ReactionResponse: `visitor_name`, `artwork_title`, `tags`
- VisitHistoryResponse: `visitor_name`, `exhibition_title`, `reaction_count`

**영향**: 
- ✅ 기존 코드 동작 정상
- ✅ 신규 필드는 선택적 사용
- ✅ 다른 Request 스키마 변경 없음

---

## 📊 성능 개선

### 이미지 매칭 성능

| 항목 | 기존 (Prod) | 개선 (Test) | 향상 |
|------|-------------|-------------|------|
| **평균 응답 시간** | 24.53초 | 1.71초 | **93% 단축** |
| **인식률** | 91.7% | 100% | **+8.3%p** |
| **최소 응답 시간** | 21.09초 | 0.30초 | **98% 단축** |
| **최대 응답 시간** | 36.39초 | 4.01초 | **89% 단축** |

### 테스트 결과

**12개 테스트 케이스 (3개 작품 × 4가지 변형)**:
- 원본 이미지: 100% 인식 (유사도 0.99~1.0)
- 촬영 이미지: 100% 인식 (유사도 0.79~0.98)
- 크롭 이미지: 100% 인식 (유사도 0.55~0.91)
- 조명 변형: 100% 인식 (유사도 0.69~0.84)

**최소 유사도**: 0.5464 (Impression Sunrise 크롭)  
**권장 threshold**: 0.5

---

## 🧪 테스트 방법

### 1. Swagger UI 테스트

```
http://3.35.190.213:8000/docs
→ POST /api/v1/artworks/match
→ Try it out
→ image_base64에 이미지 base64 입력
→ Execute
```

### 2. 테스트 이미지 준비

```swift
// UIImage를 Base64로 변환
let image = UIImage(named: "test_artwork")!
let imageData = image.jpegData(compressionQuality: 0.8)!
let base64String = imageData.base64EncodedString()
```

### 3. 추천 테스트 시나리오

1. **정상 케이스**: 전시된 작품 촬영 → 매칭 성공
2. **일부 촬영**: 작품의 일부분만 촬영 → 매칭 성공
3. **조명 변화**: 다른 조명에서 촬영 → 매칭 성공
4. **다른 작품**: 전시되지 않은 작품 → 매칭 실패

---

## ⚙️ 권장 설정

### Threshold 설정 가이드

| threshold 값 | 설명 | 추천 상황 |
|-------------|------|----------|
| **0.5** | 관대한 매칭 | **일반 사용 (추천)** ⭐ |
| 0.6 | 균형잡힌 매칭 | 정확도 우선 |
| 0.7 | 엄격한 매칭 | 확실한 경우만 |

### 이미지 전처리 권장사항

```swift
// JPEG 압축 품질: 0.8
let imageData = image.jpegData(compressionQuality: 0.8)

// 이미지 크기: 800px 이하 권장
// (API에서 자동 리사이즈되지만, 전송 속도 개선)
```

---

## 🔗 관련 링크 (테스트 서버)

- **API 문서**: http://3.35.190.213:8000/docs
- **OpenAPI 스펙**: http://3.35.190.213:8000/openapi.json
- **Health Check**: http://3.35.190.213:8000/health

---

## 📅 배포 일정

- [x] Test 서버 배포: 2025-11-11
- [ ] iOS 팀 테스트: 2025-11-1X ~ 2025-11-1X
- [ ] Prod 서버 배포: 2025-11-1X (예정)

---

## ✅ 체크리스트

### iOS 팀 확인 사항

- [ ] Test 서버 접속 확인
- [ ] 이미지 매칭 API 테스트
- [ ] 다양한 조건에서 테스트 (조명, 각도, 거리)
- [ ] 응답 속도 확인
- [ ] 에러 처리 확인
- [ ] **⚠️ Reaction 생성 API 변경사항 반영 (multipart/form-data)**
- [ ] **⚠️ TagResponse 변경사항 반영 (category_id → category)**
- [ ] SwiftData 모델 호환성 확인
  - [ ] Reaction 생성 로직 수정 (multipart/form-data)
  - [ ] Tag 모델 수정
  - [ ] Reaction 모델 확인 (tags 필드)
- [ ] 추가된 필드 활용 (artist_name, reaction_count 등)

### 필요 시 추가 작업

- [ ] threshold 값 조정 요청
- [ ] Response 필드 추가 요청
- [ ] 성능 이슈 보고
- [ ] Breaking Changes 대응 완료 확인