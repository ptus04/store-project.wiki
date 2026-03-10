# Danh sách Chức năng — Website Bán Thời Trang Trực Tuyến

## I. Guest (Khách hàng vãng lai)

| Mã      | Chức năng                        | Ghi chú                                                                                     |
|---------|----------------------------------|---------------------------------------------------------------------------------------------|
| G-01    | Xem trang chủ                    | Hiển thị sản phẩm nổi bật, sản phẩm mới                                                     |
| G-03    | Tìm kiếm sản phẩm                | Hiển thị danh sách sản phẩm có phân trang                                                   |
| G-03.01 | Xem danh sách sản phẩm           | Khi tìm kiếm không có nội dung thì hiển thị toàn bộ danh sách sản phẩm                      |
| G-03.02 | Tìm kiếm sản phẩm theo tên       |                                                                                             |
| G-03.03 | Tìm kiếm sản phẩm theo giá       |                                                                                             |
| G-03.04 | Lọc sản phẩm theo danh mục       | Lọc theo danh mục từ sidebar/navbar                                                         |
| G-03.05 | Sắp xếp sản phẩm                 | Sắp xếp danh sách sản phẩm theo tên, theo giá, mới nhất                                     |
| G-04    | Xem chi tiết sản phẩm            | Hiển thị thông tin kèm hình ảnh sản phẩm, số điểm đánh giá, đánh giá nổi bật                |
| G-05    | Xem đánh giá sản phẩm            | Hiển thị tất cả đánh giá về sản phẩm cụ thể, có thể lọc và sắp xếp theo số điểm             |
| G-06    | Quản lý giỏ hàng                 |                                                                                             |
| G-06.01 | Thêm sản phẩm vào giỏ hàng       | Phải chọn size trước khi thêm                                                               |
| G-06.02 | Xem giỏ hàng                     | Hiện số lượng trên biểu tượng giỏ hàng, cập nhật lại số lượng khi có thay đổi               |
| G-06.03 | Cập nhật số lượng trong giỏ hàng |                                                                                             |
| G-06.04 | Xóa sản phẩm khỏi giỏ hàng       |                                                                                             |
| G-10    | Đăng ký tài khoản                | Gửi email xác thực sau khi đăng ký thành công, chỉ hỏi email và mật khẩu                    |
| G-11    | Quên mật khẩu                    | Gửi email đặt lại mật khẩu, người dùng click vào link hoặc nhập OTP để đặt lại mật khẩu mới |

## II. Customer (Khách hàng đã đăng nhập)

*Kế thừa toàn bộ chức năng của Guest.*

| Mã      | Chức năng                             | Ghi chú                                              |
|---------|---------------------------------------|------------------------------------------------------|
| C-01    | Đăng nhập                             | Sử dụng email để đăng nhập                           |
| C-02    | Đăng xuất                             |                                                      |
| C-03    | Checkout (Đặt hàng)                   |                                                      |
| C-03.01 | Áp dụng mã giảm giá                   | Thực hiện trong luồng Checkout                       |
| C-03.02 | Thanh toán trực tuyến                 |                                                      |
| C-06    | Nhận email xác nhận đơn hàng          | Tự động sau khi thanh toán thành công                |
| C-07    | Xem lịch sử đơn hàng                  |                                                      |
| C-08    | Xem chi tiết đơn hàng                 |                                                      |
| C-09    | Hủy đơn hàng                          | Chỉ được hủy khi đơn chưa được xử lý                 |
| C-10    | Yêu cầu hoàn trả                      | Chỉ được yêu cầu khi đơn đã giao thành công          |
| C-11    | Xem trạng thái yêu cầu hoàn trả       |                                                      |
| C-12    | Xem thông tin cá nhân                 |                                                      |
| C-13    | Cập nhật thông tin cá nhân            |                                                      |
| C-14    | Đổi mật khẩu                          |                                                      |
| C-15    | Xem danh sách địa chỉ giao hàng       |                                                      |
| C-16    | Thêm địa chỉ giao hàng                |                                                      |
| C-17    | Cập nhật địa chỉ giao hàng            |                                                      |
| C-18    | Xóa địa chỉ giao hàng                 |                                                      |
| C-19    | Xem danh sách sản phẩm yêu thích      |                                                      |
| C-20    | Thêm sản phẩm vào danh sách yêu thích |                                                      |
| C-21    | Xóa sản phẩm khỏi danh sách yêu thích |                                                      |
| C-22    | Viết đánh giá sản phẩm                | Chỉ được đánh giá sản phẩm đã mua và đã nhận hàng    |
| C-23    | Chat tư vấn realtime                  |                                                      |
| C-24    | Nhận thông báo realtime               | Thông báo cập nhật trạng thái đơn hàng, tin nhắn mới |

## III. Employee (Nhân viên bán hàng)

| Mã   | Chức năng                      | Ghi chú |
|------|--------------------------------|---------|
| E-01 | Đăng nhập Admin Panel          |         |
| E-02 | Đăng xuất Admin Panel          |         |
| E-03 | Xem profile cá nhân            |         |
| E-04 | Cập nhật profile cá nhân       |         |
| E-05 | Đổi mật khẩu                   |         |
| E-06 | Xem danh sách đơn hàng         |         |
| E-07 | Xem chi tiết đơn hàng          |         |
| E-08 | Cập nhật trạng thái đơn hàng   |         |
| E-09 | Xem danh sách yêu cầu hoàn trả |         |
| E-10 | Xem chi tiết yêu cầu hoàn trả  |         |
| E-11 | Duyệt yêu cầu hoàn trả         |         |
| E-12 | Từ chối yêu cầu hoàn trả       |         |
| E-13 | Nhận thông báo đơn hàng mới    |         |
| E-14 | Chat tư vấn khách hàng         |         |

## IV. Admin (Quản trị viên)

*Kế thừa toàn bộ chức năng của Employee.*

### 4.1. Quản lý sản phẩm

| Mã   | Chức năng                      | Ghi chú                                               |
|------|--------------------------------|-------------------------------------------------------|
| A-01 | Xem danh sách sản phẩm         |                                                       |
| A-02 | Xem chi tiết sản phẩm          |                                                       |
| A-03 | Thêm sản phẩm mới              |                                                       |
| A-04 | Cập nhật sản phẩm              |                                                       |
| A-05 | Ẩn sản phẩm (xóa mềm)          | Sản phẩm đã có trong đơn hàng cũ vẫn được giữ nguyên  |
| A-06 | Thêm hình ảnh sản phẩm         | Lưu trữ trên Azure Blob Storage                       |
| A-07 | Xóa hình ảnh sản phẩm          |                                                       |
| A-08 | Xem danh sách danh mục         |                                                       |
| A-09 | Thêm danh mục sản phẩm         |                                                       |
| A-10 | Cập nhật danh mục sản phẩm     |                                                       |
| A-11 | Ẩn danh mục sản phẩm (xóa mềm) | Danh mục đang có sản phẩm vẫn có thể bị ẩn            |
| A-12 | Xem danh sách size sản phẩm    |                                                       |
| A-13 | Thêm size sản phẩm             |                                                       |
| A-14 | Vô hiệu hóa size sản phẩm      | Không thể vô hiệu hóa nếu size đang có hàng trong kho |

### 4.2. Quản lý tài khoản nhân viên / admin

| Mã   | Chức năng                     | Ghi chú                                      |
|------|-------------------------------|----------------------------------------------|
| A-15 | Xem danh sách tài khoản       |                                              |
| A-16 | Xem chi tiết tài khoản        |                                              |
| A-17 | Tạo tài khoản nhân viên/admin |                                              |
| A-18 | Cập nhật tài khoản            |                                              |
| A-19 | Khôi phục mật khẩu            | Admin tự đặt lại mật khẩu cho nhân viên      |
| A-20 | Vô hiệu hóa tài khoản         | Tài khoản bị vô hiệu hóa không thể đăng nhập |

### 4.3. Quản lý khách hàng

| Mã   | Chức năng                | Ghi chú |
|------|--------------------------|---------|
| A-21 | Xem danh sách khách hàng |         |
| A-22 | Xem chi tiết khách hàng  |         |

### 4.4. Quản lý đơn hàng

| Mã   | Chức năng                    | Ghi chú                                   |
|------|------------------------------|-------------------------------------------|
| A-23 | Xem danh sách đơn hàng       |                                           |
| A-24 | Xem chi tiết đơn hàng        |                                           |
| A-25 | Cập nhật trạng thái đơn hàng |                                           |
| A-26 | Ẩn đơn hàng đã hủy (xóa mềm) | Khách vẫn xem được trong lịch sử đơn hàng |

### 4.5. Quản lý cá nhân

| Mã   | Chức năng              | Ghi chú |
|------|------------------------|---------|
| A-27 | Xem profile admin      |         |
| A-28 | Cập nhật profile admin |         |

### 4.6. Thống kê & Marketing

| Mã   | Chức năng                 | Ghi chú                                               |
|------|---------------------------|-------------------------------------------------------|
| A-29 | Dashboard thống kê        |                                                       |
| A-30 | Xem danh sách mã giảm giá |                                                       |
| A-31 | Thêm mã giảm giá          |                                                       |
| A-32 | Cập nhật mã giảm giá      |                                                       |
| A-33 | Xóa mã giảm giá           | Xóa vĩnh viễn; đơn hàng đã áp dụng không bị ảnh hưởng |

## V. Hệ thống

| Mã   | Chức năng                    | Ghi chú                                              |
|------|------------------------------|------------------------------------------------------|
| S-01 | Xác thực JWT                 |                                                      |
| S-02 | Quản lý session qua Redis    |                                                      |
| S-03 | Caching dữ liệu Redis        |                                                      |
| S-04 | Rate Limiting (Server)       |                                                      |
| S-05 | Rate Limiter (Client)        |                                                      |
| S-06 | Gửi email qua Gmail SMTP     | Dùng cho G-07, G-08, C-06                            |
| S-07 | Retry & Circuit Breaker      |                                                      |
| S-08 | WebSocket (Chat + Thông báo) | Dùng cho C-23, C-24, E-13, E-14                      |
| S-09 | Lưu trữ Azure Blob Storage   | Dùng cho A-06                                        |
| S-10 | Tính phí vận chuyển          |                                                      |
| S-11 | Sử dụng transaction          | Các thao tác ghi quan trọng phải sử dụng transaction |
