<html><head></head><body><h1>LastDance API 변경사항 (Test 서버)</h1>
<h2>📋 개요</h2>
<p><strong>배포 일자</strong>: 2025년 11월 11일<br>
<strong>서버</strong>: Test 서버
<strong>주요 변경</strong>:</p>
<ul>
<li>이미지 매칭 기능 추가 및 성능 최적화</li>
<li>이미지 업로드 방식 변경 (Reaction, Artwork, Exhibition)</li>
<li>S3 이미지 자동 관리</li>
<li>Artwork 임베딩 자동 생성</li>
</ul>
<hr>
<h2>🆕 추가된 API</h2>
<h3>POST <code>/api/v1/artworks/match</code> - 작품 이미지 매칭</h3>
<p>업로드된 이미지와 유사한 작품을 데이터베이스에서 찾습니다.</p>
<h4>⚡ 특징</h4>
<ul>
<li><strong>AI 기반 이미지 매칭</strong>: DINOv2 모델 사용</li>
<li><strong>빠른 응답 속도</strong>: 평균 1.7초 (기존 24초 → 93% 개선)</li>
<li><strong>높은 인식률</strong>: 테스트 결과 100% (12/12)</li>
<li><strong>실시간 검색</strong>: pgvector 기반 벡터 유사도 검색</li>
</ul>
<hr>
<h4>📥 Request</h4>
<p><strong>Endpoint</strong>: <code>POST /api/v1/artworks/match</code></p>
<p><strong>Headers</strong>:</p>
<pre><code>Content-Type: application/json
</code></pre>
<p><strong>Body</strong>:</p>
<pre><code class="language-json">{
  "image_base64": "iVBORw0KGgoAAAANSUhEUgAA...",  // Required
  "threshold": 0.5                                // Optional (기본값: 0.7)
}
</code></pre>
<p><strong>Parameters</strong>:</p>
<ul>
<li><code>image_base64</code> (string, required): Base64로 인코딩된 작품 이미지</li>
<li><code>threshold</code> (number, optional): 유사도 임계값 (0.0 ~ 1.0)
<ul>
<li>기본값: <code>0.7</code></li>
<li><strong>권장값: <code>0.5</code></strong> (테스트 결과 기반)</li>
</ul>
</li>
</ul>
<hr>
<h4>📤 Response (200 OK)</h4>
<pre><code class="language-json">{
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
    }
  ]
}
</code></pre>
<hr>
<h2>🔥 Breaking Changes (매우 중요!)</h2>
<h3>1. Reaction API - 이미지 업로드 방식 변경</h3>
<p><strong>영향받는 API</strong>:</p>
<ul>
<li><code>POST /api/v1/reactions</code> (반응 생성)</li>
<li><code>PUT /api/v1/reactions/{id}</code> (반응 수정)</li>
<li><code>DELETE /api/v1/reactions/{id}</code> (반응 삭제)</li>
</ul>
<h4>POST <code>/api/v1/reactions</code> - 반응 생성</h4>
<p><strong>Before (Prod)</strong>:</p>
<pre><code class="language-json">POST /api/v1/reactions
Content-Type: application/json

{
  "artwork_id": 1,
  "visitor_id": 1,
  "visit_id": 1,
  "comment": "너무 아름다워요",
  "image_url": "https://s3.amazonaws.com/...",  // URL 문자열
  "tag_ids": [1, 2, 3]                          // JSON 문자열
}
</code></pre>
<p><strong>After (Test)</strong>:</p>
<pre><code>POST /api/v1/reactions
Content-Type: multipart/form-data

visitor_id: 1
artwork_id: 1
visit_id: 1
comment: 너무 아름다워요
image: (binary file)                             // ✅ 파일 직접 업로드
tag_ids: "[1,2,3]"                              // ✅ JSON 문자열
</code></pre>
<p><strong>주요 변경</strong>:</p>
<ul>
<li><code>Content-Type: application/json</code> → <code>multipart/form-data</code></li>
<li><code>image_url</code> (String) → <code>image</code> (File binary)</li>
<li><code>tag_ids</code> (Integer[]) → <code>tag_ids</code> (JSON String, 예: "[1,2,3]")</li>
<li><code>image</code> 필드가 <strong>필수</strong></li>
</ul>
<p><strong>추가 기능</strong>:</p>
<ul>
<li>✅ S3 경로 구조화: <code>reactions/{env}/exhibition_{id}/visitor_{id}_{uuid}.jpg</code></li>
<li>✅ 수정 시 기존 이미지 자동 삭제 + 새 이미지 업로드</li>
<li>✅ 삭제 시 S3 이미지 자동 삭제</li>
</ul>
<p><strong>변경 이유</strong>:</p>
<ul>
<li>클라이언트에서 S3 직접 업로드 불필요</li>
<li>서버에서 이미지 관리 일원화</li>
<li>S3 스토리지 용량 관리 효율화</li>
<li>이미지 매칭은 base64, 저장은 파일로 분리</li>
</ul>
<hr>
<h3>2. Artwork API - 이미지 업로드 방식 변경 (현재까지는 관리자 전용)</h3>
<p><strong>영향받는 API</strong>:</p>
<ul>
<li><code>POST /api/v1/artworks</code> (작품 생성)</li>
<li><code>PUT /api/v1/artworks/{id}</code> (작품 수정)</li>
<li><code>DELETE /api/v1/artworks/{id}</code> (작품 삭제)</li>
</ul>
<h4>POST <code>/api/v1/artworks</code> - 작품 생성</h4>
<p><strong>Before (Prod)</strong>:</p>
<pre><code class="language-json">POST /api/v1/artworks
Content-Type: application/json
X-API-Key: your-api-key

{
  "title": "Water Lilies",
  "artist_id": 1,
  "description": "작품 설명",
  "year": 1906,
  "thumbnail_url": "https://s3.amazonaws.com/..."  // URL 문자열
}
</code></pre>
<p><strong>After (Test)</strong>:</p>
<pre><code>POST /api/v1/artworks
Content-Type: multipart/form-data
X-API-Key: your-api-key

title: Water Lilies
artist_id: 1
description: 작품 설명
year: 1906
thumbnail: (binary file)                           // ✅ 파일 직접 업로드
</code></pre>
<p><strong>주요 변경</strong>:</p>
<ul>
<li><code>Content-Type: application/json</code> → <code>multipart/form-data</code></li>
<li><code>thumbnail_url</code> (String) → <code>thumbnail</code> (File binary)</li>
<li><code>thumbnail</code> 필드가 <strong>필수</strong></li>
</ul>
<p><strong>추가 기능</strong>:</p>
<ul>
<li>✅ S3 경로: <code>artworks/{uuid}.jpg</code></li>
<li>✅ <strong>생성 시 DINOv2 임베딩 자동 생성</strong> (약 3초 소요, 백그라운드 처리)</li>
<li>✅ <strong>수정 시 임베딩 자동 재생성</strong></li>
<li>✅ 수정 시 기존 이미지 삭제 + 새 이미지 업로드</li>
<li>✅ 삭제 시 S3 이미지 자동 삭제</li>
</ul>
<hr>
<h3>3. Exhibition API - 이미지 업로드 방식 변경 (관리자 전용)</h3>
<p><strong>영향받는 API</strong>:</p>
<ul>
<li><code>POST /api/v1/exhibitions</code> (전시 생성)</li>
<li><code>PUT /api/v1/exhibitions/{id}</code> (전시 수정)</li>
<li><code>DELETE /api/v1/exhibitions/{id}</code> (전시 삭제)</li>
</ul>
<h4>POST <code>/api/v1/exhibitions</code> - 전시 생성</h4>
<p><strong>Before (Prod)</strong>:</p>
<pre><code class="language-json">POST /api/v1/exhibitions
Content-Type: application/json
X-API-Key: your-api-key

{
  "title": "인상주의의 거장들",
  "description_text": "전시 설명",
  "start_date": "2025-01-01",
  "end_date": "2025-12-31",
  "venue_id": 1,
  "cover_image_url": "https://s3.amazonaws.com/...",  // URL 문자열
  "artwork_ids": [1, 2, 3]                             // Integer 배열
}
</code></pre>
<p><strong>After (Test)</strong>:</p>
<pre><code>POST /api/v1/exhibitions
Content-Type: multipart/form-data
X-API-Key: your-api-key

title: 인상주의의 거장들
description_text: 전시 설명
start_date: 2025-01-01
end_date: 2025-12-31
venue_id: 1
cover_image: (binary file)                             // ✅ 파일 직접 업로드 (선택)
artwork_ids: "[1,2,3]"                                // ✅ JSON 문자열 (선택)
</code></pre>
<p><strong>주요 변경</strong>:</p>
<ul>
<li><code>Content-Type: application/json</code> → <code>multipart/form-data</code></li>
<li><code>cover_image_url</code> (String) → <code>cover_image</code> (File binary, <strong>Optional</strong>)</li>
<li><code>artwork_ids</code> (Integer[]) → <code>artwork_ids</code> (JSON String, Optional)</li>
</ul>
<p><strong>추가 기능</strong>:</p>
<ul>
<li>✅ S3 경로: <code>exhibitions/{uuid}.jpg</code></li>
<li>✅ 수정 시 기존 커버 이미지 삭제 + 새 이미지 업로드</li>
<li>✅ 삭제 시 S3 커버 이미지 자동 삭제</li>
</ul>
<hr>
<h3>4. TagResponse - category 필드 변경</h3>
<p><strong>영향받는 API</strong>:</p>
<ul>
<li><code>GET /api/v1/tags</code> (태그 목록 조회)</li>
<li><code>GET /api/v1/tags/{tag_id}</code> (태그 상세 조회)</li>
<li><code>GET /api/v1/reactions</code> (반응 목록 - tags 필드 포함)</li>
<li><code>GET /api/v1/reactions/{reaction_id}</code> (반응 상세 - tags 필드 포함)</li>
</ul>
<p><strong>Before (Prod)</strong>:</p>
<pre><code class="language-json">{
  "id": 1,
  "name": "감동적이에요",
  "category_id": 1,  // ❌ Integer ID만 제공
  "color_hex": "#FF0000"
}
</code></pre>
<p><strong>After (Test)</strong>:</p>
<pre><code class="language-json">{
  "id": 1,
  "name": "감동적이에요",
  "category": {      // ✅ 객체로 변경
    "id": 1,
    "name": "감정",
    "color_hex": "#FF6B6B"
  },
  "color_hex": "#FF0000"
}
</code></pre>
<p><strong>영향</strong>:</p>
<ul>
<li>⚠️ <code>category_id</code> 직접 참조하는 코드 수정 필요</li>
<li>✅ <code>category.id</code>로 변경</li>
</ul>
<hr>
<h2>🔄 호환되는 변경사항 (Breaking 아님)</h2>
<h3>1. API 문서 한글화</h3>
<p>모든 엔드포인트의 Summary가 한글로 변경되었습니다.</p>
<p><strong>변경 전</strong> → <strong>변경 후</strong>:</p>
<ul>
<li><code>Get Artists</code> → <code>작가 목록 조회</code></li>
<li><code>Create Artist</code> → <code>작가 생성</code></li>
<li><code>Get Artworks</code> → <code>작품 목록 조회</code></li>
<li>등등...</li>
</ul>
<p><strong>영향</strong>:</p>
<ul>
<li>✅ API 기능 변경 없음</li>
<li>✅ 문서 가독성 개선</li>
</ul>
<hr>
<h3>2. Response Body 편의 필드 추가</h3>
<p>기존 API의 Response에 <strong>편의 필드</strong>가 추가되었습니다.</p>
<h4>ArtworkResponse (작품 목록/상세)</h4>
<p><strong>추가된 필드</strong>:</p>
<pre><code class="language-json">{
  "artist_name": "Claude Monet",  // ✨ 새로 추가
  "reaction_count": 5              // ✨ 새로 추가
}
</code></pre>
<p><strong>장점</strong>:</p>
<ul>
<li>작가 이름을 바로 표시 가능</li>
<li>작품별 인기도 표시 가능</li>
</ul>
<hr>
<h4>ExhibitionResponse (전시 목록/상세)</h4>
<p><strong>추가된 필드</strong>:</p>
<pre><code class="language-json">{
  "venue_name": "국립현대미술관",  // ✨ 새로 추가
  "artists": [                      // ✨ 새로 추가
    {
      "id": 1,
      "name": "Claude Monet"
    }
  ]
}
</code></pre>
<p><strong>장점</strong>:</p>
<ul>
<li>전시 장소를 바로 표시 가능</li>
<li>참여 작가 목록 즉시 확인</li>
</ul>
<hr>
<h4>ReactionResponse (반응 목록/상세)</h4>
<p><strong>추가된 필드</strong>:</p>
<pre><code class="language-json">{
  "visitor_name": "홍길동",         // ✨ 새로 추가
  "artwork_title": "Water Lilies",  // ✨ 새로 추가
  "tags": [                          // ✨ 새로 추가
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
</code></pre>
<hr>
<h4>VisitHistoryResponse (방문 기록 목록)</h4>
<p><strong>추가된 필드</strong>:</p>
<pre><code class="language-json">{
  "visitor_name": "홍길동",          // ✨ 새로 추가
  "exhibition_title": "인상주의 전시", // ✨ 새로 추가
  "reaction_count": 3                 // ✨ 새로 추가
}
</code></pre>
<hr>
