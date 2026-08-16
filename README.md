# KPI Lab Web App

Ứng dụng KPI/lịch trực nội bộ, chạy hoàn toàn phía trình duyệt (React qua CDN, không cần build).
Dữ liệu lưu bằng `localStorage` — chỉ tồn tại trên trình duyệt đang dùng, không đồng bộ giữa các máy.

## Deploy

Project Firebase: `lam-uyen`. Đã cấu hình GitHub Actions để tự deploy lên Firebase Hosting
mỗi khi push vào nhánh `main`. Cần thêm secret `FIREBASE_SERVICE_ACCOUNT_LAM_UYEN`
trong Settings → Secrets and variables → Actions của repo.

Deploy thủ công (không qua GitHub Actions):
```
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```
