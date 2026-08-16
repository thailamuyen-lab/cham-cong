# KPI Lab Web App

Ứng dụng KPI/lịch trực nội bộ (React qua CDN, không cần build).
Đăng nhập bằng Google (Firebase Auth). Dữ liệu lưu trên Firestore,
project `lam-uyen`, tất cả trong collection có prefix `kpilab_`
(hiện tại: `kpilab_data`) để không đụng dữ liệu của các app khác
dùng chung project này.

## Bắt buộc trước khi chạy được

1. Firebase Console → project `lam-uyen` → Build → Authentication →
   Sign-in method → bật provider **Google**.
2. Firebase Console → Build → Firestore Database → tạo database
   (nếu chưa có) → tab **Rules**, dùng rule tối thiểu sau (chỉ cho
   người đã đăng nhập đọc/ghi):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /kpilab_data/{docId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

Lưu ý: hiện tại **bất kỳ ai đăng nhập bằng Google** đều vào được app
và đọc/ghi được dữ liệu chung (không giới hạn theo email). Nếu sau
này muốn giới hạn người dùng, có thể thêm điều kiện email vào rule
trên hoặc thêm lại danh sách email cho phép trong code.

## Deploy

Đã cấu hình GitHub Actions tự deploy lên Firebase Hosting khi push
vào nhánh `main`. Cần thêm secret `FIREBASE_SERVICE_ACCOUNT_LAM_UYEN`
trong Settings → Secrets and variables → Actions của repo.

Deploy thủ công (không qua GitHub Actions):
```
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```
