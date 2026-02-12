# C4 Model — Phone Store Project

> **Phiên bản:** 1.1
>
> **Ngày cập nhật:** 13/02/2026
>
> **Kiến trúc:** N-layered architecture

## 1. System Context Diagram

```mermaid
C4Context
    title Phone Store Project - System Context Diagram

    Person(guest, "Guest", "Khách vãng lai")
    Person(customer, "Customer", "Khách hàng đã đăng ký")
    Person(employee, "Employee", "Nhân viên bán hàng")
    Person(admin, "Admin", "Quản trị viên / Quản lý cửa hàng")

    System(storeSystem, "Phone Store System", "Hệ thống E-commerce Bán điện thoại")

    System_Ext(sepay, "SePay Payment Gateway", "Cổng thanh toán")
    System_Ext(gmail, "Gmail SMTP Service", "Dịch vụ email")
    System_Ext(azure, "Azure Managed Services", "CSDL, Object storage, Cache")

    Rel(guest, storeSystem, "Xem sản phẩm")
    Rel(customer, storeSystem, "Đặt hàng, chat")
    Rel(employee, storeSystem, "Xử lý đơn hàng, chat tư vấn")
    Rel(admin, storeSystem, "Quản lý sản phẩm")

    Rel(storeSystem, azure, "Đọc/ghi dữ liệu")
    Rel(storeSystem, gmail, "Gửi email")
    Rel(gmail, customer, "Gửi email")
    BiRel(sepay, storeSystem, "Yêu cầu thanh toán")
    Rel(customer, sepay, "Thanh toán")


    UpdateRelStyle(guest, storeSystem, $offsetX="-75")
    UpdateRelStyle(customer, storeSystem, $offsetX="-50")
    UpdateRelStyle(employee, storeSystem, $offsetX="-50")
    UpdateRelStyle(admin, storeSystem, $offsetX="-50", $offsetY="10")
    UpdateRelStyle(storeSystem, azure, $offsetX="-40")
    UpdateRelStyle(storeSystem, gmail, $offsetX="0")
    UpdateRelStyle(gmail, customer, $offsetX="-125", $offsetY="125")
    UpdateRelStyle(sepay, storeSystem, $offsetX="-50", $offsetY="25")
    UpdateRelStyle(customer, sepay, $offsetX="-100", $offsetY="-30")

    UpdateLayoutConfig($c4ShapeInRow="3")
```

## 2. Container Diagram

```mermaid
C4Container
    title Phone Store Project - Container Diagram

    Person(guest, "Guest", "Khách vãng lai")
    Person(customer, "Customer", "Khách hàng đã đăng ký")
    Person(employee, "Employee", "Nhân viên bán hàng")
    Person(admin, "Admin", "Quản trị viên / Quản lý cửa hàng")

    System_Boundary(storeSystem, "Phone Store System") {
        Container(reactSPA, "Store Web (SPA)", "React and TypeScript", "Giao diện khách hàng")
        Container(springAPI, "Store Server", "Spring Boot with Thymeleaf", "Giao diện Quản lý / Nhân viên và REST API Server cho SPA")
    }

    System_Ext(sepay, "SePay Payment Gateway", "Cổng thanh toán")
    System_Ext(gmail, "Gmail SMTP Service", "Dịch vụ email")

    System_Boundary(azure, "Azure Managed Services") {
        ContainerDb_Ext(azureMySQL, "SQL Database", "Azure Database for MySQL", "Cơ sở dữ liệu")
        ContainerDb_Ext(azureBlob, "Object storage", "Azure Blob Storage", "Lưu trữ hình ảnh, video")
        ContainerDb_Ext(azureRedis, "Shared Storage", "Azure Cache for Redis", "Lưu trữ Cache / Session")
    }

    Rel(guest, reactSPA, "Xem sản phẩm", "HTTPS")
    Rel(customer, reactSPA, "Đặt hàng, chat", "HTTPS / WSS")
    Rel(employee, springAPI, "Xử lý đơn hàng, chat tư vấn", "HTTPS / WSS")
    Rel(admin, springAPI, "Quản lý sản phẩm", "HTTPS / WSS")

    BiRel(reactSPA, springAPI, "Gọi REST API + WebSocket", "HTTPS / WSS")
    Rel(springAPI, azureRedis, "Session, cache, JWT blacklist", "TLS")
    Rel(springAPI, azureMySQL, "CRUD dữ liệu", "JDBC / TLS")
    Rel(springAPI, azureBlob, "Upload/download ảnh", "Azure SDK / HTTPS")
    Rel(springAPI, gmail, "Gửi email xác nhận", "SMTP / TLS")
    Rel(gmail, customer, "Gửi email xác nhận", "SMTP / TLS")
    BiRel(sepay, springAPI, "Yêu cầu thanh toán", "HTTPS POST")
    Rel(customer, sepay, "Thanh toán", "HTTPS / TLS")

    UpdateRelStyle(guest, reactSPA, $offsetX="-50", $offsetY="-150")
    UpdateRelStyle(customer, reactSPA, $offsetX="50", $offsetY="-150")
    UpdateRelStyle(employee, springAPI, $offsetX="-25", $offsetY="-150")
    UpdateRelStyle(admin, springAPI, $offsetX="100", $offsetY="-150")
    
    UpdateRelStyle(reactSPA, springAPI, $offsetX="-75", $offsetY="-50")
    UpdateRelStyle(springAPI, azureRedis, $offsetX="-200", $offsetY="175")
    UpdateRelStyle(springAPI, azureMySQL, $offsetX="-125", $offsetY="85")
    UpdateRelStyle(springAPI, azureBlob, $offsetX="-75", $offsetY="60")
    UpdateRelStyle(springAPI, gmail, $offsetX="-50", $offsetY="-50")
    UpdateRelStyle(sepay, springAPI, $offsetX="-150", $offsetY="-50")
    UpdateRelStyle(customer, sepay, $offsetX="-25", $offsetY="-3")


    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```