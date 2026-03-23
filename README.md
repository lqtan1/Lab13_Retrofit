# Lab13_Retrofit

Dự án Android này minh họa việc sử dụng thư viện Retrofit để thực hiện các yêu cầu mạng (API calls).

## Các tệp chính

*   `ApiService.java`: Định nghĩa các giao diện API để tương tác với backend.
*   `RetrofitClient.java`: Thiết lập và cấu hình đối tượng Retrofit.
*   `Post.java`: Lớp mô hình (model) cho dữ liệu được truyền tải (ví dụ: một bài đăng).
*   `PostAdapter.java`: Adapter để hiển thị danh sách các `Post` trong `RecyclerView`.
*   `MainActivity.java`: Activity chính quản lý việc gọi API và hiển thị dữ liệu.

## Các bước thực hiện (Dựa trên các tệp đã chỉnh sửa)

1.  Cấu hình RetrofitClient và ApiService.
2.  Định nghĩa mô hình dữ liệu `Post`.
3.  Trong `MainActivity`, thực hiện gọi API để lấy danh sách bài đăng.
4.  Sử dụng `PostAdapter` để hiển thị dữ liệu nhận được trong giao diện người dùng (có thể là `RecyclerView`).