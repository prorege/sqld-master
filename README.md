# SQLD 합격 마스터 — 인터랙티브 학습 프로그램

SQL Developer 자격검정을 위한 웹 기반 인터랙티브 학습 시스템.
29개 절의 슬라이드 학습 + 145+ 미니 퀴즈로 구성되어 있습니다.

## 🚀 빠른 시작

`index.html`을 브라우저로 열면 바로 학습이 시작됩니다.

## 📚 구성

- **과목 1: 데이터 모델링의 이해** (11개 절)
  - 1장. 데이터 모델링 기초 (5절)
  - 2장. 데이터 모델과 SQL (6절)
- **과목 2: SQL 기본 및 활용** (18개 절)
  - 1장. SQL 기본 (7절)
  - 2장. SQL 활용 (7절)
  - 3장. 관리 구문 (4절)

## ⌨ 키보드 단축키

- `Shift + ←` / `Shift + →` — 이전/다음 절 이동
- `←` / `→` — 슬라이드 내 이동
- `Esc` — 모달 닫기

## 🌐 Vercel 배포 방법

### 방법 1. Vercel CLI (가장 빠름)

```bash
# 1. Vercel CLI 설치 (Node.js 필요)
npm install -g vercel

# 2. 프로젝트 폴더에서 배포
cd SQLD
vercel

# 3. 안내에 따라 로그인 + 프로젝트 설정 → 자동 배포
# 4. 배포 URL 확인 (예: https://sqld-xxxx.vercel.app)
```

### 방법 2. GitHub 연동 (지속적 배포)

```bash
# 1. Git 초기화 및 GitHub 푸시
git init
git add .
git commit -m "Initial commit: SQLD 학습 프로그램"
git branch -M main
git remote add origin https://github.com/<username>/sqld.git
git push -u origin main
```

그 다음 [vercel.com](https://vercel.com) 로그인 → **New Project** → GitHub 저장소 import → **Deploy** 클릭.
이후 GitHub에 push할 때마다 자동 배포됩니다.

### 방법 3. 드래그 앤 드롭 (가장 쉬움)

1. [vercel.com](https://vercel.com) 로그인
2. **Add New** → **Project** → **Browse all templates** 옆 **Upload**
3. SQLD 폴더 전체를 드래그
4. **Deploy** 클릭

## 📁 파일 구조

```
SQLD/
├── index.html                      ← 메인 진입점 (통합 학습)
├── vercel.json                     ← Vercel 설정
├── README.md                       ← 이 문서
├── SQLD_학습허브.html               ← 절 카드 인덱스 페이지
├── SQLD_통합학습.html               ← 통합 학습 (이전 버전)
├── SQLD_Ontology.html              ← 개념 온톨로지 (참고용)
├── SQLD_1장1절_인터랙티브.html       ← 과목 1 - 1장 1절
├── SQLD_1장2절_엔터티_인터랙티브.html ← 과목 1 - 1장 2절
├── ... (총 29개 절 파일)
└── SQLD_과목2_3장4절_DCL_인터랙티브.html ← 마지막 절
```

## 🛠 기술 스택

- 순수 HTML/CSS/JavaScript (프레임워크 없음)
- iframe 기반 통합 페이지
- localStorage로 학습 진행률 저장
- Pretendard 한글 폰트 (jsDelivr CDN)

## 📝 학습 진행률

학습 진행률은 브라우저 localStorage에 저장됩니다.
- 절을 한 번 열면 자동으로 완료 처리
- 사이드바에서 ✓ 마크로 확인
- 헤더의 진행률 바로 전체 진도 확인
- 좌측 하단 "↻ 학습 진행률 초기화"로 리셋 가능

## 🎯 사용 팁

- **순서대로 학습**: 첫 진입 시 "🚀 처음부터 시작" 버튼
- **이어서 학습**: 두 번째 방문부터 "↻ 이어서" 버튼이 나타남
- **건너뛰기**: 좌측 사이드바에서 원하는 절을 직접 클릭
- **모든 절 완료**: 자동으로 축하 모달이 표시됨

---

**Made with ❤️ for SQLD 합격을 응원합니다!**
