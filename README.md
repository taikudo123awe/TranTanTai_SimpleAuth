# Ví dụ về Basic Authentication với Node.js và Express

Đây là một dự án đơn giản để minh họa cách triển khai **HTTP Basic Authentication** (xác thực cơ bản) từ đầu bằng Node.js và framework Express. Máy chủ sẽ tạo ra các route công khai ai cũng có thể truy cập và một route được bảo vệ yêu cầu tên người dùng và mật khẩu.

## Tính năng

-   Triển khai middleware `Basic Authentication` tùy chỉnh.
-   Cung cấp route được bảo vệ (`/secure`) yêu cầu đăng nhập.
-   Cung cấp các route công khai (`/` và `/public`) không yêu cầu đăng nhập.
-   Sử dụng framework Express.js gọn nhẹ.

## Yêu cầu

-   [Node.js](https://nodejs.org/) (khuyến nghị phiên bản LTS)
-   npm (thường đi kèm với Node.js)

## Cài đặt và Khởi chạy

1.  **Lưu mã nguồn:**
    Lưu đoạn code trên vào một file tên là `basic_auth.js`.

2.  **Mở Terminal hoặc Command Prompt:**
    Di chuyển đến thư mục chứa file `basic_auth.js` của bạn.

3.  **Cài đặt các dependency:**
    Chạy lệnh sau để cài đặt:
    ```bash
    npm install
    ```

4.  **Khởi động máy chủ:**
    ```bash
    node basic_auth.js
    ```
    Sau khi chạy thành công, bạn sẽ thấy thông báo: `Server running on http://localhost:3000`.

## Cách sử dụng

Sau khi máy chủ đã chạy, bạn có thể truy cập các endpoint sau:

### Route công khai

Bạn có thể mở các URL này trực tiếp trên trình duyệt hoặc dùng các công cụ như `curl`.

-   `GET http://localhost:3000/`
-   `GET http://localhost:3000/public`

### Route được bảo vệ

Khi truy cập `GET http://localhost:3000/secure`, trình duyệt sẽ hiển thị một hộp thoại yêu cầu đăng nhập.

-   **Username:** `admin`
-   **Password:** `12345`

**Sử dụng với cURL:**

Bạn có thể dùng `curl` với cờ `-u` để cung cấp thông tin đăng nhập:

```bash
# Yêu cầu thành công
curl -u "admin:12345" http://localhost:3000/secure
# Output: You have accessed a protected resource 🎉

# Yêu cầu thất bại (sai mật khẩu)
curl -u "admin:wrongpassword" http://localhost:3000/secure
# Output: Access denied.


# Ví dụ về Xác thực bằng Cookie với Node.js, Express, và MongoDB

Đây là một dự án minh họa cách xây dựng một hệ thống xác thực người dùng đơn giản dựa trên cookie. Khi người dùng đăng nhập thành công, một session sẽ được tạo và lưu trong MongoDB, đồng thời một `httpOnly` cookie sẽ được gửi về trình duyệt (hoặc client) để xác thực cho các yêu cầu tiếp theo.

## Luồng hoạt động

1.  **`/login`**: Người dùng gửi `username` và `password`. Nếu hợp lệ, server tạo một token ngẫu nhiên, lưu vào collection `cookies` trong MongoDB và gửi token đó về client dưới dạng một `httpOnly` cookie.
2.  **`/profile`**: Đây là route được bảo vệ. Server kiểm tra sự tồn tại của cookie, tìm token tương ứng trong database. Nếu token hợp lệ và chưa hết hạn, người dùng được phép truy cập.
3.  **`/logout`**: Server tìm và xóa session trong database dựa trên cookie nhận được, đồng thời xóa cookie ở phía client.

## Tính năng

-   Đăng nhập và tạo session an toàn.
-   Lưu trữ session trong MongoDB với thời gian tự hết hạn.
-   Sử dụng `httpOnly` cookie để tăng cường bảo mật, chống lại các cuộc tấn công XSS.
-   Route được bảo vệ để kiểm tra trạng thái đăng nhập của người dùng.
-   Chức năng đăng xuất và hủy session.

## Yêu cầu

-   [Node.js](https://nodejs.org/) (phiên bản LTS)
-   npm (đi kèm với Node.js)
-   [MongoDB](https://www.mongodb.com/try/download/community) phải được cài đặt và đang chạy trên máy của bạn.

## Cài đặt và Khởi chạy

1.  **Lưu mã nguồn:**
    Lưu đoạn code trên vào một file tên là `cookie_auth.js`.

2.  **Mở Terminal hoặc Command Prompt:**
    Di chuyển đến thư mục chứa file `cookie_auth.js`.

3.  **Cài đặt các dependency:**
    Chạy lệnh sau để cài đặt `express`, `mongoose`, và `cookie-parser`:
    ```bash
    npm install
    ```

4.  **Chắc chắn rằng MongoDB đang chạy:**
    Mở một terminal khác và khởi động dịch vụ MongoDB nếu nó chưa chạy.

5.  **Khởi động máy chủ:**
    ```bash
    node server.js
    ```
    Bạn sẽ thấy thông báo:
    ```
    MongoDB connected
    Server running on http://localhost:3001
    ```

---

## Hướng dẫn Test API bằng Postman

Postman là một công cụ tuyệt vời để kiểm tra các API như thế này, đặc biệt là vì nó có thể tự động quản lý cookie giống như một trình duyệt.

### Bước 1: Test chức năng Đăng nhập (`POST /login`)

1.  Mở Postman và tạo một request mới.
2.  Chọn phương thức là **POST**.
3.  Nhập URL: `http://localhost:3001/login`.
4.  Chuyển sang tab **Body**.
5.  Chọn **raw** và định dạng là **JSON**.
6.  Nhập thông tin đăng nhập vào phần body:
    ```json
    {
        "username": "admin",
        "password": "12345"
    }
    ```
7.  Nhấn nút **Send**.

**Kết quả mong đợi:**
-   Bạn sẽ nhận được Response Body là `Logged in!`.
-   **Quan trọng:** Nhấp vào tab **Cookies** ngay dưới phần Response. Bạn sẽ thấy Postman đã tự động lưu một cookie tên là `auth_cookie_token`. Đây chính là session của bạn.

![Postman Login Request](https://i.imgur.com/83p58B2.png)

### Bước 2: Test Route được bảo vệ (`GET /profile`)

1.  Tạo một request mới.
2.  Chọn phương thức là **GET**.
3.  Nhập URL: `http://localhost:3001/profile`.
4.  **Không cần làm gì thêm.** Postman sẽ tự động đính kèm cookie `auth_cookie_token` mà nó nhận được từ request `/login` trước đó.
5.  Nhấn nút **Send**.

**Kết quả mong đợi:**
-   Bạn sẽ nhận được Response Body: `Welcome user 1, your cookie is valid.`. Điều này chứng tỏ bạn đã được xác thực thành công.

**Thử nghiệm trường hợp thất bại:** Nếu bạn bỏ qua Bước 1 (chưa đăng nhập) và thực hiện ngay Bước 2, bạn sẽ nhận được lỗi `401 Unauthorized` với nội dung `No cookie found`.

### Bước 3: Test chức năng Đăng xuất (`POST /logout`)

1.  Tạo một request mới.
2.  Chọn phương thức là **POST**.
3.  Nhập URL: `http://localhost:3001/logout`.
4.  Nhấn nút **Send**. Postman vẫn sẽ tự động gửi cookie hiện có.

**Kết quả mong đợi:**
-   Response Body sẽ là `Logged out.`.
-   Kiểm tra lại tab **Cookies** trong phần Response, bạn sẽ thấy cookie `auth_cookie_token` đã bị xóa hoặc hết hạn.

**Xác minh lại:**
-   Sau khi đã logout, hãy thử gọi lại API `GET /profile` (Bước 2). Lần này, bạn sẽ nhận được lỗi `401 Unauthorized` vì session của bạn đã bị hủy.

## Tổng kết các API Endpoints

| Phương thức | Endpoint | Mô tả | Body (nếu có) |
| :--- | :--- | :--- | :--- |
| **POST** | `/login` | Đăng nhập và tạo một session cookie. | `{ "username": "...", "password": "..." }` |
| **GET** | `/profile` | Truy cập tài nguyên được bảo vệ (yêu cầu cookie hợp lệ). | (Không có) |
| **POST** | `/logout` | Đăng xuất, xóa session và cookie. | (Không có) |