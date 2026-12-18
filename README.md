# PhishGuard VN (Next.js + React)

Ứng dụng web phát hiện **Spam Email** và **URL Phishing** xây dựng bằng **Next.js (App Router)**, **React 19**, **TypeScript** và **Tailwind CSS**.

## Tính năng chính
- **Phân tích cục bộ tức thì (Heuristic Engine)** trong `src/lib/analyzer.ts`: kiểm tra HTTP, IP trực tiếp, link rút gọn, đuôi tên miền rủi ro (`.xyz`, `.top`, `.tk`...), Punycode (`xn--`), lỗi giả mạo thương hiệu (Typosquatting), từ khóa khẩn cấp/lừa đảo tiếng Việt & tiếng Anh.
- **API Route phía server** (`POST /api/analyze`): tích hợp **Gemini API** (phân tích ngữ cảnh AI) và **Google Safe Browsing API** (tra cứu blacklist URL) — bảo mật API key qua biến môi trường `.env.local` hoặc nhập tạm qua giao diện **Cấu hình API**.
- **Giao diện React tương tác**: đồng hồ đo điểm rủi ro SVG, tô sáng từ khóa trong nội dung email, giải phẫu cấu trúc URL, lưu lịch sử `localStorage` và xuất báo cáo JSON.

## Chạy cục bộ
```bash
npm install
cp .env.example .env.local   # (tùy chọn) thêm API key
npm run dev
```
Mở `http://localhost:3000`.
