# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

영수증 이미지/PDF를 업로드하면 **Upstage Vision LLM**이 자동으로 내용을 파싱·구조화하여 지출 데이터를 생성하는 경량 웹 애플리케이션 (1일 스프린트 MVP).

- **OCR 목표**: 한국어·영어 영수증 80% 이상 파싱 성공
- **응답 시간**: 업로드 → 파싱 완료 10초 이내
- **데이터 영속성**: `localStorage` 병행 저장 (Vercel 서버리스 파일 시스템 비지속 대응)

---

## 개발 명령어

### 백엔드 (FastAPI)

```bash
cd backend
python -m venv venv
source venv/Scripts/activate          # Windows
pip install -r requirements.txt

# 개발 서버 실행 (http://localhost:8000)
uvicorn main:app --reload

# Swagger UI 확인
open http://localhost:8000/docs
```

### 프론트엔드 (React + Vite)

```bash
cd frontend
npm install

# 개발 서버 실행 (http://localhost:5173)
npm run dev

# 프로덕션 빌드
npm run build
```

### 환경 변수

루트의 `.env` 파일에 설정:

```env
UPSTAGE_API_KEY=up_xxx...
VITE_API_BASE_URL=http://localhost:8000   # 로컬 개발 시
```

Vercel 배포 시 `VITE_API_BASE_URL`은 빈값(`""`)으로 설정해 상대 경로 사용.  
`DATA_FILE_PATH`는 `VERCEL=1` 환경 감지 시 자동으로 `/tmp/expenses.json` 사용.

---

## 아키텍처

```
User Browser (React + Vite + TailwindCSS)
    │
    │  multipart/form-data (JPG/PNG/PDF)
    ▼
FastAPI Backend (backend/main.py)
    ├── POST /api/upload
    │     ├─ 파일 형식/크기 검증 (10MB 제한)
    │     ├─ 이미지 Base64 인코딩 (Pillow) / PDF → 이미지 변환 (pdf2image)
    │     ├─ LangChain Chain: ChatUpstage + PromptTemplate + JsonOutputParser
    │     └─ UUID 생성 후 expenses.json에 append
    │
    ├── GET    /api/expenses        # 전체 조회 (날짜 필터: from, to)
    ├── DELETE /api/expenses/{id}   # 항목 삭제 (UUID)
    ├── PUT    /api/expenses/{id}   # 항목 수정
    └── GET    /api/summary         # 총합·카테고리별 통계 (month 쿼리)
```

### 백엔드 구조

```
backend/
├── main.py                      # FastAPI 앱, CORS 설정, 라우터 등록
├── routers/
│   ├── upload.py                # POST /api/upload
│   ├── expenses.py              # GET, DELETE, PUT /api/expenses
│   └── summary.py               # GET /api/summary
├── services/
│   ├── ocr_service.py           # LangChain + Upstage 연동, Base64 전처리
│   └── storage_service.py       # expenses.json 읽기/쓰기 (load/save/append)
├── data/
│   └── expenses.json            # 지출 데이터 저장 (JSON 배열)
└── requirements.txt
```

### 프론트엔드 구조

```
frontend/src/
├── pages/
│   ├── Dashboard.jsx            # 메인 대시보드 (/)
│   ├── UploadPage.jsx           # 업로드 페이지 (/upload)
│   └── ExpenseDetail.jsx        # 상세/수정 (/expense/:id)
├── components/
│   ├── DropZone.jsx             # 드래그 앤 드롭 업로드
│   ├── ParsePreview.jsx         # OCR 결과 인라인 편집 폼
│   ├── ExpenseCard.jsx          # 지출 내역 카드 (가게명, 날짜, 금액, 뱃지)
│   ├── SummaryCard.jsx          # 총 지출 / 이번달 / 카테고리 요약
│   ├── FilterBar.jsx            # 날짜 범위 필터
│   ├── Header.jsx               # 상단 네비게이션
│   ├── Badge.jsx                # 카테고리 뱃지
│   ├── Modal.jsx                # 삭제 확인 다이얼로그
│   ├── Toast.jsx                # 저장/삭제/오류 알림 (3초 자동 소멸)
│   └── ProgressBar.jsx          # OCR 처리 진행 표시
└── api/
    └── axios.js                 # Axios 인스턴스 (VITE_API_BASE_URL 사용)
```

---

## 핵심 구현 상세

### OCR LLM 프롬프트 (ocr_service.py)

Upstage `document-digitization-vision` 모델 사용. 시스템 프롬프트에 JSON 스키마를 명시하고 `JsonOutputParser`로 파싱:

```python
SYSTEM_PROMPT = """
당신은 영수증 OCR 전문가입니다.
이미지에서 아래 JSON 형식으로만 응답하세요. 다른 텍스트는 포함하지 마세요.

{
  "store_name": "string",
  "receipt_date": "YYYY-MM-DD",
  "receipt_time": "HH:MM or null",
  "category": "식료품|외식|교통|쇼핑|의료|기타",
  "items": [{"name": "string", "quantity": int, "unit_price": int, "total_price": int}],
  "subtotal": int,
  "discount": int,
  "tax": int,
  "total_amount": int,
  "payment_method": "string or null"
}
"""
```

### 데이터 스키마 (expenses.json)

```json
{
  "id": "uuid-v4-string",
  "created_at": "2025-07-15T14:30:00Z",
  "store_name": "이마트 강남점",
  "receipt_date": "2025-07-15",
  "receipt_time": "13:25",
  "category": "식료품",
  "items": [{"name": "신라면 멀티팩", "quantity": 2, "unit_price": 4500, "total_price": 9000}],
  "subtotal": 10800,
  "discount": 500,
  "tax": 0,
  "total_amount": 10300,
  "payment_method": "신용카드",
  "raw_image_path": "uploads/receipt_20250715_001.jpg"
}
```

### Axios 인스턴스

```js
// frontend/src/api/axios.js
import axios from 'axios'
const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8000',
})
export default api
```

---

## 디자인 시스템

TailwindCSS 기반. 주요 토큰:

| 역할 | 클래스 |
|------|--------|
| 주요 색상 (CTA, 링크) | `indigo-600` / hover: `indigo-700` |
| 성공 Toast | `bg-green-500` |
| 오류 메시지 / 삭제 | `bg-red-500` |
| OCR 처리 중 상태 | `bg-blue-500` |
| 카드 스타일 | `bg-white rounded-xl border border-gray-200 shadow-sm hover:shadow-md` |
| DropZone 기본 | `border-2 border-dashed border-gray-300 rounded-xl p-12` |

반응형 카드 그리드: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4`  
폰트: `Pretendard`, 폴백 `Noto Sans KR`

---

## 배포 (Vercel)

- 프론트엔드: `@vercel/static-build`
- 백엔드: `@vercel/python` + `Mangum` (ASGI 래퍼)
- Vercel 등록 환경변수: `UPSTAGE_API_KEY`
- 데이터 파일: `VERCEL=1` 감지 시 `/tmp/expenses.json` 자동 사용

---

## 테스트용 샘플 이미지

`images/` 디렉토리에 한국어 영수증 샘플 14장 + PDF 1개 포함 (이마트, 스타벅스, CU, 롯데 등).  
로컬 개발 시 `POST /api/upload`에 이 파일들을 사용해 OCR 검증 가능.

---

## 주요 리스크

| 리스크 | 대응 |
|--------|------|
| Vercel 서버리스 파일 비지속 | `localStorage` 병행 저장 또는 Railway 배포 전환 |
| Upstage API 타임아웃 | 15초 타임아웃 설정, 재시도 안내 UI |
| PDF 변환 실패 (pdf2image) | Poppler 설치 필요; 미설치 시 이미지 업로드로 대체 안내 |
