# MyTimePyo — 대전대학교 시간표 · 학점 · 졸업 · 공지 · 학식 올인원 웹 앱

<img width="440" alt="MyTimePyo" src="docs/04_mytimepyo_sunset_5day_animated.gif" />

대전대학교 개설강좌 엑셀(`.xlsx`, `.xls`, `.csv`) 및 **에브리타임 시간표 스크린샷 자동 인식**으로 시간표를 바로 편성하고, **캠퍼스맵 · 건물별 이동 동선 경고**, **출석 체크 · 웹 GPS 인증 · F 위험도**, **학점 계산기 & 2022~2026학번 전 학과(55개+) 졸업자가진단**, **날짜별 수업 필기 노트 게시판**, **학교 공지사항 앱 내 바로 보기**, **오늘의 학식(3곳 비교)**까지 한곳에서 관리하는 캠퍼스 허브 웹 애플리케이션입니다.

> **실행 링크 (Live Demo):** [https://och7905.github.io/MyTimePyo/](https://och7905.github.io/MyTimePyo/)
>
> **안내:** 본 저장소는 **MyTimePyo**의 아키텍처와 분석 결과를 소개하기 위한 **쇼케이스(Showcase) 저장소**입니다. 실제 전체 코드는 별도의 비공개 저장소에서 관리하고 있습니다.

---

## 주요 화면 미리보기

### 1. 메인 홈 허브 대시보드
> 현재 학기·전공, 활성 시간표 학점, 누적 평점·졸업 충족률, 출석 F 위험, 공지·학식까지 한눈에 보고 바로 진입합니다.

![MyTimePyo 메인 홈 대시보드](docs/screenshots/home-dashboard.png)

### 2. 학교 공지사항 (앱 내 본문 · 첨부파일 바로 보기)
> 학교 홈페이지로 이동하지 않고 목록 검색·키워드 필터·게시글 본문·이미지·첨부파일 다운로드를 앱 안에서 바로 열람합니다.

![학교 공지사항 앱 내 바로 보기](docs/screenshots/school-notices.png)

### 3. 오늘의 학식 · 주간 식단표 (혜화문화관 · 2생활관 · 5생활관 HRC)
> 3곳 식당의 오늘 메뉴를 한 화면에서 나란히 비교하거나 식당별 월~금 주간 식단표를 확인할 수 있습니다.

![오늘의 학식 3곳 비교](docs/screenshots/cafeteria-menu.png)

### 4. 졸업자가진단 (2022~2026학번 전 학과 공식 기준 & 교양 엑셀 자동 입력)
> 입학년도·학과 입력/선택 시 대전대 공식 졸업학점 기준이 자동 적용되며, 성적표·교양영역 엑셀을 올리면 영역별 이수 현황이 자동 계산됩니다.

![대전대 졸업자가진단](docs/screenshots/graduation-audit.png)

---

## 핵심 기능 요약

1. **메인 홈 허브 & 다크 모드**
   - 핵심 학사 관리 / 수강·캠퍼스 생활 / 스마트 도구·데이터 관리 3개 섹션 카드 구조
   - Pretendard Variable 폰트, 반응형 모바일 하단 5탭 바, 다크/라이트 테마 전환 지원

2. **엑셀 시간표 즉시 적용 & 에브리타임 스크린샷 자동 인식**
   - 개설강좌 엑셀 업로드 시 2단 병합 헤더·교시·건물명·강의 비고(`구)`, `원격강의`, `사이버강의`, `플립러닝` 등)를 자동 인식해 시간표에 바로 반영
   - **에타 스샷 자동 인식**: 시간표 캡처 이미지 업로드 또는 `Ctrl+V` 붙여넣기 시 블록 위치·요일·시간·색상·OCR 텍스트를 추출하고 저장된 학교 개설강좌 카탈로그와 교수·시간·강의실로 교차 검증 보정

3. **에브리타임 스타일 주간 시간표 · 캠퍼스맵 · 건물 동선 경고**
   - 다중 플랜 생성/복제/자동 채우기, `전공/영역` 2단계 트리 필터(`★` 즐겨찾기), `내 전공 / 타전공` 분류
   - 상단 **`캠퍼스맵`** 버튼으로 건물명·호관 번호가 표기된 대전대 캠퍼스맵(최대 300% 확대·드래그, 타 학교 커스텀 맵 업로드 가능)을 보며 연강 이동 동선 확인

4. **학점 계산기 & 2022~2026학번 전 학과 졸업자가진단**
   - 4.5/4.3 평점, 학기별 추이 SVG 그래프, 등급 비율 바 차트, `이수상황표.xls` 성적 엑셀 자동 입력
   - **55개+ 대전대 전 학과(2022~2026학번)** 공식 졸업학점 기준 및 학번별 교양 이수구성표 가이드, `교양영역.xls` 자동 진단, 초과 학점 자동 이월(`전필→전선`, `전선/교양→일선`)

5. **출석 체크 · 시험/과제 · 날짜별 수업 필기 노트 게시판 · 학기 리포트**
   - 과목별 출석 F 위험도(`안전`/`주의`/`위험`/`F확정`) 및 Haversine 웹 GPS 위치 보조 인증
   - 내 시간표 과목 기준 **시험·과제·발표 D-Day 관리** + **날짜별 수업 필기 노트 게시판**(과목 필터, 태그, 상단 고정, 본문 복사) + 종합 학기 리포트

6. **친구 시간표 · 시간표 마법사 · 학교 공지/학식 · 백업/아카이브**
   - 공유 코드/링크 기반 친구 시간표 실시간 수업·공강 비교, 백트래킹 자동 시간표 마법사
   - GitHub Actions 정기 크론(`public/school-data.json`) + Vercel 서버리스 프록시(`/api/school-proxy`) 이중 구조로 공지·학식 고속 로딩
   - 통합 JSON 백업/선택 복원, 2x 고해상도 PNG 저장, 학기 아카이빙 & `Diff` 비교, 영역별 안전 초기화

---

## 기술 스택

- **Frontend**: React 19, TypeScript 5, Tailwind CSS 4, Lucide React
- **Parsing & OCR**: SheetJS (`xlsx`), Tesseract.js (`kor+eng` 동적 로드)
- **Hosting & Proxy**: GitHub Actions + GitHub Pages (`./dist`, 정기 스냅샷 갱신) / Vercel Serverless Function (`/api/school-proxy`)
- **Build & Test**: Vite 7 (코드 스플리팅 적용), Vitest 3 (16개 테스트 파일 · 68개 단위 테스트)

---

## 프로젝트 구조

```text
MyTimePyo/
├─ .github/workflows/
│  └─ deploy.yml                      # GitHub Pages 자동 빌드·배포 및 공지/학식 정기 갱신
├─ api/
│  └─ school-proxy.ts                 # Vercel 서버리스 프록시 (학교 공지·학식 HTML)
├─ docs/screenshots/                  # README 시연 스크린샷 (홈, 공지, 학식, 졸업자가진단)
├─ public/
│  ├─ campus-map.jpg                  # 대전대 캠퍼스맵 이미지 (건물명·호관 표기)
│  └─ school-data.json                # 대전대 공지·3곳 학식 정적 스냅샷
├─ scripts/
│  └─ fetch-school-data.mjs           # 대전대 공지·학식 스냅샷 수집 스크립트
├─ src/
│  ├─ types/timetable.ts              # 전체 도메인 타입 정의
│  ├─ hooks/useDebouncedValue.ts      # 대용량 강좌 검색 디바운스 훅
│  ├─ utils/
│  │  ├─ common.ts                    # 공통 시간·건물·수치 유틸
│  │  ├─ excelParser.ts               # SheetJS 파서, 2단 병합 헤더 탐지, 열 매핑
│  │  ├─ normalizer.ts                # 교시/시간, 건물/호실, 카테고리, 비고 정규화
│  │  ├─ everytimeScreenshotParser.ts # 에타 스샷 블록 감지, OCR, 카탈로그 교차 매칭
│  │  ├─ timetableGrid.ts             # 시간 충돌 감지, 그리드 배치, 플랜 요약
│  │  ├─ buildingRoute.ts             # 건물 필터, 연강 이동 동선 분석
│  │  ├─ majorProfile.ts              # 내 전공 분류, 2단계 단과대·학과 트리 생성
│  │  ├─ attendance.ts                # 출석 F 위험도 및 Haversine GPS 거리 계산
│  │  ├─ gpaCalculator.ts             # 학점 계산기(4.5/4.3) 및 추이/분포 집계
│  │  ├─ transcriptParser.ts          # 성적표 엑셀(이수상황표) 자동 파서
│  │  ├─ djuGraduationTable.ts        # 2022~2026학번 대전대 55개+ 학과 공식 졸업기준 DB
│  │  ├─ graduationAudit.ts           # 졸업자가진단 및 초과 학점 이월 계산
│  │  ├─ graduationExcelParser.ts     # 교양 영역별 이수 엑셀 자동 파서
│  │  ├─ friendTimetable.ts           # 친구 시간표 공유 코드 인코딩/공통 공강 계산
│  │  ├─ schoolFeed.ts                # 대전대 공지·학식 파서 및 스냅샷/프록시 로더
│  │  ├─ timetableWizard.ts           # 백트래킹 시간표 자동 조합 탐색
│  │  ├─ timetableExport.ts           # Canvas 2x 고해상도 PNG 내보내기
│  │  ├─ schoolPreset.ts              # 학교 열 매핑 프리셋 내보내기/불러오기
│  │  ├─ shareAndNotify.ts            # 시간표 텍스트 요약 공유 & 브라우저 알림
│  │  ├─ semesterArchive.ts           # 학기 아카이브 & 스키마 마이그레이션
│  │  ├─ timetableDiff.ts             # 플랜/개정 엑셀 변경점 비교(Diff)
│  │  ├─ semesterReport.ts            # 종합 학기 리포트 집계
│  │  ├─ dataSync.ts                  # 고아 과목 ID 참조 자동 정리
│  │  ├─ storage.ts                   # localStorage 영속화, 통합 백업/복원, 초기화
│  │  ├─ sampleData.ts                # 테스트용 샘플 시간표 데이터셋
│  │  └─ __tests__/                   # Vitest 단위 테스트 (16개 파일, 68개 테스트)
│  └─ components/                     # UI 컴포넌트 (HomeDashboard, Planner, OCR, Notices 등)
├─ index.html                         # Pretendard Variable 폰트, 파비콘, 메타 설정
├─ vercel.json                        # Vercel 배포 및 /api 프록시 라우팅
├─ vite.config.ts                     # Vite 코드 스플리팅 & 로컬 프록시 미들웨어
└─ package.json
```

---

## 로컬 실행 및 테스트

```bash
# 의존성 설치
npm install

# 개발 서버 실행 (로컬 /api/school-proxy 자동 활성화)
npm run dev

# 단위 테스트 실행 (Vitest)
npm test

# 최신 학교 공지·학식 스냅샷 수동 갱신
node scripts/fetch-school-data.mjs

# 프로덕션 빌드 및 미리보기
npm run build
npm run preview
```

---

## 배포 가이드

### GitHub Pages (GitHub Actions 자동 배포)
1. 저장소의 **Settings → Pages → Source**를 **`GitHub Actions`**로 설정합니다.
2. `main` 브랜치에 push하면 `.github/workflows/deploy.yml`이 최신 학교 공지·학식 스냅샷을 수집한 뒤 `./dist`를 자동 배포합니다.
3. 매일 한국시간 `08:00 / 11:00 / 14:00 / 17:00`에 공지·학식 스냅샷이 자동 갱신됩니다.

### Vercel (실시간 프록시 포함)
- GitHub 저장소를 Vercel에 연결하면 Vite 설정과 `api/school-proxy.ts` 서버리스 함수가 별도 설정 없이 즉시 활성화됩니다.

---

## 라이선스

이 프로젝트는 [MIT License](./LICENSE)에 따라 배포됩니다.
