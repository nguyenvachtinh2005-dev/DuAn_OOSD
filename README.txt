DỰ ÁN OOSD - QUẢN LÝ CỬA HÀNG SÁCH TRỰC TUYẾN
MÔ TẢ CƠ SỞ DỮ LIỆU MYSQL
Tên database: QLCH_Sach

1. MỤC TIÊU VÀ PHẠM VI
Website bán sách giáo khoa, sách tham khảo và tiểu thuyết.
Hai tác nhân: ADMIN quản lý cửa hàng và xử lý đơn online; CUSTOMER tự
tìm sách, thêm vào giỏ, đặt hàng, xác nhận giao dịch và thanh toán trực tuyến.
Không bán tại quầy. Thanh toán online mô phỏng, chưa tích hợp cổng thật.
Công nghệ: Java, Spring Boot, Salespoint Framework, MySQL (đề xuất MySQL 8.0.16+).

2. CÁCH KHỞI TẠO
- Mở MySQL Workbench, kết nối máy chủ, chọn File > Open SQL Script.
- Mở QLCH_Sach.sql, chạy toàn bộ câu lệnh trên database mới.
- Refresh Schemas, chọn QLCH_Sach, xem Tables; script tạo 9 bảng nghiệp vụ riêng.
- Script không DROP database hoặc xóa dữ liệu. IF NOT EXISTS không sửa schema cũ.
- Khi chạy dự án Java lần đầu, Hibernate/Salespoint tạo những bảng nội bộ còn thiếu.
- Không tự tạo bảng UserAccount, Product, Order, OrderLine hoặc Inventory của
  Salespoint theo tên/kiểu cột giả định. Không nạp trực tiếp mật khẩu qua SQL.

3. DANH SÁCH BẢNG DO NHÓM XÂY DỰNG (9 BẢNG)
authors: tác giả, tên, tiểu sử.
publishers: nhà xuất bản, tên, địa chỉ, liên hệ.
categories: thể loại chính; đã thêm ba thể loại mẫu.
book_details: thuộc tính riêng của sách, mã sách, ISBN, nhà xuất bản, thể loại,
  mô tả, ảnh, năm xuất bản, trạng thái ACTIVE/INACTIVE.
  product_id là khóa chính, tham chiếu logic đến ProductIdentifier của Salespoint.
book_authors: bảng nối sách và tác giả; một sách có nhiều tác giả.
user_profiles: thông tin liên hệ bổ sung của Admin/Customer, không lưu lại mật khẩu,
  email, tên đăng nhập hoặc role vốn do Salespoint quản lý.
stock_receipts: nhật ký nhập sách; số lượng dương, thời gian, Admin nhập.
online_order_details: thông tin nhận sách lúc xác nhận, mã chống xác nhận trùng,
  thời điểm xác nhận, bắt đầu xử lý, hoàn tất; không sao chép trạng thái Order.
payment_attempts: lịch sử từng lần thử thanh toán online mô phỏng, mã giao dịch,
  số tiền VND, phương thức, trạng thái PENDING/SUCCESS/FAILED và thời điểm.
  Cột generated successful_order_id + UNIQUE đảm bảo một đơn tối đa một SUCCESS.

Database
-- OOSD - Quan ly cua hang sach truc tuyen
-- MySQL 8.0.16+ / InnoDB.
-- Tao database va 9 bang nghiep vu rieng. KHONG tu tao bang noi bo Salespoint.
-- Chay tren database moi. Khong DROP hay xoa du lieu hien co.
CREATE DATABASE IF NOT EXISTS `QLCH_Sach`
    CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE `QLCH_Sach`;

CREATE TABLE IF NOT EXISTS authors (
    id BIGINT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    biography TEXT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    INDEX idx_authors_name (name)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS publishers (
    id BIGINT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    address VARCHAR(255) NULL,
    phone VARCHAR(20) NULL,
    email VARCHAR(255) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    INDEX idx_publishers_name (name)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS categories (
    id BIGINT NOT NULL AUTO_INCREMENT,
    name VARCHAR(150) NOT NULL,
    description TEXT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    UNIQUE KEY uk_categories_name (name)
) ENGINE=InnoDB;

-- product_id la ma ProductIdentifier cua Salespoint (chuoi do API tao).
-- Ten, gia, don vi tinh va ton kho KHONG luu trung o day.
CREATE TABLE IF NOT EXISTS book_details (
    product_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    book_code VARCHAR(50) NOT NULL,
    isbn VARCHAR(13) NULL,
    publisher_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    description TEXT NULL,
    image_url VARCHAR(500) NULL,
    publication_year SMALLINT UNSIGNED NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (product_id),
    UNIQUE KEY uk_book_code (book_code),
    UNIQUE KEY uk_book_isbn (isbn),
    INDEX idx_book_publisher (publisher_id),
    INDEX idx_book_category_status (category_id, status),
    CONSTRAINT fk_book_publisher FOREIGN KEY (publisher_id)
        REFERENCES publishers (id) ON DELETE RESTRICT,
    CONSTRAINT fk_book_category FOREIGN KEY (category_id)
        REFERENCES categories (id) ON DELETE RESTRICT,
    CONSTRAINT chk_book_status CHECK (status IN ('ACTIVE', 'INACTIVE')),
    CONSTRAINT chk_isbn_length CHECK (isbn IS NULL OR CHAR_LENGTH(isbn) IN (10, 13))
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS book_authors (
    book_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    author_id BIGINT NOT NULL,
    PRIMARY KEY (book_id, author_id),
    INDEX idx_book_authors_author (author_id),
    CONSTRAINT fk_book_authors_book FOREIGN KEY (book_id)
        REFERENCES book_details (product_id) ON DELETE RESTRICT,
    CONSTRAINT fk_book_authors_author FOREIGN KEY (author_id)
        REFERENCES authors (id) ON DELETE RESTRICT
) ENGINE=InnoDB;

-- user_account_id tham chieu logic den UserAccount cua Salespoint.
CREATE TABLE IF NOT EXISTS user_profiles (
    id BIGINT NOT NULL AUTO_INCREMENT,
    user_account_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    phone VARCHAR(20) NULL,
    address VARCHAR(500) NULL,
    avatar_url VARCHAR(500) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    updated_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6)
        ON UPDATE CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    UNIQUE KEY uk_profile_user (user_account_id)
) ENGINE=InnoDB;

CREATE TABLE IF NOT EXISTS stock_receipts (
    id BIGINT NOT NULL AUTO_INCREMENT,
    book_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    admin_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    quantity INT NOT NULL,
    note TEXT NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    PRIMARY KEY (id),
    INDEX idx_stock_book_date (book_id, created_at),
    INDEX idx_stock_admin (admin_id),
    CONSTRAINT fk_receipt_book FOREIGN KEY (book_id)
        REFERENCES book_details (product_id) ON DELETE RESTRICT,
    CONSTRAINT chk_receipt_quantity CHECK (quantity > 0)
) ENGINE=InnoDB;
-- order_id la OrderIdentifier cua Salespoint; khong luu trung OrderStatus.
CREATE TABLE IF NOT EXISTS online_order_details (
    id BIGINT NOT NULL AUTO_INCREMENT,
    order_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    recipient_name VARCHAR(255) NOT NULL,
    recipient_phone VARCHAR(20) NOT NULL,
    delivery_address VARCHAR(500) NULL,
    checkout_token VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    note TEXT NULL,
    confirmed_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    processing_started_at DATETIME(6) NULL,
    completed_at DATETIME(6) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_online_order (order_id),
    UNIQUE KEY uk_checkout_token (checkout_token),
    CONSTRAINT chk_order_processing_time CHECK (
        completed_at IS NULL OR
        (processing_started_at IS NOT NULL AND completed_at >= processing_started_at)
    )
) ENGINE=InnoDB;
-- Moi lan thu thanh toan la mot dong. Chi mot dong SUCCESS cho moi don.
CREATE TABLE IF NOT EXISTS payment_attempts (
    id BIGINT NOT NULL AUTO_INCREMENT,
    order_id VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    transaction_code VARCHAR(100) COLLATE utf8mb4_bin NOT NULL,
    amount DECIMAL(19,2) NOT NULL,
    payment_method VARCHAR(30) NOT NULL DEFAULT 'SIMULATED_ONLINE',
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    failure_reason VARCHAR(255) NULL,
    created_at DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
    processed_at DATETIME(6) NULL,
    successful_order_id VARCHAR(100) COLLATE utf8mb4_bin
        GENERATED ALWAYS AS (CASE WHEN status = 'SUCCESS' THEN order_id ELSE NULL END) STORED,
    PRIMARY KEY (id),
    UNIQUE KEY uk_transaction_code (transaction_code),
    UNIQUE KEY uk_one_success_per_order (successful_order_id),
    INDEX idx_payment_order_date (order_id, created_at),
    INDEX idx_payment_status_date (status, processed_at),
    CONSTRAINT fk_payment_online_order FOREIGN KEY (order_id)
        REFERENCES online_order_details (order_id) ON DELETE RESTRICT,
    CONSTRAINT chk_payment_amount CHECK (amount > 0 AND amount = TRUNCATE(amount, 0)),
    CONSTRAINT chk_payment_status CHECK (status IN ('PENDING', 'SUCCESS', 'FAILED')),
    CONSTRAINT chk_payment_processed CHECK (
        (status = 'PENDING' AND processed_at IS NULL) OR
        (status IN ('SUCCESS', 'FAILED') AND processed_at IS NOT NULL)
    )
) ENGINE=InnoDB;

-- Danh muc mau theo de tai 02 (khong tao user, product, order gia).
INSERT INTO categories (name, description) VALUES
    ('Sách giáo khoa', 'Sách phục vụ chương trình học'),
    ('Sách tham khảo', 'Sách bổ trợ kiến thức'),
    ('Tiểu thuyết', 'Tác phẩm văn học')
ON DUPLICATE KEY UPDATE name = categories.name;

SHOW TABLES;

4. DỮ LIỆU TẬN DỤNG SALESPOINT
UserAccount, Role, UserAccountManagement: tài khoản, mật khẩu băm, quyền, trạng thái.
Product, Catalog: mã sản phẩm, tên sách, giá bán (MonetaryAmount, VND), Metric.UNIT.
UniqueInventory / UniqueInventoryItem: số lượng thực tế theo từng Product, một kho.
Cart / CartItem: giỏ hàng quản lý theo phiên; chưa tạo bảng lưu giỏ lâu dài.
Order / OrderLine / OrderManagement: đơn hàng, dòng hàng, chủ đơn, giá lúc mua.
PaymentMethod: biểu diễn phương thức; thao tác thanh toán mô phỏng do nhóm viết.
Accountancy nếu dùng: ghi nhận kế toán; không dùng hai nguồn để cộng doanh thu trùng.

5. ÁNH XẠ JAVA/JPA VÀ QUAN HỆ
Các tên bảng/column trong script là hợp đồng schema cho Entity riêng của nhóm.
Tên bảng/cột vật lý của Salespoint phụ thuộc phiên bản và ánh xạ thực tế.

Điều chỉnh thiết kế Book so với bản mô tả trước:
Có thể giữ lớp Book extends Product như kiểu sản phẩm sách, nhưng các thuộc tính
ISBN, mã sách, thể loại, NXB, tác giả, trạng thái được lưu riêng ở BookDetails
(composition), tránh đoán chiến lược kế thừa hoặc cấu trúc bảng Product.
Không khai báo bộ thuộc tính này lần thứ hai trong Book. Tên, giá và mã Product
vẫn do Salespoint quản lý; không lưu lại tên, giá hay số lượng kho trong book_details.

Các ID product_id, user_account_id, admin_id, order_id là VARCHAR(100) có so sánh
nhị phân, lưu biểu diễn chuỗi chuẩn do API Salespoint cung cấp. Không tự sinh các
ID framework hay giả định kiểu/BIGINT của khóa trong bảng framework.
Khi triển khai, kiểm thử round-trip identifier.toString() và Identifier.of(value)
cho ProductIdentifier, UserAccountIdentifier, OrderIdentifier của phiên bản chọn.
Entity riêng dùng String length=100 cho các cột tham chiếu này; Map theo @Table /
@Column đúng tên SQL; khóa bảng book_details là String; các khóa BIGINT sinh IDENTITY.
Dùng @ManyToOne / @JoinColumn cho các FK giữa bảng riêng.
payment_attempts.successful_order_id là cột generated do SQL quản lý:
không ghi cột này từ Java (có thể không ánh xạ hoặc chỉ đọc).
Các mốc thời gian ánh xạ LocalDateTime hoặc kiểu thời gian phù hợp; thống nhất timezone.

Quan hệ 1-N: publisher -> book_details; category -> book_details;
  book_details -> stock_receipts; online_order_details -> payment_attempts.
Quan hệ N-N: book_details <-> author qua book_authors.
Quan hệ 1-1 logic: Product -> book_details; Product -> UniqueInventoryItem;
  UserAccount -> user_profiles (tùy chọn); Order -> online_order_details.
Quan hệ 1-N logic: UserAccount -> Order; Order -> OrderLine;
  Admin UserAccount -> stock_receipts.

FK giữa các bảng riêng đã được khai báo. FK tới bảng nội bộ Salespoint chưa khai
báo vì chưa kiểm chứng schema vật lý; Service phải kiểm tra ID tồn tại và quyền
trước khi lưu, tạo cùng transaction và không xóa vật lý Product/Account/Order
đang được tham chiếu. Sau khi tích hợp, kiểm tra SHOW CREATE TABLE và quyết định
migration FK tương thích hoặc duy trì tham chiếu logic có kiểm thử.

6. QUY TẮC NGHIỆP VỤ
- Customer chỉ đăng ký CUSTOMER, chỉ xem giỏ, hồ sơ, đơn hàng của mình.
- Admin không thanh toán thay khách. Mật khẩu sử dụng API UserAccountManagement.
- Sách INACTIVE không được bán. ISBN chuẩn hóa bỏ dấu phân cách và kiểm tra hợp lệ;
  mã sách duy nhất; ISBN duy nhất nếu có; số lượng mua/nhập là số nguyên dương.
- Số lượng tồn đọc/ghi qua UniqueInventoryItem; không tự tạo bảng stock trùng.
- Giỏ rỗng không được xác nhận. Kiểm tra giá, tính lại tổng tiền phía server.
- Tạo đơn OPEN lúc xác nhận, chưa trừ kho; mã checkout_token duy nhất.
- Khi thanh toán, kiểm tra chủ đơn, trạng thái, mã giao dịch, tồn kho và giá.
  Khóa đơn và tồn kho trong transaction; thực hiện ghi giao dịch thành công,
  chuyển Order sang PAID và giảm tồn kho trong cùng transaction.
  Nếu lỗi, rollback toàn bộ cập nhật thành công, ghi nhận lần thử thất bại
  riêng sau rollback nếu phù hợp. Không giảm kho khi thanh toán thất bại.
- Chỉ một SUCCESS mỗi đơn; transaction_code là mã chống gửi lặp, yêu cầu lặp
  đã thành công trả lại kết quả cũ. Không lấy giá/status thanh toán từ trình duyệt.
- Salespoint mặc định giảm kho lúc COMPLETED. Đặt
  salespoint.inventory.disable-updates=true để nhóm tự quản lý trừ kho khi PAID.
  Admin xử lý đơn sau thanh toán mà không giảm kho lần nữa.
- Ánh xạ hiển thị: OPEN = chờ thanh toán (nếu lần thử cuối FAILED thì hiển thị thất bại);
  PAID = đã thanh toán hoặc đang xử lý theo processing_started_at;
  COMPLETED = hoàn tất. CANCELED chưa có nghiệp vụ trong phạm vi hiện tại.
- Cách giao nhận sách/phạm vi trạng thái xử lý cần nhóm thống nhất; không tích hợp
  vận chuyển thật. Thống kê doanh thu là mở rộng: chỉ tổng hợp các SUCCESS.

7. CẤU HÌNH APPLICATION.PROPERTIES (DÙNG LOCAL)
spring.datasource.url=jdbc:mysql://localhost:3306/QLCH_Sach
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
salespoint.inventory.disable-updates=true

Cần JDBC driver MySQL, JPA và Salespoint tương thích phiên bản Java/Spring Boot.
Đặt biến môi trường DB_PASSWORD theo mật khẩu MySQL của máy; không commit bí mật.
ddl-auto=update chỉ dùng phát triển; không dùng create/create-drop trên DB có dữ liệu.
Sau khi Entity được viết, đối chiếu schema thực tế; khi triển khai nên dùng migration
có phiên bản và ddl-auto=validate. Không dựa vào update để tự tạo các CHECK/UNIQUE
đã khai báo trong SQL.

8. KIỂM TRA SAU KHI TẠO DATABASE
SELECT DATABASE();
SHOW TABLES;
SHOW CREATE TABLE payment_attempts;
SELECT * FROM categories;

Cần kiểm thử sau khi tích hợp framework:
- Tạo tài khoản, sách và tồn kho bằng API; xác định ID có thể đọc lại.
- Ghi nhận 2 lần thử FAILED và 1 SUCCESS; SUCCESS thứ hai phải bị từ chối.
- Thiếu kho hoặc giao dịch thất bại không làm giảm tồn kho.
- Hai khách cùng mua cuốn cuối: chỉ một giao dịch thành công.
- Admin hoàn tất đơn không làm giảm kho lần thứ hai.
- Thử gửi lại cùng checkout_token / transaction_code, không tạo giao dịch trùng.

9. CÂY THƯ MỤC DỰ KIẾN
================================================================

bookstore1/
├── .mvn/
│   └── wrapper/
│
├── database/
│   ├── QLCH_Sach.sql
│   ├── migrations/                 # Dự kiến bổ sung
│   └── seed/                       # Dự kiến bổ sung
│
├── docs/
│   ├── requirements/
│   ├── usecase/
│   ├── uml/
│   ├── database/
│   ├── testing/
│   └── user-guide/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── BookStore/
│   │   │       ├── BookstoreApplication.java
│   │   │       │
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   ├── AdminController.java
│   │   │       │   ├── CommonController.java
│   │   │       │   ├── CustomerController.java
│   │   │       │   ├── StaffController.java
│   │   │       │   ├── ReportController.java
│   │   │       │   ├── ErrorAdvice.java
│   │   │       │   └── LayoutAdvice.java
│   │   │       │
│   │   │       ├── model/
│   │   │       │   └── Views.java
│   │   │       │
│   │   │       ├── repository/
│   │   │       │   └── StoreRepository.java
│   │   │       │
│   │   │       ├── service/
│   │   │       │   ├── AccountService.java
│   │   │       │   ├── BookService.java
│   │   │       │   ├── CartService.java
│   │   │       │   ├── OrderService.java
│   │   │       │   ├── ReportService.java
│   │   │       │   ├── ReportPdfService.java
│   │   │       │   └── SimulatedOnlinePayment.java
│   │   │       │
│   │   │       ├── dto/            # Dự kiến bổ sung
│   │   │       ├── enums/          # Dự kiến bổ sung
│   │   │       ├── exception/      # Dự kiến bổ sung
│   │   │       ├── validation/     # Dự kiến bổ sung
│   │   │       └── util/           # Dự kiến bổ sung
│   │   │
│   │   ├── resources/
│   │   │   ├── application.properties
│   │   │   │
│   │   │   ├── fonts/
│   │   │   │
│   │   │   ├── static/
│   │   │   │   ├── css/
│   │   │   │   │   ├── admin/
│   │   │   │   │   ├── auth/
│   │   │   │   │   ├── customer/
│   │   │   │   │   ├── staff/
│   │   │   │   │   ├── store/
│   │   │   │   │   ├── shared/
│   │   │   │   │   └── app.css
│   │   │   │   │
│   │   │   │   ├── js/
│   │   │   │   │   ├── admin/
│   │   │   │   │   ├── auth/
│   │   │   │   │   ├── customer/
│   │   │   │   │   ├── staff/
│   │   │   │   │   ├── store/
│   │   │   │   │   ├── shared/
│   │   │   │   │   └── app.js
│   │   │   │   │
│   │   │   │   └── images/
│   │   │   │       ├── books/
│   │   │   │       ├── banners/
│   │   │   │       └── logos/
│   │   │   │
│   │   │   └── templates/
│   │   │       ├── admin/
│   │   │       │   └── staff/
│   │   │       ├── auth/
│   │   │       ├── customer/
│   │   │       ├── staff/
│   │   │       ├── shared/
│   │   │       ├── store/
│   │   │       └── error.html
│   │   │
│   │   └── webapp/
│   │
│   └── test/
│       ├── java/
│       │   └── BookStore/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── integration/
│       │       ├── BookstoreApplicationTests.java
│       │       └── ValidationTests.java
│       │
│       └── resources/
│
├── .gitattributes
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
├── HELP.md
└── README.txt


9.1. GIẢI THÍCH CẤU TRÚC THƯ MỤC
================================================================

1. database/
   Lưu trữ các tệp SQL khởi tạo cơ sở dữ liệu,
   dữ liệu mẫu và các thay đổi cấu trúc CSDL.

2. docs/
   Lưu trữ tài liệu xác định và phân tích yêu cầu,
   đặc tả Use Case, sơ đồ UML, thiết kế cơ sở dữ liệu,
   tài liệu kiểm thử và hướng dẫn sử dụng.

3. config/
   Chứa các lớp cấu hình hệ thống, xác thực,
   bảo mật và phân quyền người dùng.

4. controller/
   Tiếp nhận yêu cầu từ người dùng, gọi Service
   xử lý nghiệp vụ và trả về giao diện tương ứng.

5. service/
   Xử lý các nghiệp vụ của hệ thống như quản lý
   tài khoản, sách, tồn kho, giỏ hàng, đơn hàng,
   thanh toán, báo cáo và thống kê.

6. repository/
   Chịu trách nhiệm truy xuất, lưu trữ và cập nhật
   dữ liệu của hệ thống.

7. model/
   Chứa các mô hình dữ liệu phục vụ quá trình
   xử lý nghiệp vụ và hiển thị thông tin.

8. dto/
   Chứa các đối tượng dùng để truyền dữ liệu
   giữa các thành phần trong hệ thống.

9. enums/
   Chứa các kiểu dữ liệu liệt kê như vai trò,
   trạng thái sách, đơn hàng và thanh toán.

10. exception/
    Chứa các lớp ngoại lệ và xử lý lỗi tập trung.

11. validation/
    Chứa các quy tắc kiểm tra tính hợp lệ
    của dữ liệu đầu vào.

12. util/
    Chứa các hàm tiện ích dùng chung như định dạng
    tiền tệ, ngày tháng và xử lý dữ liệu.

13. resources/templates/
    Chứa các giao diện HTML sử dụng Thymeleaf,
    được phân chia theo từng nhóm chức năng.

14. resources/static/css/
    Chứa các tệp CSS phục vụ định dạng giao diện.

15. resources/static/js/
    Chứa các tệp JavaScript xử lý tương tác
    trên giao diện người dùng.

16. resources/static/images/
    Lưu trữ hình ảnh sách, banner và logo cửa hàng.

17. resources/fonts/
    Lưu trữ font chữ hỗ trợ hiển thị tiếng Việt
    khi xuất tài liệu PDF.

18. src/test/
    Chứa các lớp kiểm thử đơn vị và kiểm thử
    tích hợp nhằm đảm bảo chất lượng hệ thống.

19. application.properties
    Chứa cấu hình Spring Boot, kết nối MySQL
    và các thiết lập của ứng dụng.

20. pom.xml
    Quản lý các thư viện, phiên bản Java,
    Salespoint Framework và cấu hình Maven.

21. BookstoreApplication.java
    Lớp chính dùng để khởi động ứng dụng.


9.2. KHẢ NĂNG MỞ RỘNG
================================================================

Cấu trúc dự án được tổ chức theo kiến trúc MVC kết hợp
Service và Repository, giúp phân tách trách nhiệm giữa
giao diện, xử lý nghiệp vụ và truy xuất dữ liệu.

Trong quá trình phát triển, nhóm có thể bổ sung các lớp,
tệp và thư mục mới theo nhu cầu thực tế mà không cần
thay đổi toàn bộ cấu trúc của hệ thống.

Hệ thống ưu tiên sử dụng các thành phần có sẵn của
Salespoint Framework cho việc quản lý tài khoản,
sản phẩm, tồn kho và đơn hàng. Những lớp do nhóm
tự xây dựng nhằm bổ sung các nghiệp vụ đặc thù
của cửa hàng sách.

Các thư mục dự kiến sẽ được bổ sung khi cần thiết,
không bắt buộc phải khởi tạo ngay từ đầu.
10. TÀI LIỆU THAM KHẢO
Salespoint Framework Technical Reference:
https://st.inf.tu-dresden.de/SalesPoint/salespoint-reference.html
Salespoint API:
https://st.inf.tu-dresden.de/SalesPoint/api/
Công Cụ hỗ trợ: https://start.spring.io/
Lưu ý: Đã đối chiếu thiết kế theo tài liệu; chưa chạy SQL trên MySQL hoặc Java
Salespoint trong môi trường này. Cần kiểm thử tích hợp sau khi chốt phiên bản.
