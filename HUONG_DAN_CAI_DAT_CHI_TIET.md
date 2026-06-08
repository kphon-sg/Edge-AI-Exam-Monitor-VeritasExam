# Hướng Dẫn Cài Đặt Dự Án VeritasExam

Chào bạn! Đây là hướng dẫn từng bước để cài đặt và chạy dự án này trên máy tính của bạn hoặc của bạn bè. Dự án sử dụng mô hình Full-stack: React (Frontend), Node.js/Express (Backend) và MySQL (Database).

## 1. Yêu cầu hệ thống (Prerequisites)

Hãy chắc chắn rằng máy tính đã cài đặt các công cụ sau:

1.  **Node.js**: Phiên bản 18 trở lên. (Tải tại [nodejs.org](https://nodejs.org/)).
2.  **MySQL Server**: Bạn có thể dùng **XAMPP**, **WAMP** hoặc cài đặt MySQL Server độc lập.
3.  **Code Editor**: Khuyên dùng **Visual Studio Code**.

---

## 2. Các bước thiết lập Database (MySQL)

Dự án này yêu cầu một cơ sở dữ liệu MySQL để lưu trữ thông tin kỳ thi, sinh viên và giáo viên.

1.  **Mở công cụ quản lý MySQL** (Ví dụ: `phpMyAdmin` từ XAMPP hoặc `MySQL Workbench`).
2.  **Tạo một Database mới** có tên là: `edge_ai_exam` (hoặc tên bất kỳ bạn muốn, nhưng nhớ cập nhật file `.env`).
3.  **Import dữ liệu**:
    *   Sử dụng file `/veritas_exam_mysql.sql` để tạo cấu trúc bảng.
    *   (Tùy chọn) Sử dụng file `/seed_data.sql` để thêm dữ liệu mẫu nếu cần.

---

## 3. Thiết lập biến môi trường (Environment Variables)

1.  Trong thư mục gốc của dự án, tìm file mang tên `.env.example`.
2.  **Đổi tên** (Rename) file này thành `.env`.
3.  Mở file `.env` và cập nhật thông tin kết nối MySQL của bạn:
    ```env
    DB_HOST=localhost
    DB_PORT=3306
    DB_USER=root        # Username MySQL của bạn
    DB_PASSWORD=123456  # Password MySQL của bạn
    DB_NAME=edge_ai_exam
    JWT_SECRET=veritas_secret_key_2024
    NODE_ENV=development
    ```

---

## 4. Cài đặt và Chạy ứng dụng

1.  **Mở Terminal** (CMD, PowerShell hoặc Terminal trong VS Code) tại thư mục gốc của dự án.
2.  **Cài đặt thư viện**: Chạy lệnh sau và đợi đến khi hoàn tất:
    ```bash
    npm install
    ```
3.  **Chạy dự án ở chế độ phát triển (Dev mode)**:
    ```bash
    npm run dev
    ```
4.  **Truy cập ứng dụng**: Sau khi lệnh chạy thành công, mở trình duyệt và truy cập địa chỉ:
    `http://localhost:3000`

---

## 5. Lưu ý quan trọng

*   **Lỗi "vite not found"**: Có nghĩa là bước `npm install` chưa chạy thành công hoặc bị gián đoạn. Hãy thử chạy lại.
*   **Lỗi kết nối Database**: Kiểm tra xem MySQL đã được "Start" chưa (trong XAMPP Control Panel) và thông tin `DB_USER`/`DB_PASSWORD` trong file `.env` đã khớp với máy của bạn chưa.
*   **Tài khoản đăng nhập mẫu**: Sau khi import `seed_data.sql`, bạn có thể thử đăng nhập bằng các tài khoản có sẵn trong bảng `users`.

Chúc bạn cài đặt thành công! Nếu có vấn đề gì, hãy kiểm tra lại file Log hoặc Terminal để biết lỗi cụ thể.
