# KC 어린이 의류 인증 AI

**사진 한 장 → AI 분석 → 신청서 + 성적서 자동 생성**

어린이 의류(아동용 섬유제품) KC 공급자적합성확인 인증 전 과정을 자동화합니다.

---

## 기능

| 기능 | 설명 |
|------|------|
| 📸 사진 분석 | 의류 사진으로 소재·카테고리·위험성 자동 판별 |
| 💰 비용 견적 | 부속서 15 시험 항목별 예상 비용 산출 |
| 📋 신청서 자동 작성 | KATRI 시험분석신청서 자동 완성 (.docx) |
| 📄 성적서 초안 생성 | 시험성적서 초안 자동 생성 (.docx) |

---

## 배포 방법 (Vercel — 무료)

### 1. API 키 발급
https://console.anthropic.com → API Keys → Create Key (sk-ant-...)

### 2. GitHub 업로드
1. github.com → New Repository → "kc-clothing"
2. 파일 전체 업로드 → Commit

### 3. Vercel 배포
1. vercel.com → New Project → GitHub 연결
2. Environment Variables 추가:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-발급받은키`
3. Deploy 클릭 → 2분 후 URL 발급

---

## 로컬 실행

```bash
# .env.local 파일 생성
echo "ANTHROPIC_API_KEY=sk-ant-발급받은키" > .env.local

# 설치 및 실행
npm install
npm run dev

# 브라우저 http://localhost:3000
```

---

## 파일 구조

```
kc-clothing-app/
├── app/
│   ├── layout.js              ← 공통 레이아웃
│   ├── page.js                ← 메인 UI (4단계 플로우)
│   └── api/
│       ├── analyze/route.js   ← Claude AI 분석 (사진+정보)
│       └── generate-docs/     ← Word 문서 생성
│           └── route.js       ← 신청서 + 성적서 자동생성
├── .env.example
├── next.config.js
└── package.json
```
