# gw-admin

GEONWORKS 내부 관리 페이지 모음. 빌드 없는 정적 HTML이고, 데이터는 Supabase(`products` 등)에서 브라우저가 직접 읽는다.

## 파일
- `index.html` — 제품 검색 (검색·카테고리 필터·정렬·상세 모달)
- `inventory.html` — 재고 현황 (정렬 로직이 index와 별도 구현)
- `updates.html` — SKU 변경 내역 (`product_changelog`)
- `add-request.html` — 신규 추가 요청
- `compare.html` + `data.js` — 호환성 체크

## 로컬 전용 편집 도구 (저장소에 없음)
사용자가 PC에 따로 두고 쓰는 `gw-admin-local_YYMMDD.html` 파일이 있다. index.html과 같은 화면에 편집 모드(상품 추가/수정), 셀메이트 추출(23컬럼)이 더해진 버전이다.
- 사용자가 파일을 올려주면 그 파일을 수정해서 돌려준다. 키는 지워서(`SERVICE_KEY = 'secret'` 등) 올리므로 키를 채워 넣거나 다른 곳에 옮기지 않는다.
- index.html에 넣은 화면 변경은 보통 로컬 파일에도 똑같이 넣는다(반대도 마찬가지).

## Supabase 규칙
- 이미지: 스토리지 `product-image` 버킷의 `{SKU}.webp`. 상세 모달과 셀메이트 추출 모두 `image_url`이 비어 있으면 이 주소를 대신 쓴다.
- 스토리지에서 파일 이름만 바꾸면 `products.image_url`은 갱신되지 않는다(null로 남거나 예전 주소 유지).
- 상품 추가 시 SKU는 DB 트리거가 생성하고, 바코드를 비워 두면 그때의 SKU가 `barcode`에 복사된다. SKU를 DB에서 직접 바꾸면 `barcode`, `sku_companions`(`parent_sku_code`/`companion_sku_code`), `product_changelog`에 예전 SKU가 남을 수 있다.
- 셀메이트 재고 연동(int-shipping 저장소의 edge function)은 SKU→barcode로 매칭한다.
- 클라우드 세션 네트워크에서는 `*.supabase.co`가 막혀 있을 수 있다. 그때는 확인용 SQL을 사용자에게 건네서 Supabase SQL Editor에서 돌리게 한다.

## 정렬 동작 (index.html)
- 서버 기본 정렬: `sku_code` 오름차순.
- 헤더 클릭: 브라우저에서 문자열 비교(`localeCompare('ko')`). PRICE만 숫자 비교, 가격 없는 품목은 항상 맨 아래.
- "최신순" 토글: `created_at` 내림차순, 같으면 `id` 내림차순. 헤더 클릭 시 해제, 재검색 시 유지.

## 작업 방식
- 사용자와는 한국어로 대화한다.
- CI가 없다. 변경 후 헤드리스 브라우저(Playwright)에서 `/rest/v1/**` 응답을 가짜 데이터로 막고 동작을 확인한다. 화면을 클릭하려면 `#lock-screen`을 숨겨야 한다. `gis is not defined` 에러는 Google 로그인 스크립트가 차단돼서 나는 것이라 무시해도 된다.
- 브랜치에 커밋 → PR 생성 → 사용자가 원하면 merge commit 방식으로 머지.
