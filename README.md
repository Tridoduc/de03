# de03 (Đề số 4 - bookstore)

## Chạy local
- Đặt dự án trong môi trường PHP/MySQL (hoặc `docker compose up -d --build`) và import `database/bookstore.sql`.

## CI/CD
- Push lên `main` hoặc merge PR chạy `.github/workflows/deploy.yml` (kiểm tra cú pháp PHP + gọi Render Deploy Hook nếu có secret).
- Feature branch: feature/add-users
