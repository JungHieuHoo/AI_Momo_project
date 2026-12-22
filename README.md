# FraudBridge AI

## Overview (English)

**FraudBridge AI** is a dual-portal fraud reporting and operator investigation platform built with **FastAPI**, **React/TypeScript/Vite**, and **SQLite/S3**. Customers submit incident reports and evidence screenshots through the **Customer Portal**, while operations teams triage, correlate similar cases, verify extracted evidence, and manage resolutions in the **Report Hub**.

![FraudBridge Core Workflow](docs/FraudBridge-Core-Workflow.png)

### Technical Highlights
- **Layered Backend Architecture:** Clean separation of `routers/`, `services/`, `schemas/`, `core/`, `models/`, and `ai/` with an in-process background analysis worker, rate limiting, `Idempotency-Key` support, and `Cache-Control: no-store` headers on API responses.
- **Privacy-Aware AI Pipeline:** Automatic PII masking (phone numbers, bank account numbers, emails, URLs) before sending report text to **Google Gemini** (`google-genai`), paired with Pydantic structured JSON outputs and automatic model fallback on HTTP `429`/`5xx` errors.
- **Local AI Fallback (No API Key Required):** Supports fully offline processing with **Tesseract OCR** (`vie` + `eng`) and **ONNX Runtime** (`Xenova/multilingual-e5-small`) for similarity matching.
- **Flexible Storage & Reporting:** Supports both local disk and S3-compatible object storage (`boto3`) for evidence images, plus Excel exports (`openpyxl`).
- **Automated Testing:** Unit and API integration tests (`unittest` + FastAPI `TestClient` with mocked AI providers) in `tests/test_core.py` and `tests/test_hieu_integration.py`.

---

## Tổng quan (Tiếng Việt)

Cổng người dùng tiếp nhận phản ánh và ảnh bằng chứng. Report Hub giúp đội ngũ vận hành lọc phản ánh, xem kết quả phân tích, đối chiếu bằng chứng và xử lý hồ sơ. Hai giao diện dùng chung API và SQLite.

## Mã nguồn

[Kho lưu trữ GitHub](https://github.com/JungHieuHoo/AI_Momo_project). Mã nguồn ứng dụng được đặt trực tiếp tại thư mục gốc của kho lưu trữ.

## Cách chạy

Yêu cầu **Python 3.12 (64-bit)** và **Node.js 22.12** trở lên. Mở PowerShell tại thư mục gốc `AI_Momo_project` và thực hiện theo các bước sau:

```powershell
# 1. Tạo môi trường ảo và cài thư viện lõi + Gemini
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-gemini.txt

# (Tùy chọn) Nếu muốn chạy mô hình AI cục bộ không cần API key, cài thêm:
# .\.venv\Scripts\python.exe -m pip install numpy onnxruntime tokenizers tesserocr
# .\.venv\Scripts\python.exe -m backend.models.local

# 2. Cài thư viện Node.js và build giao diện Cổng người dùng
npm.cmd ci
npm.cmd run build:customer

# 3. Tạo tệp .env nếu dùng chế độ gemini (khai báo GEMINI_API_KEY)
# Ví dụ:
# GEMINI_API_KEY=your_gemini_api_key
# GEMINI_MODEL_FAST=gemini-3.5-flash-lite
# GEMINI_MODEL_SMART=gemini-4-hydrogen
# GEMINI_EMBED_MODEL=gemini-embedding-2
# FB_GEMINI_SEND_IMAGES=0

# 4. Khởi chạy máy chủ local với bộ 50 hồ sơ mẫu có sẵn
$env:FB_DEMO_DATA_DIR = 'data/operator-demo-50'
$env:FB_DEMO_SEED = '0'
$env:FB_AI_PROVIDER = 'gemini'
.\.venv\Scripts\python.exe -m backend.demo --port 8013
```

Sau khi máy chủ khởi động, truy cập:

- [Cổng người dùng](http://127.0.0.1:8013/customer/) để gửi và tra cứu phản ánh.
- [Report Hub](http://127.0.0.1:8013/#reports) để tiếp nhận, phân tích và xử lý phản ánh.

**Ghi chú vận hành:**

- Nếu muốn chạy ở chế độ cục bộ (không gọi Gemini API), đổi `$env:FB_AI_PROVIDER = 'local'` trước khi khởi động máy chủ.
- Nếu muốn khởi tạo mới lại bộ 50 hồ sơ mẫu trong `data/operator-demo-50`, chạy `.\.venv\Scripts\python.exe -m scripts.seed_operator_demo`.
- Khi triển khai trên nền tảng cloud (như Render), sử dụng lệnh khởi động `uvicorn backend.demo:create_demo --factory --host 0.0.0.0 --port $PORT` và khai báo các biến môi trường (`GEMINI_API_KEY`, `GEMINI_MODEL_FAST`, `GEMINI_MODEL_SMART`, `GEMINI_EMBED_MODEL`, `FB_AI_PROVIDER`) vào mục Environment Variables.

## Thư viện mã nguồn mở

| Thành phần | Công nghệ và thư viện |
| --- | --- |
| Cổng người dùng | React, TypeScript, Vite, Lucide |
| Giao diện vận hành | HTML, CSS, JavaScript |
| API và cơ sở dữ liệu | Python, FastAPI, Pydantic, Uvicorn, SQLite, python-multipart, idna, HTTPX |
| Ảnh bằng chứng và xuất Excel | Pillow, boto3 cho kho ảnh S3, openpyxl |
| AI đám mây và cục bộ | Google Gemini (`google-genai`), Tesseract (`tesserocr`), NumPy, ONNX Runtime, Tokenizers, python-dotenv |
| Kiểm thử API | unittest, HTTPX |

Danh sách phụ thuộc được khai báo trong `package.json`, `package-lock.json` và các tệp `requirements*.txt`.

## Tài nguyên hiện thời

| Tài sản | Vị trí trong mã nguồn |
| --- | --- |
| Logo và biểu tượng FraudBridge | `assets/` và `web/favicon.svg` |
| Phông chữ Be Vietnam Pro | `web/fonts/` kèm giấy phép SIL Open Font License |
| Phông chữ DM Sans VN | `customer-portal/public/fonts/` kèm ghi công và giấy phép SIL Open Font License |
| Lưu đồ xử lý | `docs/FraudBridge-Core-Workflow.png` |
| Dữ liệu kiểm thử và mẫu vận hành | `data/operator-demo-50/`, `backend/demo_data.py`, `backend/review_data.py` và `scripts/` |

## Công cụ và mô hình AI

| Công cụ | Vai trò |
| --- | --- |
| Google Gemini qua `google-genai` | Trích xuất thông tin, gợi ý hồ sơ tương đồng và trả lời hỏi đáp theo hồ sơ (cấu hình qua các biến môi trường `GEMINI_API_KEY`, `GEMINI_MODEL_FAST`, `GEMINI_MODEL_SMART`, `GEMINI_EMBED_MODEL`) |
| Tesseract OCR với `vie` và `eng` | Nhận diện chữ từ ảnh bằng chứng khi chạy cục bộ |
| Multilingual E5 Small (`Xenova/multilingual-e5-small`, ONNX) | Gợi ý phản ánh có thủ đoạn tương đồng khi chạy ở chế độ `local` |