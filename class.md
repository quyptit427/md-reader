# Phân tích Use Case tổng quan — SilicoCare

## 1. Tổng quan hệ thống

**Tên:** SilicoCare (backend có `spring.application.name: silicocare-backend`). Hệ thống hỗ trợ sàng lọc bệnh bụi phổi silic bằng cách nhận dữ liệu lâm sàng và ảnh X-quang tùy chọn, gọi mô hình PG, lưu lượt sàng lọc/kết quả để người dùng tra cứu. Đây là công cụ hỗ trợ sàng lọc thử nghiệm, không thay thế chẩn đoán của bác sĩ. Căn cứ: `docs/overview.md`, `src/main/resources/application.yaml`, `predict/README.md`.

**Công nghệ chính:** Java 21, Spring Boot 4.1.1, Spring Security/JWT, Spring Data JPA, PostgreSQL và Flyway; dịch vụ mô hình tách riêng dùng Python/FastAPI. Căn cứ: `pom.xml`, `src/main/java/com/sillicosis/backend/BackendApplication.java`, `src/main/resources/application.yaml`, `predict/requirements.txt`, `predict/app/main.py`.

**Cấu trúc đã rà soát:** `src/main/java/com/sillicosis/backend/` có các package `auth`, `user`, `prediction`, `image`, `mail`, `stats`, `config`, `common`; `src/main/resources/db/migration/` có migration schema; `predict/app/` có API và bộ xử lý mô hình; `docs/` có tài liệu tổng quan/API. Điểm khởi chạy Spring là `BackendApplication.main`; FastAPI được tạo trong `predict/app/main.py` và README hướng dẫn chạy bằng Uvicorn. Workspace hiện tại không chứa mã frontend; tài liệu tổng quan trỏ đến frontend ở thư mục kế bên, nên phần phân tích này dựa trên backend/service có trong workspace.

## 2. Danh sách Actor

| Actor | Loại (chính/phụ) | Mô tả | Bằng chứng (file) |
|---|---|---|---|
| Người chưa xác thực | Chính | Người gọi các chức năng đăng ký, đăng nhập và yêu cầu khôi phục mật khẩu. Đây là actor khái niệm, không phải role được lưu trong hệ thống. | `src/main/java/com/sillicosis/backend/config/SecurityConfig.java` (cho phép công khai `/api/auth/**`); `src/main/java/com/sillicosis/backend/auth/AuthController.java`. **(suy đoán)**: code không khai báo `GUEST`; actor được suy ra từ các route công khai. |
| Bệnh nhân / người dùng (`USER`) | Chính | Role thông thường; tự đăng ký thành `USER`, quản lý hồ sơ và các lượt sàng lọc của chính tài khoản. | `src/main/java/com/sillicosis/backend/user/Role.java`; `src/main/java/com/sillicosis/backend/auth/AuthService.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`. |
| Quản trị viên (`ADMIN`) | Chính | Quản lý tài khoản người dùng, trạng thái tài khoản và xem thống kê. Các API tài khoản quản trị và thống kê yêu cầu `ADMIN`. | `src/main/java/com/sillicosis/backend/user/Role.java`; `src/main/java/com/sillicosis/backend/user/AdminUserController.java`; `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java`. |
| Dịch vụ mô hình AI PG | Phụ | Dịch vụ FastAPI nội bộ được backend gọi để phân tích dữ liệu lâm sàng và ảnh tùy chọn, trả kết quả xác suất/ngưỡng/nhãn. | `src/main/java/com/sillicosis/backend/prediction/PredictClient.java`; `predict/app/main.py`; `predict/app/pg.py`; `src/main/resources/application.yaml`. |
| Máy chủ email (SMTP) | Phụ | Gửi email OTP khi người dùng yêu cầu đặt lại mật khẩu. | `src/main/java/com/sillicosis/backend/mail/MailService.java`; `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java`; `src/main/resources/application.yaml`. |

Không thấy scheduler/cron, queue worker độc lập hoặc webhook trong mã ứng dụng. `MailService` xử lý sự kiện gửi OTP bất đồng bộ; `AdminSeeder` tạo tài khoản cấu hình khi ứng dụng khởi động. Đây là xử lý nội bộ, không phải actor nghiệp vụ bên ngoài. Bằng chứng: `src/main/java/com/sillicosis/backend/mail/MailService.java`, `src/main/java/com/sillicosis/backend/user/AdminSeeder.java`, `src/main/java/com/sillicosis/backend/BackendApplication.java`.

## 3. Danh sách Use Case

| Mã UC | Tên use case | Nhóm/Module | Mô tả ngắn | Actor tham gia | Bằng chứng (file) |
|---|---|---|---|---|---|
| UC01 | Đăng ký tài khoản | Tài khoản và bảo mật | Tạo tài khoản người dùng thường; đăng ký tự cấp role `USER` và mã bệnh nhân. | Người chưa xác thực | `src/main/java/com/sillicosis/backend/auth/AuthController.java`; `src/main/java/com/sillicosis/backend/auth/AuthService.java`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java` |
| UC02 | Quản lý phiên truy cập | Tài khoản và bảo mật | Đăng nhập, làm mới token và đăng xuất. Có thể đăng nhập bằng email hoặc số điện thoại. | Người chưa xác thực; Bệnh nhân; Quản trị viên | `src/main/java/com/sillicosis/backend/auth/AuthController.java`; `src/main/java/com/sillicosis/backend/auth/AuthService.java`; `src/main/java/com/sillicosis/backend/auth/TokenService.java`; `src/main/java/com/sillicosis/backend/config/SecurityConfig.java` |
| UC03 | Khôi phục mật khẩu | Tài khoản và bảo mật | Yêu cầu OTP qua email, xác minh OTP và đặt mật khẩu mới bằng reset token. | Người chưa xác thực; Máy chủ email (SMTP) | `src/main/java/com/sillicosis/backend/auth/AuthController.java`; `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java`; `src/main/java/com/sillicosis/backend/mail/MailService.java` |
| UC04 | Quản lý hồ sơ cá nhân | Tài khoản và bảo mật | Xem/cập nhật thông tin tài khoản, tiểu sử và đổi mật khẩu của chính mình. | Bệnh nhân; Quản trị viên | `src/main/java/com/sillicosis/backend/user/UserController.java`; `src/main/java/com/sillicosis/backend/user/UserService.java` |
| UC05 | Gửi thông tin sàng lọc | Sàng lọc | Gửi thông tin lâm sàng và/hoặc ảnh X-quang để tạo lượt sàng lọc. Một trong hai loại đầu vào là đủ; yêu cầu rỗng bị từ chối. | Bệnh nhân; Quản trị viên* | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/ClinicalValidator.java` |
| UC06 | Phân tích dữ liệu sàng lọc | Sàng lọc | Backend gửi dữ liệu đã kiểm tra đến mô hình PG, nhận kết quả và lưu trong lượt sàng lọc. | Dịch vụ mô hình AI PG; Bệnh nhân; Quản trị viên* | `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/PredictClient.java`; `predict/app/main.py`; `predict/app/pg.py` |
| UC07 | Tra cứu kết quả và lịch sử sàng lọc | Sàng lọc | Xem danh sách/lượt chi tiết của chính tài khoản; tải ảnh thuộc lượt nếu lượt có ảnh. | Bệnh nhân; Quản trị viên* | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionRepository.java` |
| UC08 | Thử lại lượt sàng lọc lỗi | Sàng lọc | Chạy lại mô hình cho lượt có trạng thái `FAILED` của chính tài khoản. | Bệnh nhân; Quản trị viên*; Dịch vụ mô hình AI PG | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/PredictClient.java` |
| UC09 | Xóa lượt sàng lọc của mình | Sàng lọc | Đánh dấu xóa mềm lượt sàng lọc thuộc chính tài khoản. | Bệnh nhân; Quản trị viên* | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/Prediction.java` |
| UC10 | Quản lý tài khoản người dùng | Quản trị tài khoản | Liệt kê/tìm kiếm, xem, tạo và xóa mềm tài khoản người dùng. Tạo tài khoản quản trị sinh tài khoản `USER`. | Quản trị viên | `src/main/java/com/sillicosis/backend/user/AdminUserController.java`; `src/main/java/com/sillicosis/backend/user/UserService.java`; `src/main/java/com/sillicosis/backend/user/dto/CreateUserRequest.java` |
| UC11 | Khóa hoặc mở khóa tài khoản | Quản trị tài khoản | Bật/tắt trạng thái tài khoản; endpoint chỉ dành cho `ADMIN`. | Quản trị viên | `src/main/java/com/sillicosis/backend/user/AdminUserController.java`; `src/main/java/com/sillicosis/backend/user/UserService.java`; `src/main/java/com/sillicosis/backend/user/dto/UpdateStatusRequest.java` |
| UC12 | Xem thống kê hệ thống | Thống kê | Xem số liệu tổng hợp tài khoản, lượt sàng lọc, thời gian và trạng thái mô hình/hoạt động. | Quản trị viên | `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java`; `src/main/java/com/sillicosis/backend/stats/AdminStatsService.java`; `src/main/java/com/sillicosis/backend/stats/AdminStatsResponse.java` |
| UC13 | Đính kèm ảnh X-quang | Sàng lọc | Tùy chọn gửi phim X-quang cùng yêu cầu sàng lọc; ảnh được xử lý/lưu gắn với lượt. | Bệnh nhân; Quản trị viên* | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/image/ImageProcessor.java`; `src/main/java/com/sillicosis/backend/image/ImageStorage.java` |

\* **Quyền của ADMIN đối với UC05–UC09:** đây là kết luận theo hành vi code hiện tại, không theo mô tả nghiệp vụ có thể có ở tài liệu cũ. `PredictionController` không giới hạn role; `PredictionService` kiểm tra tài khoản hoạt động và quyền sở hữu lượt, nhưng không loại `ADMIN`. Do đó admin đã xác thực có thể thao tác lượt của chính mình, nhưng không xem/sửa lượt của bệnh nhân khác. Căn cứ: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`, `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`.

**Không đưa vào sơ đồ:** xuất báo cáo PDF được nhắc trong `docs/overview.md`, nhưng không thấy use case/API tương ứng trong backend hiện có; tài liệu cũng cho biết frontend nằm ngoài workspace. Không suy diễn đây là chức năng của backend.

## 4. Quan hệ giữa các Use Case

| UC nguồn | Quan hệ (include/extend) | UC đích | Điều kiện/Lý do | Bằng chứng |
|---|---|---|---|---|
| UC05 – Gửi thông tin sàng lọc | `<<include>>` | UC06 – Phân tích dữ liệu sàng lọc | Luồng tạo lượt gọi mô hình AI để phân tích; nếu dịch vụ lỗi/timeout, xử lý lỗi theo logic dự đoán. | `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`; `src/main/java/com/sillicosis/backend/prediction/PredictClient.java` |
| UC13 – Đính kèm ảnh X-quang | `<<extend>>` | UC05 – Gửi thông tin sàng lọc | Chỉ phát sinh nếu người dùng gửi file ảnh; ảnh là đầu vào tùy chọn. | `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java` |

Các bước đăng nhập/đặt lại mật khẩu không được mô hình hóa thành quan hệ `include` bắt buộc giữa các UC nghiệp vụ khác: code xác thực qua token ở các endpoint được bảo vệ, nhưng không có căn cứ nói đăng nhập là một bước nghiệp vụ được gọi bên trong mọi UC. Quy trình OTP thuộc UC03; SMTP là actor hỗ trợ gửi thư.

## 5. Quan hệ giữa các Actor

Không xác định quan hệ kế thừa/tổng quát hóa actor trong code. `USER` và `ADMIN` là hai giá trị enum `Role`, không phải quan hệ kế thừa; các API tự phục vụ dùng thông tin người đang xác thực, còn API quản trị áp `hasRole('ADMIN')`. Căn cứ: `src/main/java/com/sillicosis/backend/user/Role.java`, `src/main/java/com/sillicosis/backend/config/SecurityConfig.java`, `src/main/java/com/sillicosis/backend/user/AdminUserController.java`.

“Người chưa xác thực” được thể hiện như actor riêng trong sơ đồ vì các route `/api/auth/**` công khai; actor này không phải supertype của `USER`/`ADMIN` và không tương ứng một role lưu trong DB.

## 6. Ma trận Actor – Use Case

| Use case | Người chưa xác thực | Bệnh nhân (USER) | Quản trị viên (ADMIN) | Mô hình AI PG | SMTP |
|---|:---:|:---:|:---:|:---:|:---:|
| UC01 Đăng ký tài khoản | ✓ |  |  |  |  |
| UC02 Quản lý phiên truy cập | ✓ | ✓ | ✓ |  |  |
| UC03 Khôi phục mật khẩu | ✓ |  |  |  | ✓ |
| UC04 Quản lý hồ sơ cá nhân |  | ✓ | ✓ |  |  |
| UC05 Gửi thông tin sàng lọc |  | ✓ | ✓* |  |  |
| UC06 Phân tích dữ liệu sàng lọc |  | ✓ | ✓* | ✓ |  |
| UC07 Tra cứu kết quả và lịch sử |  | ✓ | ✓* |  |  |
| UC08 Thử lại lượt sàng lọc lỗi |  | ✓ | ✓* | ✓ |  |
| UC09 Xóa lượt sàng lọc của mình |  | ✓ | ✓* |  |  |
| UC10 Quản lý tài khoản người dùng |  |  | ✓ |  |  |
| UC11 Khóa hoặc mở khóa tài khoản |  |  | ✓ |  |  |
| UC12 Xem thống kê hệ thống |  |  | ✓ |  |  |
| UC13 Đính kèm ảnh X-quang (mở rộng UC05) |  | ✓ | ✓* |  |  |

\* Admin chỉ được thao tác bản ghi của chính mình theo code hiện tại; quyền vận hành nghiệp vụ này cần được chủ hệ thống xác nhận. Mô hình AI là actor tích hợp tham gia khi backend gọi; cột SMTP phản ánh việc dịch vụ được gọi để gửi OTP, không phải quyền truy cập UI.

## 7. Mã sơ đồ

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Người chưa xác thực" as Guest
actor "Bệnh nhân / người dùng\n(USER)" as Patient
actor "Quản trị viên\n(ADMIN)" as Admin
actor "Máy chủ email\n(SMTP)" as SMTP
actor "Dịch vụ mô hình\nAI PG" as AI

rectangle "Hệ thống SilicoCare" {
  package "Tài khoản và bảo mật" {
    usecase "UC01\nĐăng ký tài khoản" as UC01
    usecase "UC02\nQuản lý phiên truy cập" as UC02
    usecase "UC03\nKhôi phục mật khẩu" as UC03
    usecase "UC04\nQuản lý hồ sơ cá nhân" as UC04
  }

  package "Sàng lọc" {
    usecase "UC05\nGửi thông tin sàng lọc" as UC05
    usecase "UC06\nPhân tích dữ liệu sàng lọc" as UC06
    usecase "UC07\nTra cứu kết quả và lịch sử" as UC07
    usecase "UC08\nThử lại lượt sàng lọc lỗi" as UC08
    usecase "UC09\nXóa lượt sàng lọc của mình" as UC09
    usecase "UC13\nĐính kèm ảnh X-quang" as UC13
  }

  package "Quản trị" {
    usecase "UC10\nQuản lý tài khoản người dùng" as UC10
    usecase "UC11\nKhóa hoặc mở khóa tài khoản" as UC11
    usecase "UC12\nXem thống kê hệ thống" as UC12
  }
}

Guest -- UC01
Guest -- UC02
Guest -- UC03
Patient -- UC02
Patient -- UC04
Patient -- UC05
Patient -- UC07
Patient -- UC08
Patient -- UC09
Patient -- UC13
Admin -- UC02
Admin -- UC04
Admin -- UC05
Admin -- UC07
Admin -- UC08
Admin -- UC09
Admin -- UC13
Admin -- UC10
Admin -- UC11
Admin -- UC12

UC05 ..> UC06 : <<include>>
UC13 ..> UC05 : <<extend>>\n[khi có ảnh]
UC03 -- SMTP
UC06 -- AI
UC08 -- AI
@enduml
```

## 8. Điểm chưa rõ / Cần xác nhận

1. **Quyền sàng lọc của ADMIN:** code hiện cho ADMIN thao tác lượt của chính mình do không phân quyền role tại `PredictionController`; tài liệu `docs/overview.md` mô tả admin chủ yếu quản trị và nói không có vai trò bác sĩ. Cần xác nhận sơ đồ nghiệp vụ có nên giữ các liên kết ADMIN → UC05–UC09/UC13 hay API cần giới hạn `USER`.
2. **Actor người chưa xác thực:** được suy ra từ API auth công khai, không có role/đối tượng `GUEST` rõ ràng trong DB.
3. **Giao diện và PDF:** frontend được tài liệu chỉ tới `../sillicosis-web` nhưng không có trong workspace đã khảo sát; vì vậy không xác minh được màn hình hay chức năng xuất PDF từ code giao diện. Backend hiện đọc được không có API PDF.
4. **Mô hình AI:** tích hợp là rõ ràng, nhưng tài liệu mô tả mô hình là công cụ thử nghiệm; sơ đồ chỉ thể hiện “phân tích dữ liệu”, không coi đầu ra là chẩn đoán y khoa.
5. **Tài khoản ADMIN:** `AdminSeeder` khởi tạo từ cấu hình nếu chưa tồn tại; tài liệu nói một tài khoản admin. Mã seeder không tự áp đặt giới hạn số lượng ADMIN, nên quy tắc “chỉ một admin” cần xác nhận nếu quan trọng cho mô hình nghiệp vụ.

## Phụ lục: bằng chứng cấu hình/phân quyền chính

- Khai báo vai trò: `src/main/java/com/sillicosis/backend/user/Role.java`.
- Công khai auth, yêu cầu JWT cho các route còn lại: `src/main/java/com/sillicosis/backend/config/SecurityConfig.java`.
- Ràng buộc `ADMIN` cho quản lý user/thống kê: `src/main/java/com/sillicosis/backend/user/AdminUserController.java`, `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java`.
- Sàng lọc và quyền sở hữu dữ liệu: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`, `src/main/java/com/sillicosis/backend/prediction/PredictionService.java`.
- Cấu hình kết nối mail/AI và DB: `src/main/resources/application.yaml`.

