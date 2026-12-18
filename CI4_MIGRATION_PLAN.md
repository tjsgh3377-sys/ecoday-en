# 에코데이 홈페이지 CI4 전환 계획

작성일: 2026-12-17

## 목표와 범위

현재 GitHub Pages 정적 사이트 + Cloudflare Worker 구조를 "AI 웹사이트 제작 표준"(PHP 8.2 + CodeIgniter 4 + MySQL 5.6)으로 옮긴다. 방문자가 보는 화면과 주소는 그대로 두고, 데이터 저장·관리자·문의 처리만 서버(CI4 + DB)로 바꾸는 것이 핵심이다.

**그대로 유지**

- 공개 페이지 디자인과 주소: 영문 17개(`index.html`, `roadstud.html` 등) + 국문 17개(`/ko/…`), `css/style.css`
- 화면 구성 방식: 정적 HTML이 JS로 데이터를 불러와 그리는 구조 (가이드 1.1·9항과 맞음)
- 콘텐츠: 제품 168개 모델(45개 제품군), 설치사례 33건, 인증서 7건, 지식재산권 18건, 홈·회사 소개 문구

**바뀌는 것**

- 데이터 저장: 저장소 JSON 파일 → MySQL 테이블
- 관리자: `admin.html` 1개 파일 + Worker 비밀번호 → `/admin` CI4 백엔드(로그인·세션·`adminAuth` 필터)
- 문의 접수: 공개 저장소 `inquiries.json` → DB `inquiries` 테이블(비공개)
- 이미지 업로드: 저장소 커밋 → `public/uploads/`

**범위 밖**: 디자인 개편, 새 페이지 추가, 다국어 추가(국/영 외).

## 가이드 항목별 대응

가이드 10개 항목 모두 이 계획으로 충족된다. 현재 충족 중인 것은 8번(비밀값 분리)의 취지와 CSS·JS 파일 분리 정도다.

| # | 가이드 항목 | 현재 | 전환 후 |
| --- | --- | --- | --- |
| 1 | 디렉토리 구조 | 루트에 HTML, `assets/`에 이미지 | `app/`·`public/`·`writable/` 표준 구조. HTML은 `public/`, 이미지는 `public/images/` |
| 2 | 네이밍 | PHP 코드 없음 | 컨트롤러 `Product.php`, 모델 `ProductModel.php`, 뷰 `product_list.php`, 테이블 `products` |
| 3 | 보안 | 문의 공개 저장, 비밀번호 평문 비교 | Query Builder, `esc()`, `csrf_field()`, `password_hash()`, 업로드 화이트리스트, DB 세션 |
| 4 | 라우팅 | 없음 | `Routes.php`에 `/admin`·`/api` 그룹 |
| 5 | API 응답 형식 | `{ok}` / `{error}` | `{status, message, data}` |
| 6 | adminAuth 필터 | 없음 | `app/Filters/AdminAuth.php` + `Filters.php` 등록 |
| 7 | DB 마이그레이션 | 없음 | 테이블마다 마이그레이션 파일, `php spark migrate` |
| 8 | .env 분리 | Cloudflare 환경변수 | `.env`(업로드 금지) + `.env.example` |
| 9 | 프론트 fetch 규격 | JSON 파일 직접 fetch | `/api/…` 호출, `X-Requested-With` 헤더, `result.status` 판정 |
| 10 | 초기화 파일 | 없음 | `composer.json`·`spark`·`.env.example`·`public/index.php`·`Routes.php`·`Filters.php` |

남아 있는 인라인 CSS·JS(`admin.html`, `index.html`, `contact.html`, `location.html` 등)도 이번에 `public/css/`·`public/js/`로 옮긴다.

## 디렉토리·파일 구성

관리자 화면은 CI4 뷰로 새로 만들고, 공개 페이지는 지금 HTML을 `public/`으로 옮겨 `/api`에서 데이터를 받게 바꾼다.

```text
app/
├── Config/        Routes.php · Filters.php · Database.php · Session.php
├── Controllers/
│   ├── Admin/     Auth · Dashboard · Content · ProductPage · Product
│   │              Installation · Certificate · Inquiry · Setting
│   └── Api/       Content · Product · Installation · Certificate · Contact
├── Models/        AdminUserModel · SiteSettingModel · ContentItemModel
│                  ProductPageModel · ProductGroupModel · ProductModel
│                  ProductSpecModel · InstallationModel · CertificateModel
│                  IntellectualPropertyModel · InquiryModel
├── Views/admin/   layout.php · login.php · dashboard.php
│                  product_list.php · product_form.php · installation_list.php …
├── Filters/       AdminAuth.php
├── Commands/      ImportJson.php   ← 기존 JSON → DB 1회 이관
└── Database/Migrations/
public/
├── index.html · roadstud.html · … (영문 17개)
├── ko/            국문 17개
├── css/ · js/     style.css, admin.css / content.js, include.js, contact.js
├── images/        기존 assets/ 이미지 306개 (약 40MB)
├── uploads/       관리자 업로드 (775)
├── index.php      CI4 진입점
└── .htaccess      DirectoryIndex index.html index.php + 없는 경로는 index.php로
```

`public/index.html`과 `public/index.php`가 함께 있으므로 `.htaccess`에서 `/`는 `index.html`을 먼저 열고, `/admin`·`/api`처럼 실제 파일이 없는 경로만 `index.php`로 넘기도록 설정해야 한다.

## DB 설계

테이블은 13개다. 모든 테이블에 `id` INT UNSIGNED AUTO_INCREMENT, `created_at`, `updated_at`을 두고, 삭제 기능이 있는 테이블에는 `deleted_at`을 둔다. 국문·영문 값은 지금 데이터처럼 `_ko`/`_en` 컬럼으로 나눈다.

| 테이블 | 주요 컬럼 | 이관 원본 | 예상 행 수 | 소프트 딜리트 |
| --- | --- | --- | --- | --- |
| `admin_users` | username, password(hash), name, last_login_at | 신규 | 1~3 | 아니오 |
| `ci_sessions` | id, ip_address, timestamp, data | CI4 DB 세션 표준 | 가변 | 아니오 |
| `site_settings` | setting_key, value_ko, value_en | `content.json` site | 11 | 아니오 |
| `content_items` | section, sort_order, title_ko/en, desc_ko/en, image, link | `content.json` history·business·products·downloads | 20 | 예 |
| `product_pages` | slug, hero·lineup·install 문구 _ko/_en, tabs(TEXT) | `content.json` productPages | 7 | 아니오 |
| `product_groups` | category, subcategory, name_ko/en, power_type_ko/en, image, description_ko/en | `catalog_products.json` groups | 45 | 예 |
| `products` | product_group_id, model, procurement_id, name_ko/en, variant_ko, price, image, features_ko/en(TEXT), is_published | `catalog_products.json` products | 168 | 예 |
| `product_specs` | product_id, spec_key, label_ko, value, sort_order | products[].specifications | 약 1,000 | 아니오 |
| `installations` | category, subcategory_ko/en, title_ko/en, image | `catalog_installs.json` | 33 | 예 |
| `product_installation` | product_group_id, installation_id | relatedProductGroupIds | 약 100 | 아니오 |
| `certificates` | title_ko/en, image, entity | `certificates.json` | 7 | 예 |
| `intellectual_properties` | title_ko/en, type_ko/en, image | `certificates.json` | 18 | 예 |
| `inquiries` | name, company, phone, email, topic, message, is_read, ip_address | 신규 (contact 폼) | 가변 | 예 |

외래키는 가이드대로 논리 외래키만 쓰고 DB 제약 조건은 걸지 않는다. 사양을 별도 테이블(`product_specs`)로 분리하는 이유는 관리자에서 사양 항목을 추가·삭제하는 현재 기능을 그대로 지원하기 위해서다.

**MySQL 5.6 주의점**

- JSON 컬럼 타입이 없다(5.7부터). 특징 목록·탭 구성처럼 배열인 값은 TEXT에 `json_encode`로 저장한다.
- `utf8mb4`에서는 인덱스 길이가 767바이트로 제한된다. 인덱스를 거는 문자열 컬럼은 `VARCHAR(191)` 이하로 잡는다.
- 5.6은 2021년 2월에 공식 지원이 끝난 버전이다. 호스팅에서 5.7이나 8.0을 주면 그쪽을 쓰는 편이 낫다(확인 필요 사항 참고).

## 라우트·API 설계

`/admin`은 로그인·로그아웃만 열어 두고 나머지는 모두 `adminAuth` 필터 안에 둔다. `/api`는 공개 페이지가 쓰는 조회용 GET 4개와 문의 접수 POST 1개로 구성한다.

**관리자 (`App\Controllers\Admin`)**

| 경로 | 컨트롤러 | 기능 | 필터 |
| --- | --- | --- | --- |
| `GET/POST admin/login`, `GET admin/logout` | Auth | 로그인·로그아웃 | 없음 |
| `GET admin/dashboard` | Dashboard | 새 문의 수, 최근 수정 내역 | adminAuth |
| `admin/content`, `admin/content/store` | Content | 연혁·사업분야·제품 카드·자료실 문구 | adminAuth |
| `admin/product-pages`, `…/store` | ProductPage | 제품 상세페이지 헤더·탭·설치 섹션 | adminAuth |
| `admin/products`, `…/create`, `…/edit/(:num)`, `…/store`, `…/copy/(:num)`, `…/delete/(:num)` | Product | 제품 목록·검색·등록·복제·수정·숨김·삭제, 사양 항목 추가 | adminAuth |
| `admin/installations` (같은 패턴) | Installation | 설치사례 관리 | adminAuth |
| `admin/certificates` (같은 패턴) | Certificate | 인증서·지식재산권 관리 | adminAuth |
| `admin/inquiries`, `…/(:num)`, `…/delete/(:num)` | Inquiry | 문의 목록·상세·읽음 처리·삭제 | adminAuth |
| `admin/settings`, `…/store` | Setting | 회사 정보·로고, 관리자 비밀번호 변경 | adminAuth |

**공개 API (`App\Controllers\Api`)**

| 메서드·경로 | 컨트롤러 | 대체하는 기존 호출 |
| --- | --- | --- |
| `GET api/content?lang=ko` | Content::show | `content.json`, `ko/content.json` |
| `GET api/products?category=` | Product::list | `data/catalog_products.json` (공개 제품만) |
| `GET api/installations` | Installation::list | `data/catalog_installs.json` |
| `GET api/certificates` | Certificate::list | `data/certificates.json` |
| `GET api/csrf` | Contact::token | 신규 — 정적 HTML 문의폼용 CSRF 토큰 발급 |
| `POST api/contact` | Contact::submit | Worker `submitInquiry` |

모든 API는 가이드 6항의 `{status, message, data}` 형식으로 응답한다. 프런트에서는 `content.js`·`include.js`의 fetch 6곳과 `contact.html`의 문의 전송을 가이드 9항 형식으로 바꾼다.

## 보안 적용

지금 구조에서 발견된 보안 이슈 4건은 이번 전환으로 모두 해결된다. 가장 시급한 것은 문의 개인정보 공개 문제로, 전환 전이라도 먼저 막는 것이 좋다.

| 현재 이슈 | 전환 후 처리 | 위치 |
| --- | --- | --- |
| 문의(이름·전화·이메일)가 공개 저장소 `inquiries.json`에 커밋됨 | DB `inquiries` 테이블에 저장, 관리자만 조회 | `Api/Contact.php`, `InquiryModel.php` |
| 관리자 비밀번호 평문 비교, 시도 횟수 제한 없음 | `admin_users`에 `password_hash()`로 저장, `password_verify()`로 확인. CI4 Throttler로 IP당 로그인 시도 제한(예: 10분에 5회) | `Admin/Auth.php` |
| Worker가 저장소의 어떤 파일이든 덮어쓸 수 있음 | Worker와 GitHub 토큰을 폐기. 관리자는 정해진 테이블만 Query Builder로 수정 | 모델 전체 |
| 이미지 업로드에 확장자·크기 검사 없음 | jpg/png/pdf 화이트리스트, 5MB 제한, `getRandomName()`으로 파일명 재생성, DB에는 상대 경로만 저장 | `Admin/Product.php` 등 업로드 로직 |

**가이드 3항 공통 적용**

- 모든 뷰 출력에 `esc()`를 쓴다. 공개 페이지 JS에는 이미 `esc()` 함수가 있으므로 그대로 유지한다.
- 관리자 폼 전체에 `csrf_field()`를 넣는다. 문의폼은 정적 HTML이라 `csrf_field()`를 넣을 수 없으므로, 페이지가 열릴 때 `GET api/csrf`로 토큰을 받아 `X-CSRF-TOKEN` 헤더로 보낸다.
- 세션은 `DatabaseHandler`(`ci_sessions` 테이블)로 저장한다.
- 문의 API에는 스팸을 막기 위해 IP당 접수 제한과 숨김 필드(honeypot)를 둔다.

## 데이터 이관

기존 JSON 5개는 `php spark import:json` 명령 하나로 DB에 한 번에 옮긴다. 같은 명령을 다시 돌려도 중복이 생기지 않게(기존 데이터를 지우고 다시 넣는 방식) 만들어, 시안 수정이 있어도 언제든 다시 이관할 수 있게 한다.

1. `content.json`과 `ko/content.json`을 합쳐 `site_settings`·`content_items`·`product_pages`에 넣는다. 두 파일의 항목 구성이 같으므로 같은 위치끼리 `_en`/`_ko`로 짝을 맞춘다.
2. `data/catalog_products.json`의 groups 45개 → `product_groups`, products 168개 → `products`, 각 제품의 사양 6항목 → `product_specs`.
3. `data/catalog_installs.json` 33건 → `installations`, 제품군 연결 → `product_installation`.
4. `data/certificates.json` → `certificates` 7건, `intellectual_properties` 18건.
5. 이미지 306개(약 40MB)는 `assets/` → `public/images/`로 폴더 구조 그대로 옮기고, DB 경로 값의 앞부분만 `assets/` → `images/`로 바꾼다.
6. 이관이 끝나면 JSON 원본의 건수와 DB 행 수를 비교하는 검증 결과를 출력한다. 기존 `validate-catalog-data.py`의 점검 항목을 참고한다.

`inquiries.json`의 기존 문의는 현재 테스트 1건뿐이라 옮기지 않는다. 전환 뒤에는 저장소에서 이 파일을 지우고, 커밋 이력에 남은 내용도 정리할지 정해야 한다.

## 단계별 진행 순서

개발자 1인 기준으로 약 21~25 작업일(4~5주)이 걸릴 것으로 추정한다. 가장 큰 부분은 관리자 재구현(현재 `admin.html` 1,277줄 분량의 기능)이다.

1. **사전 확인 (1~2일)** — 호스팅, 도메인, PHP 8.2·MySQL 버전, 문서 루트를 `public/`으로 지정할 수 있는지 확인한다.
2. **문의 개인정보 임시 차단 (0.5일, 즉시)** — 전환을 기다리지 않고 Worker가 `inquiries.json` 대신 담당자 메일로 보내게 바꾸거나 문의 저장을 멈춘다.
3. **기반 구축 (2일)** — `composer.json`, `spark`, `.env.example`, `public/index.php`, `.htaccess`, `Routes.php`, `Filters.php`, `AdminAuth.php`, DB 세션 설정.
4. **DB 마이그레이션·이관 (3일)** — 테이블 13개 마이그레이션, `import:json` 명령, 건수 검증.
5. **공개 API·프런트 연결 (3일)** — API 6개, `content.js`·`include.js` fetch 전환, 인라인 CSS·JS 분리.
6. **관리자 CMS (7~8일)** — `layout.php`, 로그인, 문구·제품 상세·제품·설치사례·인증서·설정 화면, 이미지 업로드.
7. **문의 기능 (1~2일)** — `api/contact`, CSRF 토큰, 스팸 방지, 관리자 문의함, 새 문의 메일 알림(선택).
8. **테스트·검수 (3일)** — 국/영 34개 페이지를 기존 사이트와 화면 비교, 관리자 기능 전체, 보안 항목 점검.
9. **배포·전환 (1~2일)** — 서버 업로드, `composer install`, `php spark migrate`, `php spark import:json`, 권한 775 설정, 도메인 연결. 이후 GitHub Pages를 끄고 Worker와 GitHub 토큰을 폐기한다.

## 확인이 필요한 사항

아래 6가지가 정해져야 1단계를 끝내고 개발을 시작할 수 있다.

- [ ] **호스팅**: 어느 업체를 쓸지, 문서 루트를 `public/`으로 지정할 수 있는지, 비용은 누가 부담하는지 (현재 GitHub Pages는 무료)
- [ ] **MySQL 버전**: 가이드는 5.6이지만, 호스팅에서 5.7·8.0을 주면 그대로 쓸지
- [ ] **도메인**: 현재 `tjsgh3377-sys.github.io/ecoday-en` 주소를 쓰는 곳이 있는지, 전환 후 쓸 도메인
- [ ] **API 메시지 언어**: 가이드 예시의 `操作成功`(중국어)를 그대로 쓸지, 한국어·영어로 바꿀지
- [ ] **가격 정보**: 제품 데이터의 `price` 값을 DB로 옮길지 (지금은 공개 저장소 JSON에 들어 있음)
- [ ] **저장소 이력 정리**: `inquiries.json`이 커밋 이력에 남는 것을 지울지, 저장소를 비공개로 돌릴지
