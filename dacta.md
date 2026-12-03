# Dữ kiện thô đặc tả use case — SilicoCare

> Phạm vi: chỉ mã nguồn backend và `../sillicosis-web`. Dữ kiện FE/BE được ghi riêng; nhãn nguồn đặt cạnh từng nhận định. Thông báo lỗi hiển thị được chép nguyên văn trong dấu ngoặc kép và kèm đường dẫn:dòng. Không suy diễn trường hợp không thấy trong code.

## UC1. Đăng ký tài khoản

### A. Tác nhân và quyền truy cập
- [FE] Biểu mẫu đăng ký bệnh nhân ở route `/register`: `../sillicosis-web/src/app/register/page.tsx:3-8`; trang render `RegisterForm`.
- [FE] Điều hướng sidebar cho `/register` không khai báo; trang auth có liên kết từ `/login` với nhãn “Đăng ký tài khoản bệnh nhân”: `../sillicosis-web/components/auth/LoginForm.tsx:70-72`.
- [BE] Endpoint `POST /api/auth/register` nằm trong `AuthController`; endpoint public thuộc `PUBLIC_PATHS` (permitAll), do đó không yêu cầu role/đăng nhập: `src/main/java/com/sillicosis/backend/auth/AuthController.java:34-39`, `src/main/java/com/sillicosis/backend/config/SecurityConfig.java:51` (khai báo PUBLIC_PATHS xem dòng 33-37).
- [BE] Đăng ký tự tạo role `USER` (role bệnh nhân); không nhận role từ form/request: `src/main/java/com/sillicosis/backend/auth/AuthService.java:51-70`; enum: `src/main/java/com/sillicosis/backend/user/Role.java:1-6`.
- [FE] Không thấy route guard/middleware chặn role ở trang `/register` (page chỉ render layout/form): `../sillicosis-web/src/app/register/page.tsx:3-8`.

### B. Điều kiện tiên quyết
- [FE] Chưa có kiểm tra session trước khi render form; có thể truy cập route và gửi form. Form chỉ bật nút khi các điều kiện hợp lệ phía client đạt: `../sillicosis-web/components/auth/RegisterForm.tsx:20-25,112`.
- [BE] Không đòi tài khoản/đăng nhập trước; server kiểm tra email và số điện thoại chưa được dùng bởi tài khoản chưa xóa: `src/main/java/com/sillicosis/backend/auth/AuthService.java:56-60`, `src/main/java/com/sillicosis/backend/user/UserAccounts.java:48-59`.

### C. Luồng giao diện (FE)
1. [FE] Mở `/register`, tiêu đề “Tạo tài khoản”; phần mô tả “Tạo tài khoản bệnh nhân để lưu và theo dõi kết quả chẩn đoán.”: `../sillicosis-web/components/auth/RegisterForm.tsx:28-34`.
2. [FE] Nhập các trường theo thứ tự hiển thị:
   - “Họ và tên” — text input, bắt buộc, `maxLength=150`: `../sillicosis-web/components/auth/RegisterForm.tsx:53-60`.
   - “Email” — email input, bắt buộc: `../sillicosis-web/components/auth/RegisterForm.tsx:61-71`.
   - “Số điện thoại (không bắt buộc)” — tel input, không bắt buộc, `inputMode=numeric`, `maxLength=10`; khi nhập chỉ giữ số và cắt tối đa 10 số: `../sillicosis-web/components/auth/RegisterForm.tsx:72-86`.
   - “Mật khẩu” — password input, bắt buộc, max 72: `../sillicosis-web/components/auth/RegisterForm.tsx:87-99`.
   - “Xác nhận mật khẩu” — password input, bắt buộc: `../sillicosis-web/components/auth/RegisterForm.tsx:100-110`.
3. [FE] Không chia bước/tab/dialog. Nút gửi có nhãn “Tạo tài khoản bệnh nhân”: `../sillicosis-web/components/auth/RegisterForm.tsx:112-114`.
4. [FE] Submit gọi `authService.register(form)` → `POST /api/auth/register`, body gồm `fullName`, `email`, `phone` (trống chuyển `null`), `password`; sau đó gọi `refresh()` và `router.replace("/dashboard")`: `../sillicosis-web/components/auth/RegisterForm.tsx:37-48`; `../sillicosis-web/src/services/authService.ts:72-85`.
5. [FE] Không thấy thông báo thành công dạng toast/alert; điều hướng dashboard. `authService.register` lưu token và đặt session user từ response, nên đăng nhập tự động: `../sillicosis-web/src/services/authService.ts:27-30,72-85`.

### D. Xử lý phía server (BE)
1. [BE] Controller nhận `@Valid @RequestBody RegisterRequest` tại `POST /api/auth/register`: `src/main/java/com/sillicosis/backend/auth/AuthController.java:34-39`.
2. [BE] Service chuẩn hóa email thành trim + chữ thường; chuẩn hóa SĐT; kiểm tra email/SĐT trùng trên user chưa xóa: `src/main/java/com/sillicosis/backend/auth/AuthService.java:56-60`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java:21-34,48-59`.
3. [BE] Tạo `users`: email chuẩn hóa, phone chuẩn hóa/null, fullName trim, password được BCrypt encode, role `USER`, mã bệnh nhân được cấp theo sequence dạng `BN-%06d`, `last_login_at` được đặt thời điểm hiện tại; lưu và phát hành cặp token: `src/main/java/com/sillicosis/backend/auth/AuthService.java:61-70`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java:42-45`.
4. [BE] Không gọi dịch vụ ngoài trong luồng tạo tài khoản này.
5. [BE] Trả `AuthResponse` gồm cặp token và user (cấu trúc DTO): `src/main/java/com/sillicosis/backend/auth/AuthService.java:70`; `src/main/java/com/sillicosis/backend/auth/dto/AuthResponse.java`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Họ và tên / `fullName` | Có | FE trim để kiểm tra độ dài >=2; input max 150. BE `@NotBlank`, 2–150 ký tự; lưu sau trim. | Cả hai; FE kiểm tra tối thiểu, BE cũng chặn | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:20-22,53-60`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:10-11`; `AuthService.java:64` |
| Email | Có | FE regex `^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$`; trim trước kiểm tra/gửi; BE `@NotBlank`, `@Email`, max 255; lưu trim + lowercase; cần duy nhất | Cả hai; quy tắc format cụ thể có thể khác theo validator | [FE] `../sillicosis-web/src/utils/validation.ts:3-5`; `../sillicosis-web/components/auth/RegisterForm.tsx:20-22,61-71`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:12`; `AuthService.java:57-60`; `UserAccounts.java:21-22,48-53` |
| Số điện thoại / `phone` | Không | FE xóa dấu không phải số, cắt 10 chữ số; nếu có phải khớp mobile VN (03/05/07/08/09 + 8 số), helper chấp nhận biến thể +84/84 nhưng UI strip làm form chỉ gõ số. BE constraint optional kiểm tra số di động VN và chuẩn hóa về dạng chuẩn; phải duy nhất nếu khác null. | Cả hai; FE giới hạn hiển thị 10 ký tự số, BE hỗ trợ chuẩn hóa | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:72-86`; `../sillicosis-web/src/utils/validation.ts:35-38`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:13`; `src/main/java/com/sillicosis/backend/common/VnPhone.java`; `src/main/java/com/sillicosis/backend/common/PhoneNumbers.java`; `UserAccounts.java:54-59` |
| Mật khẩu | Có | 8–72 ký tự, có chữ thường, chữ hoa, số, ký tự đặc biệt, không khoảng trắng. | Cả hai; cùng nguyên tắc | [FE] `../sillicosis-web/src/utils/validation.ts:7-30`; `RegisterForm.tsx:87-99`; [BE] `src/main/java/com/sillicosis/backend/common/StrongPassword.java:15-28`; `RegisterRequest.java:14` |
| Xác nhận mật khẩu | Có ở form | Phải bằng mật khẩu; không gửi trường xác nhận lên API. | FE | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:20-25,100-110`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:10-14` (request không có field xác nhận) |

### F. Ngoại lệ

| Tình huống / bước | Phát hiện | Thông báo hiển thị nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| C.2 thiếu họ tên/email/mật khẩu/xác nhận | FE HTML `required`; nút disabled khi form không hợp lệ | (không có message tùy chỉnh trong code; thông báo native của trình duyệt không được định nghĩa trong code) | Không submit | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:20-25,53-114` |
| C.2 tên rỗng/ngắn, email rỗng/sai, mật khẩu rỗng/không đạt | FE required/valid; BE validation HTTP 400 `VALIDATION_FAILED` | FE không có custom message riêng cho tên ngắn/rỗng; BE: “Vui lòng nhập họ tên.”, “Họ tên dài 2–150 ký tự.”, “Vui lòng nhập email.”, “Email không hợp lệ.”, StrongPassword message theo quy tắc ở bảng E | FE chặn submit; nếu gọi API trực tiếp BE trả fieldErrors và `message` tổng quát | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:20-25,53-114`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:10-14`; `src/main/java/com/sillicosis/backend/common/StrongPassword.java:28`; `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:42-49,116-119` |
| C.2 email sai định dạng | FE | “Email không hợp lệ.” | Nút đăng ký disabled | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:61-71` |
| C.2 SĐT sai định dạng | FE | “Số di động Việt Nam không hợp lệ (10 chữ số).” | Nút đăng ký disabled | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:72-86` |
| C.2 mật khẩu không đạt quy tắc | FE | “Cần 8–72 ký tự gồm chữ hoa, chữ thường, số và ký tự đặc biệt.” | Nút đăng ký disabled | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:87-99` |
| C.2 mật khẩu xác nhận lệch | FE | “Mật khẩu xác nhận chưa khớp.” | Nút đăng ký disabled | [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:100-110` |
| C.4 email đã có | BE HTTP 409, code `EMAIL_TAKEN` | “Email đã được sử dụng.” | API error được `errorMessage` trả nguyên message từ Error; form hiện trong Alert, không rời trang | [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:49-53`; [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:46-48,52`; `../sillicosis-web/src/utils/format.ts:32-34`; `../sillicosis-web/src/lib/apiClient.ts:92-110` |
| C.4 SĐT đã có | BE HTTP 409, code `PHONE_TAKEN` | “Số điện thoại đã được sử dụng.” | Như trên | [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:54-59`; [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:46-48,52`; `../sillicosis-web/src/lib/apiClient.ts:92-110` |
| C.4 lỗi mạng/timeout | FE client | “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” / (timeout: “Máy chủ không phản hồi sau ${Math.round(timeoutMs! / 1000)} giây. Vui lòng thử lại sau.”; register không truyền timeout riêng) | Error hiện trong Alert; giữ form | [FE] `../sillicosis-web/src/lib/apiClient.ts:114-132`; `../sillicosis-web/components/auth/RegisterForm.tsx:46-48,52` |
| C.4 lỗi HTTP khác | BE response message hoặc FE fallback theo HTTP status | FE dùng fieldErrors nối với dấu cách, nếu không thì message từ BE, tiếp fallback; 400 “Dữ liệu không hợp lệ.”; 401 “Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại.”; 403 “Bạn không có quyền thực hiện thao tác này.”; 404 “Không tìm thấy dữ liệu.”; 413 “Tệp quá lớn.”; 415 “Định dạng tệp không được hỗ trợ.”; 423 “Tài khoản đang tạm khoá. Vui lòng thử lại sau.”; mặc định “Máy chủ gặp sự cố. Vui lòng thử lại sau.” | Alert, ở lại `/register` | [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,92-110`; `../sillicosis-web/components/auth/RegisterForm.tsx:46-48,52` |

### G. Kết quả sau
- [BE] Có bản ghi user mới với role USER, mã BN, password hash, email và phone chuẩn hóa; phát hành access/refresh token: `src/main/java/com/sillicosis/backend/auth/AuthService.java:61-70`; `src/main/java/com/sillicosis/backend/user/User.java:29-58,68-95`.
- [FE] Lưu token (access trong memory, refresh trong localStorage) và session user; chuyển `/dashboard`; đăng nhập tự động: `../sillicosis-web/src/services/authService.ts:27-30,72-85`; `../sillicosis-web/src/lib/apiClient.ts:60-68`; `../sillicosis-web/components/auth/RegisterForm.tsx:42-45`.

### H. Chỗ FE và BE lệch nhau
- [FE] Giới hạn input điện thoại thành tối đa 10 chữ số; helper kiểm tra mobile; [BE] chuẩn hóa số và kiểm tra quy tắc riêng. Request không gửi điện thoại trống thành chuỗi mà thành `null`: `../sillicosis-web/components/auth/RegisterForm.tsx:72-85`; `../sillicosis-web/src/services/authService.ts:74-81`; [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:57-59`.
- [FE] Có xác nhận mật khẩu và chỉ chặn ở client; BE request không có trường xác nhận: [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:100-110`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:10-15`.
- [FE] Có regex email cụ thể; BE dùng `@Email` của Bean Validation; exact compatibility không được xác định trong source: [FE] `../sillicosis-web/src/utils/validation.ts:3-5`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/RegisterRequest.java:12`.
- [FE] Thành công chuyển `/dashboard`; BE token response tự đăng nhập: [FE] `../sillicosis-web/components/auth/RegisterForm.tsx:42-45`; [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:51-53,70`.


## UC2. Đăng nhập

### A. Tác nhân và quyền truy cập
- [FE] Trang `/login`, render `LoginForm`: `../sillicosis-web/src/app/login/page.tsx:3-8`.
- [BE] `POST /api/auth/login` là endpoint public (`/api/auth/**` permitAll); không cần role hay đăng nhập trước: `src/main/java/com/sillicosis/backend/auth/AuthController.java:41-45`; `src/main/java/com/sillicosis/backend/config/SecurityConfig.java:37,51`.
- [FE] Trang login không thấy route guard; thành công role admin đi `/admin/users`, role patient đi `/dashboard`: `../sillicosis-web/components/auth/LoginForm.tsx:21-32`.

### B. Điều kiện tiên quyết
- [FE] Không kiểm tra tài khoản trước. Nút disabled nếu identifier trim rỗng hoặc password rỗng: `../sillicosis-web/components/auth/LoginForm.tsx:62-65`.
- [BE] Tài khoản cần tồn tại, chưa xóa, đang hoạt động, không ở trạng thái khóa; identifier có thể email hoặc số điện thoại. Sai mật khẩu tăng bộ đếm; mặc định khóa sau 5 lần trong 15 phút: `src/main/java/com/sillicosis/backend/auth/AuthService.java:73-103`; `src/main/java/com/sillicosis/backend/config/AppProperties.java:23`.

### C. Luồng giao diện (FE)
1. [FE] `/login`; tiêu đề “Đăng nhập SilicoCare”; mô tả “Đăng nhập bằng email hoặc số điện thoại đã đăng ký.”: `../sillicosis-web/components/auth/LoginForm.tsx:35-40`.
2. [FE] Trường theo thứ tự: “Email hoặc số điện thoại” (text, required); “Mật khẩu” (password, required): `../sillicosis-web/components/auth/LoginForm.tsx:42-57`.
3. [FE] Không có wizard; link “Quên mật khẩu?” sang `/forgot-password`; CTA “Đăng nhập”: `../sillicosis-web/components/auth/LoginForm.tsx:58-68`.
4. [FE] Submit gọi `POST /api/auth/login` với `{identifier: identifier.trim(), password}`; nhận user thì refresh context: `../sillicosis-web/components/auth/LoginForm.tsx:21-28`; `../sillicosis-web/src/services/authService.ts:53-59`.
5. [FE] Không có thông báo thành công; điều hướng admin `/admin/users`, patient `/dashboard`. Token được lưu và session được tạo: `../sillicosis-web/components/auth/LoginForm.tsx:25-28`; `../sillicosis-web/src/services/authService.ts:27-30,53-59`.

### D. Xử lý phía server (BE)
1. [BE] Validate `identifier`, `password` không blank; tìm user chưa xóa theo email normalized hoặc phone normalized: `src/main/java/com/sillicosis/backend/auth/dto/LoginRequest.java:6-8`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java:21-34`.
2. [BE] Nếu không có user, thực hiện so khớp password với dummy hash rồi trả lỗi credentials chung; nếu user đang khóa trả lỗi khóa. Mật khẩu sai tăng `failed_login_attempts`; khi đạt ngưỡng đặt `locked_until`, reset attempts về 0. Nếu disabled trả lỗi. Thành công clear thất bại, cập nhật `last_login_at`, phát hành token: `src/main/java/com/sillicosis/backend/auth/AuthService.java:78-103`.
3. [BE] Refresh token dạng ngẫu nhiên, server lưu hash; access JWT chứa subject và role; response gồm access/refresh token, expires, user: `src/main/java/com/sillicosis/backend/auth/TokenService.java:33-58`.
4. [BE] Dữ liệu tác động: `users.failed_login_attempts`, `locked_until`, `last_login_at`; tạo bản ghi refresh token khi thành công. Không gọi hệ thống ngoài: `AuthService.java:88-103`; `TokenService.java:50-58`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Email hoặc số điện thoại (`identifier`) | Có | FE trims và chỉ bắt buộc không rỗng; BE `@NotBlank`; nếu có `@` coi là email lowercase; nếu khác thì normalize phone | Cả hai | [FE] `../sillicosis-web/components/auth/LoginForm.tsx:42-48,64`; `../sillicosis-web/src/services/authService.ts:53-57`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/LoginRequest.java:6-8`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java:26-34` |
| Mật khẩu | Có | FE chỉ required/non-empty, không áp quy tắc mạnh khi đăng nhập; BE `@NotBlank`, so khớp hash hiện tại | Cả hai; không kiểm cùng quy tắc mật khẩu mới | [FE] `../sillicosis-web/components/auth/LoginForm.tsx:50-57,64`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/LoginRequest.java:7-8`; `AuthService.java:88` |

### F. Ngoại lệ

| Tình huống / bước | Phát hiện | Thông báo hiển thị nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| C.2 bỏ trống input | FE required/disabled; BE HTTP 400 `VALIDATION_FAILED` nếu gửi rỗng | FE: (không có message tùy chỉnh trong code); BE: “Vui lòng nhập email hoặc số điện thoại.” / “Vui lòng nhập mật khẩu.” | FE không submit; BE trả fieldErrors khi gọi API trực tiếp | [FE] `../sillicosis-web/components/auth/LoginForm.tsx:42-65`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/LoginRequest.java:6-8`; `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:42-49` |
| C.4 email/phone không có hoặc password sai | BE HTTP 401, `INVALID_CREDENTIALS` | “Email, số điện thoại hoặc mật khẩu không chính xác.” | FE hiện message BE trong Alert, ở lại login | [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:138-140`; [FE] `../sillicosis-web/components/auth/LoginForm.tsx:29-30,41`; `../sillicosis-web/src/lib/apiClient.ts:92-110` |
| C.4 sai password đủ ngưỡng / đã bị khóa | BE HTTP 423, `ACCOUNT_LOCKED` | “Tài khoản tạm khoá do đăng nhập sai nhiều lần. Vui lòng thử lại sau ” + số phút + “ phút.” | FE hiện message BE | [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:90-96,147-150`; [FE] `../sillicosis-web/components/auth/LoginForm.tsx:29-30,41` |
| C.4 tài khoản disabled | BE HTTP 403, `ACCOUNT_DISABLED` | “Tài khoản đã bị khoá. Vui lòng liên hệ quản trị viên.” | FE hiện message BE | [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:98-100`; [FE] `LoginForm.tsx:29-30,41`; `../sillicosis-web/src/lib/apiClient.ts:92-110` |
| C.4 mất mạng | FE | “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | Hiện Alert, giữ trang | [FE] `../sillicosis-web/src/lib/apiClient.ts:127-131`; `LoginForm.tsx:29-30,41` |
| C.4 validation/HTTP khác | BE validation HTTP 400 `VALIDATION_FAILED`; FE ưu tiên nối `fieldErrors`, rồi message BE, rồi fallback status; fallback 400 “Dữ liệu không hợp lệ.” | Message FE/BE theo API parser; chi tiết quy tắc map tại `apiClient` | Alert | [BE] `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:42-49,116-119`; [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,92-110`; `LoginForm.tsx:29-30,41` |

### G. Kết quả sau
- [BE] Thành công cập nhật `last_login_at`, clear bộ đếm và phát hành JWT + refresh token: `src/main/java/com/sillicosis/backend/auth/AuthService.java:101-103`; `TokenService.java:33-58`.
- [FE] Access token ở memory, refresh token localStorage, user vào AuthContext; chuyển theo role tới `/admin/users` hoặc `/dashboard`: `../sillicosis-web/src/services/authService.ts:27-30`; `../sillicosis-web/src/lib/apiClient.ts:60-68`; `../sillicosis-web/components/auth/LoginForm.tsx:25-28`.

### H. Chỗ FE và BE lệch nhau
- [FE] Login nhận identifier bất kỳ không rỗng, không xác thực format trước gửi. [BE] phân nhánh email/phone và chuẩn hóa; sai credentials dùng message chung: [FE] `../sillicosis-web/components/auth/LoginForm.tsx:42-48`; [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:26-34`; `AuthService.java:80-84`.
- [FE] Không hiển thị riêng khi tài khoản bị khóa; hiển thị message API trong Alert. [BE] trả 423/403 tùy khóa tạm hay disabled: [FE] `../sillicosis-web/components/auth/LoginForm.tsx:29-30`; [BE] `src/main/java/com/sillicosis/backend/auth/AuthService.java:85-100`.

## UC3. Khôi phục mật khẩu

### A. Tác nhân và quyền truy cập
- [FE] Trang `/forgot-password`: `../sillicosis-web/src/app/forgot-password/page.tsx:3-8`; có link từ login: `../sillicosis-web/components/auth/LoginForm.tsx:58-60`.
- [BE] `POST /api/auth/forgot-password`, `/verify-otp`, `/reset-password` đều nằm dưới `/api/auth/**` public; không cần role/đăng nhập: `src/main/java/com/sillicosis/backend/auth/AuthController.java:60-78`; `src/main/java/com/sillicosis/backend/config/SecurityConfig.java:37,51`.
- [FE] Không thấy role guard tại page; giao diện ba bước và kết thúc: `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:18-25,98-103`.

### B. Điều kiện tiên quyết
- [FE] Chưa yêu cầu đăng nhập. Bước đầu yêu cầu email có format client; bước sau dựa trên OTP và reset token lưu trong state component: `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:27-39,105-123`.
- [BE] OTP chỉ được tạo/gửi nếu email khớp user chưa xóa và enabled; email không tồn tại, disabled, hoặc resend quá sớm bị bỏ qua yên lặng. OTP mặc định hiệu lực 5 phút theo FE; resend interval mặc định 60 giây: `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:30,46-68`; `src/main/java/com/sillicosis/backend/config/AppProperties.java:27`.

### C. Luồng giao diện (FE)
1. [FE] `/forgot-password`; tiêu đề “Quên mật khẩu”. Step email mô tả “Nhập email đã đăng ký. Chúng tôi sẽ gửi mã xác nhận gồm 6 chữ số.”: `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:20-24,98-103`.
2. [FE] Step email: trường “Email” (email input, required); nút “Gửi mã xác nhận”; trong thời gian resend với cùng email nút hiện “Gửi lại mã sau N giây”; link “Đã có mã? Nhập mã xác nhận”: `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:105-129`.
3. [FE] Gửi email gọi `POST /api/auth/forgot-password` body `{email}`; thành công chuyển OTP, khởi tạo countdown 60 giây: `ForgotPasswordForm.tsx:59-67`; `../sillicosis-web/src/services/authService.ts:108-115`.
4. [FE] Step OTP mô tả “Nhập mã gồm 6 chữ số trong email. Mã có hiệu lực trong 5 phút.”; trường “Mã xác nhận” gồm 6 input chữ số; nút “Xác nhận mã”; “Đổi email”; “Gửi lại mã” hoặc countdown: `ForgotPasswordForm.tsx:20-24,132-159`; `../sillicosis-web/components/auth/OtpInput.tsx:55-68`.
5. [FE] OTP gọi `POST /api/auth/verify-otp` body `{email, otp}`; response resetToken giữ trong state, chuyển password: `ForgotPasswordForm.tsx:69-78`; `../sillicosis-web/src/services/authService.ts:117-124`.
6. [FE] Step password: “Mật khẩu mới” password required, max 72; “Xác nhận mật khẩu mới” password required; nút “Đặt lại mật khẩu”: `ForgotPasswordForm.tsx:161-193`.
7. [FE] Gọi `POST /api/auth/reset-password` body `{resetToken,newPassword}`. Thành công xóa token/password khỏi state, step done, hiện “Đặt lại mật khẩu thành công. Vui lòng đăng nhập bằng mật khẩu mới.” và link “Đến trang đăng nhập” `/login`; không đăng nhập tự động: `ForgotPasswordForm.tsx:80-96,195-203`; `../sillicosis-web/src/services/authService.ts:125-130`.

### D. Xử lý phía server (BE)
1. [BE] Forgot: normalize email; tìm user chưa xóa/enabled; áp dụng resend interval; vô hiệu OTP cũ; tạo OTP ngẫu nhiên, lưu BCrypt hash + expiry/createdAt vào `password_reset_otp`; phát event email sau commit: `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:46-68`.
2. [BE] Forgot luôn trả HTTP 202 `MessageResponse` với thông điệp chung, tránh dò email: `src/main/java/com/sillicosis/backend/auth/AuthController.java:60-66`; hằng message: `PasswordResetService.java:30-31`.
3. [BE] Verify: normalize email, lấy OTP record mới nhất; check used/expiry/max attempts; tăng attempts; match BCrypt. Thành công đánh dấu used, tạo reset token một lần, lưu SHA-256 hash + expiry: `PasswordResetService.java:76-100`.
4. [BE] Reset: hash token tra record chưa hết hạn; kiểm tra user không deleted/disabled; xóa reset token/hash thời hạn; lưu password hash; clear login failures; invalidate OTPs và revoke mọi refresh token: `PasswordResetService.java:104-118`.
5. [BE] Gửi mail dùng event `OtpMailRequested`; `MailService` gửi SMTP: `src/main/java/com/sillicosis/backend/mail/OtpMailRequested.java`; `src/main/java/com/sillicosis/backend/mail/MailService.java`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Email | Có | FE trim + regex email; BE `@NotBlank`, `@Email`; normalize lowercase | Cả hai | [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:113-123`; `../sillicosis-web/src/utils/validation.ts:3-5`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/ForgotPasswordRequest.java:7`; `PasswordResetService.java:49-50` |
| OTP | Có | 6 chữ số; UI chỉ submit khi length=6; BE `^\\d{6}$`; max attempts cấu hình | Cả hai | [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:141-157`; `../sillicosis-web/components/auth/OtpInput.tsx:55-68`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/VerifyOtpRequest.java:8-9`; `PasswordResetService.java:84-94` |
| Reset token | Có ở request reset | BE `@NotBlank`; FE token nhận ở response verify, không nhập tay | BE validation / token do luồng FE giữ | [BE] `src/main/java/com/sillicosis/backend/auth/dto/ResetPasswordRequest.java:7-8`; [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:31,72-73` |
| Mật khẩu mới | Có | Strong password 8–72, lowercase, uppercase, digit, special, no whitespace; xác nhận trùng là FE-only | Cả hai / xác nhận FE | [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:169-189`; `../sillicosis-web/src/utils/validation.ts:7-33`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/ResetPasswordRequest.java:8`; `src/main/java/com/sillicosis/backend/common/StrongPassword.java:15-28` |

### F. Ngoại lệ

| Tình huống / bước | Phát hiện | Thông báo hiển thị nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| C.2 email sai format/thiếu | FE email required + disable nút nếu regex sai; BE HTTP 400 `VALIDATION_FAILED` | FE: không có custom message; BE: “Vui lòng nhập email.” / “Email không hợp lệ.” | FE không gửi; BE trả fieldErrors khi gọi API trực tiếp | [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:113-123`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/ForgotPasswordRequest.java:7`; `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:42-49` |
| C.3 email không có, disabled hoặc quá sớm gửi lại | BE cố ý không báo khác email; FE nhận success response chung | “Nếu email đã được đăng ký, mã OTP đã được gửi tới hộp thư. Mã có hiệu lực trong 5 phút.” | FE sang bước OTP cả khi server không gửi mail | [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:30-31,51-59`; `AuthController.java:60-66`; [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:59-67` (message response không được render; UI chuyển bước) |
| C.2 OTP thiếu/sai format | FE submit disabled nếu length khác 6; BE HTTP 400 `VALIDATION_FAILED` | BE: “Vui lòng nhập mã OTP.” / “Mã OTP gồm 6 chữ số.”; FE không có custom message trong code | FE không gửi khi length khác 6 | [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:141-157`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/VerifyOtpRequest.java:8-9`; `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:42-49` |
| C.4 OTP sai/hết hạn/không tồn tại | BE 400 `INVALID_OTP` | “Mã OTP không đúng hoặc đã hết hạn.” | Hiện lỗi; còn step OTP | [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:121-123`; [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:69-78,52-55` |
| C.4 vượt số lần nhập | BE 400 `OTP_ATTEMPTS_EXCEEDED` | “Bạn đã nhập sai quá số lần cho phép. Vui lòng yêu cầu mã OTP mới.” | FE xóa OTP; vẫn hiển thị lỗi | [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:90-94`; [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:69-77` |
| C.4 reset token không hợp lệ/hết hạn | BE 400 `INVALID_RESET_TOKEN`; FE map code thành Error riêng | FE hiển thị “Phiên đặt lại mật khẩu đã hết hạn. Vui lòng yêu cầu mã mới.” | Xóa token, quay về step email | [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:125-128`; [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:88-95` |
| C.2 mật khẩu không đạt / xác nhận lệch | FE | “Cần 8–72 ký tự, gồm chữ hoa, chữ thường, chữ số và ký tự đặc biệt, không chứa khoảng trắng.”; “Mật khẩu xác nhận chưa khớp.” | Nút đặt lại disabled | [FE] `../sillicosis-web/src/utils/validation.ts:32-33`; `ForgotPasswordForm.tsx:169-189` |
| C.4 mạng/API | FE parser: message BE nếu có; nếu không fallback theo HTTP hoặc “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.”; API timeout không được đặt riêng cho các request này | Message hiển thị trong Alert | Ở lại bước hiện tại, trừ mapping reset token ở trên | [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,92-132`; `ForgotPasswordForm.tsx:47-56,104` |

### G. Kết quả sau
- [BE] Password hash đổi, OTP/reset token vô hiệu, login failure counter clear và mọi refresh token bị revoke; dữ liệu OTP/reset nằm `password_reset_otp`: `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:104-118`; `src/main/java/com/sillicosis/backend/auth/PasswordResetOtp.java:25-55`.
- [FE] Không tự đăng nhập; màn done ở `/forgot-password`, link điều hướng `/login`: `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:195-203`.

### H. Chỗ FE và BE lệch nhau
- [FE] Sau yêu cầu OTP thành công luôn chuyển sang bước nhập OTP, bất kể BE âm thầm bỏ qua email chưa đăng ký/disabled hoặc resend quá sớm: [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:59-67`; [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:51-59`.
- [FE] Countdown resend cố định 60 giây và OTP mô tả 5 phút; [BE] giá trị thực lấy từ cấu hình `resendInterval`, `ttl`, mặc định lần lượt 60s và 5m: [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:15-24,37-45`; [BE] `src/main/java/com/sillicosis/backend/config/AppProperties.java:26-27`.
- [FE] FE thay thông báo BE khi `INVALID_RESET_TOKEN`; các lỗi OTP khác lấy message BE: [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:69-95`; [BE] `src/main/java/com/sillicosis/backend/auth/PasswordResetService.java:121-128`.
- [FE] Xác nhận mật khẩu chỉ client; BE nhận `newPassword` và `resetToken`, không có confirmation: [FE] `../sillicosis-web/components/auth/ForgotPasswordForm.tsx:178-189`; [BE] `src/main/java/com/sillicosis/backend/auth/dto/ResetPasswordRequest.java:7-8`.

## UC4. Quản lý hồ sơ cá nhân (gồm đổi mật khẩu)

### A. Tác nhân và quyền truy cập
- [FE] `/profile` và `/change-password` trong workspace: `../sillicosis-web/src/app/(workspace)/profile/page.tsx:1-4`; `../sillicosis-web/src/app/(workspace)/change-password/page.tsx:1-4`. Navigation cấp quyền patient và admin cho cả hai: `../sillicosis-web/src/constants/navigation.ts:25-38`.
- [BE] `GET/PUT /api/users/me` và `PUT /api/users/me/password` yêu cầu authenticated (bất kỳ role đã đăng nhập); SecurityConfig mặc định `.anyRequest().authenticated()`: `src/main/java/com/sillicosis/backend/user/UserController.java:27-50`; `src/main/java/com/sillicosis/backend/config/SecurityConfig.java:51`.
- [FE] Route guard thực tế nằm `MainLayout`/navigation; unauthorized role bị che/điều hướng; middleware framework (Next middleware) không tìm thấy: `../sillicosis-web/src/constants/navigation.ts:41-45`; `../sillicosis-web/components/layout/MainLayout/index.tsx`.

### B. Điều kiện tiên quyết
- [FE] Profile hiển thị loading khi không có user; cần phiên auth: `../sillicosis-web/components/profile/ProfileOverview.tsx:232-235`.
- [BE] User id lấy từ JWT; server lấy tài khoản hiện hành chưa xóa, chặn tài khoản disabled; đổi password yêu cầu mật khẩu hiện tại đúng: `src/main/java/com/sillicosis/backend/user/UserController.java:35-55`; `src/main/java/com/sillicosis/backend/user/UserService.java:73-85,145-150`.

### C. Luồng giao diện (FE)
1. [FE] Vào `/profile`, tiêu đề “Hồ sơ cá nhân”; ở chế độ xem có thông tin tài khoản và tiểu sử bệnh nhân; bấm “Chỉnh sửa”: `../sillicosis-web/components/profile/ProfileOverview.tsx:98-122,186-225`.
2. [FE] Khi sửa: họ tên và email chỉ đọc; SĐT (tel), giới tính (dropdown), ngày sinh (date), mã bệnh nhân chỉ đọc; bệnh nhân còn các nhóm “Thông tin nghề nghiệp” và “Thông tin tiền sử” với các field theo clinical schema. Admin không thấy phần tiểu sử bệnh nhân: `ProfileOverview.tsx:131-185,205-225`; `../sillicosis-web/components/prediction/ClinicalSection.tsx`.
3. [FE] “Hủy” hoàn nguyên dữ liệu; “Lưu thay đổi” gọi `PUT /api/users/me` với name, email, phone, birthDate, gender và (patient) tiểu sử. Thành công toast “Đã cập nhật hồ sơ cá nhân.”; đóng edit: `ProfileOverview.tsx:68-92,104-120`; `../sillicosis-web/src/services/authService.ts:86-91`.
4. [FE] Đổi mật khẩu là route riêng `/change-password`; fields thứ tự “Mật khẩu hiện tại”, “Mật khẩu mới”, “Xác nhận mật khẩu mới”; CTA xác nhận “Đổi mật khẩu” (xem `ChangePasswordPage.tsx`). API `PUT /api/users/me/password` body `{currentPassword,newPassword}`: `../sillicosis-web/src/services/authService.ts:93-97`.
5. [FE] Đổi mật khẩu thành công backend revoke refresh tokens; FE thử login lại với email đang có và mật khẩu mới; không điều hướng nếu re-login thành công (xem service); có trường hợp sign-in thất bại thì clear session. [FE] message/route thành công lấy từ `../sillicosis-web/components/profile/ChangePasswordPage.tsx:80-90,99-147`. Thành công toast “Đổi mật khẩu thành công. Các thiết bị khác sẽ cần đăng nhập lại bằng mật khẩu mới.”; lỗi toast template “Không thể đổi mật khẩu. ${errorMessage(reason)}”.

### D. Xử lý phía server (BE)
1. [BE] GET: tìm user hiện tại, trả `UserResponse`. PUT: normalize email/phone; kiểm tra duy nhất; validate profile (birthDate không trước 1900); trim fullName; cập nhật email, phone, birthDate, gender, tiểu sử nếu body có; trả user response: `src/main/java/com/sillicosis/backend/user/UserService.java:46-68,154-162`.
2. [BE] Password: so current password với hash; chặn nếu sai hoặc password mới giống hiện tại; hash password mới; revoke tất cả refresh tokens; trả 204: `UserService.java:72-85`; `UserController.java:47-51`.
3. [BE] Bảng `users`: account fields, birth_date, gender, JSONB `tieu_su`; password hash; bảng refresh token bị revoke: `src/main/java/com/sillicosis/backend/user/User.java:40-75`; `src/main/java/com/sillicosis/backend/auth/TokenService.java:61-64`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Họ tên/email | Có trong request cập nhật nhưng read-only trên FE | fullName 2–150; email valid, max255, unique | BE; FE không sửa | [FE] `../sillicosis-web/components/profile/ProfileOverview.tsx:133-148`; [BE] `src/main/java/com/sillicosis/backend/user/dto/UpdateProfileRequest.java:19-20` |
| Phone | Không | mobile VN; unique; empty normalized null | Cả hai | [FE] `../sillicosis-web/components/profile/ProfileOverview.tsx:59-60,149-157`; [BE] `UpdateProfileRequest.java:21`; `UserService.java:56-60` |
| Gender | Không | enum gender | FE dropdown; BE enum/schema | [FE] `ProfileOverview.tsx:159-168`; [BE] `UpdateProfileRequest.java:23`; `src/main/java/com/sillicosis/backend/user/Gender.java` |
| Birth date | Không | FE date hợp lệ từ 1900 tới hôm nay; BE `@Past` và >=1900 | Cả hai; gần tương đồng | [FE] `ProfileOverview.tsx:62-63,170-178`; `../sillicosis-web/src/utils/validation.ts:40-43`; [BE] `UpdateProfileRequest.java:22`; `UserService.java:154-158` |
| TieuSu | Tùy chọn | Field-level rules từ clinical fields; gửi map JSON | FE và BE validator | [FE] `../sillicosis-web/src/utils/tieuSu.ts`; `ProfileOverview.tsx:64-85`; [BE] `UpdateProfileRequest.java:24`; `UserService.java:64-66` |
| Current password | Có | nonblank; phải khớp hash | Cả hai | [FE] `../sillicosis-web/components/profile/ChangePasswordPage.tsx`; [BE] `src/main/java/com/sillicosis/backend/user/dto/ChangePasswordRequest.java:7`; `UserService.java:75-76` |
| New password | Có | Strong password; phải khác mật khẩu cũ | Cả hai | [FE] `ChangePasswordPage.tsx`; `../sillicosis-web/src/utils/validation.ts:7-30`; [BE] `ChangePasswordRequest.java:8`; `UserService.java:78-80` |
| Confirm password | Có ở FE | phải trùng password mới | FE-only; backend không nhận | [FE] `ChangePasswordPage.tsx`; [BE] `ChangePasswordRequest.java:7-8` |

### F. Ngoại lệ

| Tình huống / bước | Phát hiện | Thông báo hiển thị nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| C.2 phone/ngày sinh/tiểu sử không hợp lệ | FE | “Số di động Việt Nam không hợp lệ.”; “Ngày sinh không hợp lệ.”; field errors từ validator | Disable save | [FE] `../sillicosis-web/components/profile/ProfileOverview.tsx:59-66`; `../sillicosis-web/components/profile/TieuSuForm.tsx:50-53` |
| C.3 API update profile lỗi | FE toast wrap message | “Không thể cập nhật hồ sơ. ${errorMessage(reason)}” | Ở trang sửa | [FE] `../sillicosis-web/components/profile/ProfileOverview.tsx:88-91` |
| C.4 duplicate email/phone | BE 409 `EMAIL_TAKEN`/`PHONE_TAKEN` | “Email đã được sử dụng.” / “Số điện thoại đã được sử dụng.” | FE hiện message trong toast wrapped | [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:48-59`; [FE] `ProfileOverview.tsx:88-90` |
| C.4 current password sai/same new | BE 400 `WRONG_PASSWORD` / `SAME_PASSWORD` | “Mật khẩu hiện tại không chính xác.” / “Mật khẩu mới phải khác mật khẩu hiện tại.” | FE xử lý error (toasts/Alert) | [BE] `src/main/java/com/sillicosis/backend/user/UserService.java:75-80`; [FE] `../sillicosis-web/components/profile/ChangePasswordPage.tsx` |
| C.4 role/session/network | API parser chuyển message hoặc fallback | “Bạn không có quyền thực hiện thao tác này.”; “Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại.”; “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | Session hết hạn chuyển login; network giữ trang theo component | [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,127-131,184-189`; [BE] `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:81-89` |

### G. Kết quả sau
- [BE] Profile lưu vào `users`; trả user mới. Đổi password cập nhật hash, thu hồi mọi refresh token: `UserService.java:53-85`.
- [FE] Profile state/context đồng bộ lại; stays `/profile`. Đổi password FE tự login bằng mật khẩu mới khi có email session: `../sillicosis-web/src/services/authService.ts:86-106`.

### H. Chỗ FE và BE lệch nhau
- [FE] Họ tên/email khóa không chỉnh trong profile, dù BE PUT nhận và validate cả hai; API service vẫn gửi lại giá trị hiện tại: [FE] `../sillicosis-web/components/profile/ProfileOverview.tsx:133-148,78-85`; [BE] `src/main/java/com/sillicosis/backend/user/dto/UpdateProfileRequest.java:19-20`.
- [FE] Hạn ngày sinh chặn tương lai/range; BE dùng `@Past` và minimum 1900; cấu hình giới tính/form tiểu sử dùng client schema: [FE] `../sillicosis-web/src/utils/validation.ts:40-43`; [BE] `UpdateProfileRequest.java:22`; `UserService.java:154-158`.
- [FE] Sau change password tự đăng nhập lại; BE chỉ đổi hash và revoke refresh sessions, không phát token mới ở endpoint password: [FE] `../sillicosis-web/src/services/authService.ts:93-106`; [BE] `UserService.java:72-85`.

## UC5. Xem dashboard (bệnh nhân)

### A. Tác nhân và quyền truy cập
- [FE] Route `/dashboard`; sidebar Tổng quan dành patient/admin: `../sillicosis-web/src/app/(workspace)/dashboard/page.tsx:1-4`; `../sillicosis-web/src/constants/navigation.ts:3-9,41-45`.
- [BE] API dữ liệu bệnh nhân gồm `GET /api/predictions` và `GET /api/users/me`; endpoints yêu cầu authenticated, controller prediction lấy userId JWT: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:57-62`; `src/main/java/com/sillicosis/backend/user/UserController.java:35-38`; `SecurityConfig.java:51`.
- [FE] Component chọn giao diện patient/admin theo `user.role`: `../sillicosis-web/components/dashboard/DashboardOverview.tsx:35-40,94-100`.

### B. Điều kiện tiên quyết
- [FE] Cần user từ AuthContext; nếu không có user dashboard trả loading: `../sillicosis-web/components/dashboard/DashboardOverview.tsx:35-40,126`.
- [BE] User token hợp lệ; endpoint trả dữ liệu chỉ thuộc user hiện tại. Nếu chưa có dự đoán, empty state: `../sillicosis-web/components/dashboard/RecentPredictions.tsx:77`.

### C. Luồng giao diện (FE)
1. [FE] Mở `/dashboard`; trang patient gồm header “Tổng quan”, KPI, thẻ kết quả mới nhất, phân bố kết quả, lượt gần đây, hướng dẫn; có nhắc hoàn thiện tiểu sử nếu thiếu: `../sillicosis-web/components/dashboard/DashboardOverview.tsx`; component `PatientKpis`, `LatestResultCard`, `ResultDistribution`, `RecentPredictions`, `ResultGuide`.
2. [FE] `dashboardService` lấy lịch sử predictions, tính toán thống kê client; route tới history/detail/new prediction qua menu/card CTA: `../sillicosis-web/src/services/dashboardService.ts`; `DashboardOverview.tsx`.
3. [FE] Không có form trong UC này. Các nhãn/nút điều hướng: “Chẩn đoán mới”, “Lịch sử chẩn đoán”, “Hoàn thiện tiểu sử” (modal nếu cần): `../sillicosis-web/src/constants/navigation.ts:10-20`; `../sillicosis-web/components/dashboard/ProfileSetupDialog.tsx:47-65`.
4. [FE] Patient dashboard gọi `dashboardService.getOverview()` → `GET /api/predictions` (load hết trang); service đếm outcome trên FE: `../sillicosis-web/src/services/dashboardService.ts:4-10`; `../sillicosis-web/src/services/predictionService.ts:18-22`.
5. [FE] Read-only view; không có success message; route stays `/dashboard`.

### D. Xử lý phía server (BE)
- [BE] GET `/api/predictions` lọc theo userId và `deleted_at IS NULL`, phân trang newest first; GET me trả user profile. Dashboard KPIs được tính ở FE, không thấy endpoint dashboard bệnh nhân riêng: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:162-167`; `PredictionController.java:57-62`; `UserController.java:35-38`.
- [BE] Không tạo/cập nhật dữ liệu khi chỉ xem dashboard; response là `PageResponse<PredictionResponse>` và `UserResponse`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Session/JWT | Có | access token hợp lệ hoặc refreshable | FE/BE | [FE] `../sillicosis-web/src/contexts/AuthContext.tsx:20-29`; [BE] `src/main/java/com/sillicosis/backend/config/SecurityConfig.java:51` |
| Lọc prediction | N/A | chỉ lượt thuộc principal hiện tại | BE | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:162-167` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Chưa có prediction | FE empty state | “Chưa có lượt chẩn đoán nào” | Dashboard empty state | [FE] `../sillicosis-web/components/dashboard/RecentPredictions.tsx:77` |
| Auth expired/network/API | FE/API | “Phiên đăng nhập đã hết hạn. Vui lòng đăng nhập lại.”; “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | Redirect login cho session expired; async request error theo dashboard component | [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,127-131,184-189` |
| User không tồn tại/disabled | BE | “Không tìm thấy người dùng.” / “Tài khoản đã bị khoá. Vui lòng liên hệ quản trị viên.” | 404/403 response; FE ErrorState hiển thị `error || "Chưa thể tải tổng quan."` | [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:37-39`; `UserService.java:145-150` |

### G. Kết quả sau
- [FE] Dashboard hiển thị dữ liệu tính từ lịch sử và user, route vẫn `/dashboard`; xem là thao tác không ghi dữ liệu.
- [BE] Không có mutation.

### H. Chỗ FE và BE lệch nhau
- [FE] Các KPI/biểu đồ/tổng hợp patient tính cục bộ từ các trang predictions; [BE] chỉ có list/detail prediction APIs, không có endpoint dashboard patient riêng theo controllers đã duyệt: [FE] `../sillicosis-web/src/services/dashboardService.ts`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`.

## UC6. Dự đoán bệnh bụi phổi silic (nhập/xuất Excel, ảnh X-quang)

### A. Tác nhân và quyền truy cập
- [FE] `/prediction`, menu “Chẩn đoán mới” chỉ role patient: `../sillicosis-web/src/app/(workspace)/prediction/page.tsx`; `../sillicosis-web/src/constants/navigation.ts:10-15,41-45`.
- [BE] `POST /api/predictions` yêu cầu authenticated; service thao tác trên user từ JWT. BE không có `@PreAuthorize` role patient ở controller; quyền owner/user đang hoạt động được xác thực trong service. `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:39-55`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:311-317`.
- [FE] MainLayout gửi unauthenticated về `/login`, chặn route không khớp role theo navigation: `../sillicosis-web/components/layout/MainLayout/index.tsx:16-25,38-40`.

### B. Điều kiện tiên quyết
- [FE] User có session; cần nhập ít nhất một trường clinical hoặc chọn ảnh. Ngày khám mặc định từ today/profile; validation hiển thị khi đi tiếp: `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:140-154`.
- [BE] User chưa xóa/enabled; prediction phải có clinical data hoặc ảnh; model integration đang bật: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:80-86,317-326`.

### C. Luồng giao diện (FE)
1. [FE] `/prediction`, tiêu đề “Chẩn đoán mới”; wizard gồm “Thông tin lâm sàng” → “Ảnh X-quang” → xác nhận/submit: `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:285-300,303-409`.
2. [FE] Bước lâm sàng: ngày khám; các trường clinical động theo nhóm `VISIT_GROUPS`/`CLINICAL_GROUP_BY_TITLE`; chức năng “Nhập Excel” chọn xlsx template và “Xuất Excel” tải file được điền. Fields hiển thị đúng thứ tự metadata trong `clinicalFields.ts`; không dùng field đoán ngoài schema: `PredictionWorkspace.tsx:303-346`; `../sillicosis-web/components/prediction/ClinicalImport.tsx`; `../sillicosis-web/src/constants/clinicalFields.ts`.
3. [FE] Bước ảnh: title “Ảnh X-quang ngực”; có chọn ảnh/nhập ảnh, xem preview, thay/xóa ảnh, yêu cầu ảnh; không bắt buộc có ảnh nếu có clinical data; `PredictionWorkspace.tsx:358-400`; `../sillicosis-web/components/prediction/XrayUpload/index.tsx`.
4. [FE] Bước xác nhận xem lại dữ liệu lâm sàng/ảnh; “Đổi ảnh”/“Thêm ảnh” và edit group; CTA “Chẩn đoán” (button label “Chẩn đoán” ở `PredictionWorkspace.tsx:491-494`; wizard step “Xác nhận và chẩn đoán” ở dòng 289). Nếu tiểu sử khác profile, dialog “Tiểu sử khác với hồ sơ đã lưu” có thể chọn tiếp không cập nhật hoặc cập nhật profile rồi gửi: `PredictionWorkspace.tsx:409-520`.
5. [FE] Gọi `POST /api/predictions` multipart `data` JSON + `file` ảnh tùy chọn, `X-Request-Id`; timeout 60s: `../sillicosis-web/src/services/predictionService.ts:28-45`; submit state và request id ở `PredictionWorkspace.tsx:223-250`.
6. [FE] Thành công progress hoàn tất rồi mở `/prediction/{id}`. FE có lời gọi `GET /api/predictions/progress/{requestId}` nhưng handler backend không tìm thấy trong source: `../sillicosis-web/src/services/predictionService.ts:48-55`; progress component `../sillicosis-web/components/prediction/DiagnosisProgress.tsx`.

### D. Xử lý phía server (BE)
1. [BE] Nhận multipart, kiểm tra User; parse clinical JSON, validate theo schema model (schema lấy từ predict service/cache); tối thiểu một clinical value hoặc ảnh: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:47-55`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:80-90,230-267`; `ClinicalValidator.java`.
2. [BE] Nếu ảnh có: xử lý/kiểm tra ảnh, lưu file ngoài DB và metadata (content type,size,width,height,SHA256,storage key); đặt clinical data gồm phần profile được điền từ user; tạo prediction trạng thái xử lý và gọi PredictClient: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:87-113,202-213`; `src/main/java/com/sillicosis/backend/image/ImageProcessor.java`; `ImageStorage.java`.
3. [BE] Ghi bảng `predictions`: user_id, exam_date, lam_sang JSON, image metadata, status/result/error/duration/timestamps. Thành công trả `PredictionResponse`; model service lỗi được chuẩn hóa thành trạng thái/response hoặc API error theo nhánh: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:100-122,202-227`; `Prediction.java`.
4. [BE] Hệ thống ngoài là predict service PG; image storage filesystem. Không có update prediction cũ khi gửi mới.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Clinical fields | Ít nhất một giá trị tổng thể nếu không có ảnh | field required/type/enum/range theo schema; không nhận field lạ/derived; text max theo BE | Cả hai; model backend có final validation | [FE] `../sillicosis-web/src/constants/clinicalFields.ts`; `../sillicosis-web/src/utils/clinicalForm.ts`; [BE] `src/main/java/com/sillicosis/backend/prediction/ClinicalValidator.java` |
| Ngày khám | Có default | FE date validation; BE null thì dùng hôm nay | Cả hai | [FE] `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:320-326`; [BE] `PredictionService.java:89` |
| Ảnh | Không bắt buộc nếu có clinical | FE: PNG/JPEG, 1 byte–10 MB, cạnh ngắn >=256 px, cạnh dài <=8000 px. BE kiểm signature JPEG/PNG, size theo config (mặc định 10 MB), dimension bounds | Cả hai | [FE] `../sillicosis-web/src/services/imageService.ts:24-41`; [BE] `src/main/java/com/sillicosis/backend/image/ImageProcessor.java:34-77`; `src/main/java/com/sillicosis/backend/config/AppProperties.java:41-42` |
| Excel import | Không bắt buộc | FE-only `.xlsx` template, max 2 MB; file read in browser, not uploaded; map values to form | FE | [FE] `../sillicosis-web/src/utils/clinicalImport.ts:23-28,93-106`; `../sillicosis-web/components/prediction/ClinicalImport.tsx:93-128` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Không có clinical và ảnh | FE chặn xác nhận / BE HTTP 400 `EMPTY_SUBMISSION` | FE: “Cần có thông tin lâm sàng hoặc ảnh X-quang.”; BE: “Vui lòng gửi ảnh X-quang hoặc ít nhất một thông tin lâm sàng.” | Không submit / không tạo | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:82-85`; [FE] `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:149-154,399-400` |
| Ảnh sai loại/dung lượng/kích thước | FE; BE HTTP 400 `INVALID_IMAGE` nếu server từ chối | FE: “Chỉ chấp nhận ảnh PNG hoặc JPEG.”; “Ảnh phải có dung lượng từ 1 byte đến 10 MB.”; “Ảnh quá nhỏ. Cạnh ngắn phải từ 256 pixel.”; “Ảnh quá lớn. Cạnh dài tối đa 8000 pixel.”; BE: “Ảnh không hợp lệ hoặc kích thước ảnh không được hỗ trợ.” | FE giữ form, hiện Alert; BE không tạo lượt | [FE] `../sillicosis-web/src/services/imageService.ts:26-36`; [BE] `src/main/java/com/sillicosis/backend/image/ImageProcessor.java:145` |
| Ảnh không đọc được | BE HTTP 400 `INVALID_IMAGE` | “Không thể đọc tệp ảnh.” | Không tạo prediction | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:274-280` |
| Excel không đúng mẫu/phiên bản/dung lượng | FE local | “Tệp không đúng mẫu của SilicoCare. Vui lòng tải tệp mẫu, điền vào cột “Giá trị” và thử lại.”; “Tệp được tạo từ phiên bản mẫu cũ. Vui lòng tải tệp mẫu mới và nhập lại.”; “Hệ thống chỉ hỗ trợ tệp Excel .xlsx được tạo từ tệp mẫu của SilicoCare.”; “Tệp vượt quá dung lượng 2 MB cho phép của tệp mẫu.” | Form giữ nguyên; toast lỗi | [FE] `../sillicosis-web/src/utils/clinicalImport.ts:44-45,61-70,93-106`; `../sillicosis-web/components/prediction/ClinicalImport.tsx:79-85` |
| Dữ liệu lâm sàng không hợp lệ | FE lỗi trường; BE HTTP 400 `VALIDATION_FAILED`, `fieldErrors` | message từng field do validator/schema trả về trong `fieldErrors` | Giữ wizard, không tạo prediction | [FE] `../sillicosis-web/src/utils/clinicalForm.ts`; [BE] `src/main/java/com/sillicosis/backend/prediction/ClinicalValidator.java`; `GlobalExceptionHandler.java:42-49` |
| Ảnh/đầu vào không hợp lệ hoặc model từ chối | FE toast hoặc trả bước ảnh; BE `INVALID_IMAGE`/`PREDICT_INVALID_INPUT`/`PREDICT_IMAGE_REJECTED`/`PREDICT_BAD_RESPONSE`/`PREDICT_UNAVAILABLE` | PREDICT_INVALID_INPUT: “Mô hình không nhận được thông tin lâm sàng đã nhập. Vui lòng kiểm tra lại các ô rồi gửi lại.”; PREDICT_IMAGE_REJECTED: “Mô hình không đọc được ảnh X-quang này. Vui lòng chọn ảnh khác rồi gửi lại.”; PREDICT_BAD_RESPONSE: “Hệ thống chẩn đoán trả kết quả không hợp lệ. Vui lòng thử lại sau.”; default `PREDICT_UNAVAILABLE`: “Hệ thống chẩn đoán đang không phản hồi. Vui lòng thử lại sau.” | Lỗi API giữ dữ liệu; FE hiển thị message BE qua template toast “Không thể thực hiện chẩn đoán. ${message}”. `NOT_CHEST_XRAY` xử lý riêng ở bước ảnh | [FE] `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:240-250`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:216-227,274-280` |
| Hết giờ model | BE timeout mô hình được lưu HTTP 201, `status=FAILED`, `errorCode=PREDICT_TIMEOUT`; browser request timeout 60s là timeout riêng | FE detail map: “Mô hình không trả kết quả trong 45 giây nên lượt này được ghi nhận là bị lỗi. Vui lòng thử lại.”; network: “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | Với timeout model có record FAILED và mở detail; timeout browser/network hiện toast lỗi | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:202-213`; [FE] `../sillicosis-web/src/constants/app.ts:27-33`; `../sillicosis-web/src/services/predictionService.ts:8-10,28-45`; `../sillicosis-web/src/lib/apiClient.ts:120-131` |
| Service prediction tắt | BE HTTP 503 `PREDICT_DISABLED` | BE: “Chức năng chẩn đoán đang tắt.”; FE: toast template “Không thể thực hiện chẩn đoán. ${message}” | Ở lại form | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:197`; [FE] `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:245-250` |

### G. Kết quả sau
- [BE] Một prediction row (bao gồm clinical snapshot/image refs/status/result/error/duration) được tạo; ảnh trên filesystem nếu có; trả response. [FE] chuyển trang detail theo id: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:87-122`; `../sillicosis-web/components/prediction/PredictionWorkspace.tsx:486-494`.

### H. Chỗ FE và BE lệch nhau
- [FE] gọi endpoint progress; backend không có handler tương ứng trong `PredictionController`: [FE] `../sillicosis-web/src/services/predictionService.ts:48-55`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:39-92`.
- [FE] wizard field validation/schema lấy local TypeScript metadata; BE dùng schema lấy từ predict service. Không xác định trong code rằng schema deployed luôn giống nhau: [FE] `../sillicosis-web/src/constants/clinicalFields.ts`; [BE] `src/main/java/com/sillicosis/backend/prediction/ClinicalValidator.java`.

## UC7. Xem lịch sử dự đoán (danh sách, chi tiết, thử lại lượt lỗi)

### A. Tác nhân và quyền truy cập
- [FE] `/history`, `/history/{id}`, và `/prediction/{id}`; nav lịch sử chỉ patient: `../sillicosis-web/src/app/(workspace)/history/page.tsx`; `history/[id]/page.tsx`; `../sillicosis-web/src/constants/navigation.ts:10-20`.
- [BE] `GET /api/predictions`, `GET /api/predictions/{id}`, `POST /api/predictions/{id}/retry` yêu cầu authenticated; service chỉ trả/cho retry owner; mọi user id lấy từ JWT: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:57-85`; `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:311-317`.

### B. Điều kiện tiên quyết
- [FE] Session hợp lệ; list load predictions, filter/search/date/pagination cục bộ; detail cần id hợp lệ: `../sillicosis-web/components/prediction/PredictionHistory/index.tsx`; `PredictionResult/index.tsx`.
- [BE] Lượt phải thuộc user, chưa xóa; retry chỉ khi status FAILED; ảnh tải riêng nếu có: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:126-159,311-317`.

### C. Luồng giao diện (FE)
1. [FE] `/history`, title “Lịch sử chẩn đoán”; table/filter gồm date range/status/result; empty “Chưa có lượt chẩn đoán nào”; nút/chọn row “Xem chi tiết”: `../sillicosis-web/components/prediction/PredictionHistory/index.tsx:52-90`; `HistoryFilters.tsx`; `HistoryTable.tsx:65-66`.
2. [FE] `GET /api/predictions` (FE fetches all pages, size 100, up to 50 pages); chọn lượt chuyển detail route: `../sillicosis-web/src/services/predictionService.ts:18-25`; `../sillicosis-web/src/lib/apiClient.ts:263-272`.
3. [FE] Detail gọi `GET /api/predictions/{id}`, tải ảnh qua `GET /api/predictions/{id}/image` nếu có; shows status/result/input snapshot. Failed lượt có nút thử lại; gọi `POST /api/predictions/{id}/retry`; toast thành công “Đã chạy lại chẩn đoán cho lượt khám này.”, route detail: `../sillicosis-web/components/prediction/PredictionResult/index.tsx:100-132`; `../sillicosis-web/src/services/predictionService.ts:24-67`.
4. [FE] Không thấy nút xóa dù BE có DELETE.

### D. Xử lý phía server (BE)
- [BE] List: query predictions by userId and deletedAt null, page/size max 100; detail verifies owner and not deleted. Retry verifies FAILED, reuses stored clinical data and image (if saved), calls prediction service, updates status/result/error/duration/updatedAt, persists row: `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:126-159,311-317`; controller `PredictionController.java:57-85`.
- [BE] Read endpoints no writes; retry updates existing prediction row; returns `PredictionResponse`/PageResponse.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Page/size | default FE all pages | BE page >=0, size 1–100 | FE/BE | [FE] `../sillicosis-web/src/lib/apiClient.ts:263-272`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:94-97` |
| id | Có | UUID parse; must be owner, non-deleted | BE | [BE] `PredictionController.java:64-67,101`; `PredictionService.java` |
| Retry status | N/A | status FAILED only | BE + FE button conditional | [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:118-132`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:126-159,311-317` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Không có lượt | FE | “Chưa có lượt chẩn đoán nào” | Empty list | [FE] `../sillicosis-web/components/prediction/PredictionHistory/index.tsx:90` |
| ID không tồn tại/không thuộc user | BE 404 | “Không tìm thấy lượt chẩn đoán.” | Detail error state | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:351`; [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:344-346` |
| Retry lượt không FAILED | BE 409 `PREDICTION_NOT_FAILED` | “Chỉ thử lại được lượt chẩn đoán bị lỗi.” | FE toast “Chưa thể chạy lại chẩn đoán. ${errorMessage(reason)}” | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:133`; [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:110-112` |
| API/network | FE parser | parser fallback/message BE; network “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | ErrorState/toast | [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,92-132`; `PredictionResult/index.tsx:110-112,344-346` |

### G. Kết quả sau
- [BE] Read giữ dữ liệu; retry cập nhật cùng record, không tạo record mới theo service retry. FE hiển thị detail trang tương ứng.

### H. Chỗ FE và BE lệch nhau
- [FE] có filter/pagination client; service tải mọi trang size100 rồi lọc ở browser; [BE] API trả phân trang: [FE] `../sillicosis-web/src/lib/apiClient.ts:263-272`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:57-61`.
- [BE] có DELETE `/api/predictions/{id}`; UI history không gọi endpoint remove: [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:88-92`; [FE] `../sillicosis-web/src/services/predictionService.ts:63` (method exists) / history component no delete control.

## UC8. Xuất phiếu kết quả PDF

### A. Tác nhân và quyền truy cập
- [FE] Nút trên detail `/history/{id}` hoặc `/prediction/{id}`; route guards patient: `../sillicosis-web/src/app/(workspace)/history/[id]/page.tsx`; `../sillicosis-web/src/app/(workspace)/prediction/[id]/page.tsx`; navigation patient: `../sillicosis-web/src/constants/navigation.ts:10-20`.
- [BE] Không có endpoint PDF; detail/image API yêu cầu authenticated owner: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:64-75`.

### B. Điều kiện tiên quyết
- [FE] Prediction detail đã tải; nếu có ảnh thì phải tải được ảnh để nút export bật: `../sillicosis-web/components/prediction/PredictionResult/index.tsx:342-358`.
- [BE] Prediction tồn tại/owner; tải ảnh API nếu phiếu cần ảnh.

### C. Luồng giao diện (FE)
1. [FE] Trong “Kết quả chẩn đoán”, CTA “Xuất PDF” (`../sillicosis-web/components/prediction/PredictionResult/index.tsx:351-374`); click gọi `reportService.download(prediction,imageURL|null)`.
2. [FE] Tạo PDF trên client với jsPDF; đưa thông tin dự đoán, clinical data, hướng dẫn kết quả và ảnh nếu có; tải file xuống: `../sillicosis-web/src/services/reportService.ts:282-296`.
3. [FE] Thành công tải file; không thấy toast thành công. Lỗi toast template “Không thể xuất báo cáo PDF. ${errorMessage(reason)}”: `PredictionResult/index.tsx:358-367`.

### D. Xử lý phía server (BE)
- [BE] Không tạo PDF và không có endpoint export; BE chỉ cung cấp JSON prediction + image bytes; PDF được dựng trên browser: `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:64-75`.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Prediction detail | Có | cần load thành công | FE/BE | [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:342-358`; [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionController.java:64-67` |
| Image URL | Chỉ khi prediction có ảnh | image blob fetched before PDF; export disabled until image URL | FE | [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:356-358`; `../sillicosis-web/src/services/reportService.ts:282-290` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Detail not found | BE 404 | “Không tìm thấy lượt chẩn đoán.” | ErrorState, không export | [BE] `src/main/java/com/sillicosis/backend/prediction/PredictionService.java:351`; [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:344-346` |
| Export/load image failure | FE | “Không thể xuất báo cáo PDF. ${errorMessage(reason)}” | Toast error | [FE] `../sillicosis-web/components/prediction/PredictionResult/index.tsx:358-367` |
| Network | FE | “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.” | Toast error wrapper | [FE] `../sillicosis-web/src/lib/apiClient.ts:127-131`; `PredictionResult/index.tsx:363-367` |

### G. Kết quả sau
- [FE] Tệp PDF tải xuống client; không ghi dữ liệu server, trang giữ nguyên.

### H. Chỗ FE và BE lệch nhau
- [FE] Export PDF client-side; [BE] không có handler PDF endpoint: `../sillicosis-web/src/services/reportService.ts`; `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`.

## UC9. Quản lý người dùng (Admin)

### A. Tác nhân và quyền truy cập
- [FE] `/admin/users`, nav “Quản lý tài khoản” chỉ admin; `canAccessRoute` chặn role: `../sillicosis-web/src/app/(workspace)/admin/users/page.tsx`; `../sillicosis-web/src/constants/navigation.ts:22-23,41-45`.
- [BE] Admin-only `@PreAuthorize("hasRole('ADMIN')")` tại `/api/users`: `src/main/java/com/sillicosis/backend/user/AdminUserController.java:37-38`.

### B. Điều kiện tiên quyết
- [FE] Auth user admin; màn list load accounts. Dialog create/confirm action state local.
- [BE] authenticated ADMIN; target user phải tồn tại active; không thể thay đổi/xóa/chỉnh status chính actor (service guards): `src/main/java/com/sillicosis/backend/user/UserService.java:117-143,165-169`.

### C. Luồng giao diện (FE)
1. [FE] Route `/admin/users`, title “Quản lý tài khoản”; list/search/filter, nút “Thêm tài khoản”; row actions khóa/mở khóa/xóa: `../sillicosis-web/components/admin/UserManagement.tsx:129-206`; `UserTable.tsx:118-133`.
2. [FE] Create dialog “Thêm tài khoản bệnh nhân”: Họ và tên, Email, Số điện thoại (không bắt buộc), Mật khẩu, Xác nhận mật khẩu; CTA “Tạo tài khoản”. Submit `POST /api/users`, toast thành công “Đã tạo tài khoản bệnh nhân ${name}.”: `../sillicosis-web/components/admin/AccountForm.tsx:31-100`; `UserManagement.tsx:191-205`; `../sillicosis-web/src/services/userService.ts:30-42`.
3. [FE] Lock/unlock calls `PATCH /api/users/{id}/status` body enabled; delete calls `DELETE /api/users/{id}`; confirmation dialog then toast theo action: `Đã khóa tài khoản ${user.name}.`, `Đã mở khóa tài khoản ${user.name}.`, hoặc `Đã xóa tài khoản ${user.name}.`: `userService.ts:44-53`; `../sillicosis-web/components/admin/UserManagement.tsx:108-120,191-206`.
4. [FE] API list `GET /api/users`; FE fetch all pages. Filters/search/date range `UserFilters.tsx`; applied filters in-memory. No edit-role workflow.

### D. Xử lý phía server (BE)
- [BE] List role/query/page filter; get by id; create USER account (not ADMIN), normalize/unique email+phone, encode password, assign patient code; status update or soft-delete; prevents modifying own account only; returns PageResponse/AccountResponse or 204: `src/main/java/com/sillicosis/backend/user/AdminUserController.java:53-88`; `src/main/java/com/sillicosis/backend/user/UserService.java:88-143,165-169`.
- [BE] Mutations table users: insert, enabled/status, deleted_at; refresh sessions revoked when disabling/deleting (service implementation source). No external integrations.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Name | Có | 2-150 chars | FE+BE | [FE] `../sillicosis-web/components/admin/AccountForm.tsx`; [BE] `src/main/java/com/sillicosis/backend/user/dto/CreateUserRequest.java` |
| Email | Có | valid, <=255, unique | FE+BE | [FE] `../sillicosis-web/src/services/userService.ts:9-15`; [BE] `CreateUserRequest.java` |
| Phone | Không | mobile VN, unique | FE+BE | [FE] `userService.ts:13`; [BE] `CreateUserRequest.java` |
| Password/confirm | Có | strong password; confirmation match | FE+BE for password, FE confirmation | [FE] `../sillicosis-web/components/admin/AccountForm.tsx`; [BE] `CreateUserRequest.java`; `StrongPassword.java` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Invalid fields | FE local | messages from userService: “Họ tên dài 2–150 ký tự.”, “Email không hợp lệ.”, “Số điện thoại di động Việt Nam không hợp lệ.”, “Mật khẩu: ${PASSWORD_RULE}” | no submit | [FE] `../sillicosis-web/src/services/userService.ts:9-15` |
| Duplicate email/phone | BE 409 | “Email đã được sử dụng.” / “Số điện thoại đã được sử dụng.” | toast error wrapper “Chưa thể ${action} ${name}. ${errorMessage(reason)}” | [BE] `src/main/java/com/sillicosis/backend/user/UserAccounts.java:48-59`; [FE] `../sillicosis-web/components/admin/UserManagement.tsx:113-119` |
| Tự thao tác / target không tồn tại | BE HTTP 400 `CANNOT_MODIFY_SELF` / HTTP 404 | “Không thể tự đổi vai trò, khoá hoặc xoá chính tài khoản của mình.” / “Không tìm thấy người dùng.” | FE toast error wrapper | [BE] `src/main/java/com/sillicosis/backend/user/UserService.java:165-169`; `src/main/java/com/sillicosis/backend/user/UserAccounts.java:37-39`; [FE] `../sillicosis-web/components/admin/UserManagement.tsx:116-119` |
| Forbidden/network | BE/FE | “Bạn không có quyền thực hiện thao tác này.”; network fallback from apiClient | toast error | [BE] `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:86-89`; [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,127-131` |

### G. Kết quả sau
- [BE] Creates patient account, changes enabled status, or soft-deletes account. [FE] refreshes list and toast; remains `/admin/users`.

### H. Chỗ FE và BE lệch nhau
- [FE] account filters/search run on all fetched pages; [BE] supports role and q filters plus paging; FE may not send filters to endpoint: `../sillicosis-web/src/services/userService.ts:21-28`; `src/main/java/com/sillicosis/backend/user/AdminUserController.java:53-60`.
- [FE] Create form includes confirm password; BE request has no confirm. Admin creates only patient USER; no role editing: `../sillicosis-web/src/services/userService.ts:18-19`; `CreateUserRequest.java`.

## UC10. Xem dashboard hệ thống (Admin)

### A. Tác nhân và quyền truy cập
- [FE] `/admin`; dashboard route chỉ admin; sidebar admin account route separately: `../sillicosis-web/src/app/(workspace)/admin/page.tsx`; `../sillicosis-web/src/constants/navigation.ts:41-45`.
- [BE] `GET /api/admin/stats` controller `@PreAuthorize("hasRole('ADMIN')")`: `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java:15-28`.

### B. Điều kiện tiên quyết
- [FE] Auth context user role admin; dashboard concurrently loads stats and recent 4 accounts: `../sillicosis-web/components/dashboard/DashboardOverview.tsx:94-110`.
- [BE] JWT ADMIN; stats generated from DB aggregate and audit/session data; user list API admin role: `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java:16`; `AdminStatsService.java`.

### C. Luồng giao diện (FE)
1. [FE] `/admin`, header “Tổng quan”, description “Hiệu năng hệ thống và tài khoản người dùng.”: `../sillicosis-web/components/dashboard/DashboardOverview.tsx:94-105`.
2. [FE] Thẻ KPI hệ thống, charts daily/hourly, recent accounts; data via `GET /api/admin/stats` and `GET /api/users?size=4&sort=createdAt&direction=DESC`; recent accounts may link user management. No form/action mutation: `../sillicosis-web/components/dashboard/DashboardOverview.tsx:94-110`; `../sillicosis-web/src/services/adminStatsService.ts:29`; `../sillicosis-web/src/services/userService.ts:25-28`.
3. [FE] Dashboard chỉ xem; no success message; stays `/admin`.

### D. Xử lý phía server (BE)
- [BE] Stats service aggregates active account counts, predictions/status/duration, time window daily/hourly; returns `AdminStatsResponse`; no writes: `src/main/java/com/sillicosis/backend/stats/AdminStatsService.java`; `AdminStatsResponse.java`.
- [BE] Recent account rows separate `GET /api/users`, account response page. No external system invoked.

### E. Quy tắc kiểm tra dữ liệu

| Trường | Bắt buộc | Quy tắc | FE/BE | File |
|---|---|---|---|---|
| Role/session | Có | ADMIN role; stats API protected | FE/BE | [FE] `../sillicosis-web/src/constants/navigation.ts:41-45`; [BE] `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java:16` |
| Window/filters | Không do user nhập trên dashboard | backend window configured/default; recent accounts limit=4 | BE/FE | [FE] `../sillicosis-web/components/dashboard/DashboardOverview.tsx`; `../sillicosis-web/src/services/userService.ts:25-28`; [BE] `src/main/java/com/sillicosis/backend/stats/AdminStatsService.java` |

### F. Ngoại lệ

| Tình huống | Phát hiện | Thông báo nguyên văn | Hành vi sau đó | File:dòng |
|---|---|---|---|---|
| Unauthorized/forbidden | BE/FE | “Bạn cần đăng nhập để tiếp tục.” / “Bạn không có quyền thực hiện thao tác này.” | redirect login / access denied | [BE] `src/main/java/com/sillicosis/backend/common/GlobalExceptionHandler.java:81-89`; [FE] `../sillicosis-web/src/lib/apiClient.ts:28-36,184-189` |
| Request failure | FE parser | network “Không kết nối được máy chủ SilicoCare. Vui lòng kiểm tra kết nối hoặc thử lại sau.”; lỗi API dùng message BE hoặc fallback theo status | Dashboard ErrorState dùng `error || "Chưa thể tải tổng quan."` | [FE] `../sillicosis-web/src/lib/apiClient.ts:92-132`; `../sillicosis-web/components/dashboard/DashboardOverview.tsx:71-75,105-110` |

### G. Kết quả sau
- [FE] Shows system/account metrics on `/admin`; [BE] read-only aggregates, no data mutation.

### H. Chỗ FE và BE lệch nhau
- [FE] Dashboard combines stats API with separate recent user endpoint; no single backend admin dashboard payload. UI shows only four most recent accounts while stats endpoint aggregates broader counts: [FE] `../sillicosis-web/components/dashboard/DashboardOverview.tsx:94-110`; `../sillicosis-web/src/services/userService.ts:25-28`; [BE] `src/main/java/com/sillicosis/backend/stats/AdminStatsController.java:24-28`.

## Điểm không tìm thấy trong code

- [BE] Không thấy handler `GET /api/predictions/progress/{requestId}` trong `src/main/java/com/sillicosis/backend/prediction/PredictionController.java`; FE có gọi endpoint này.
- [BE] Không thấy endpoint sinh PDF; PDF được dựng ở frontend.
- [FE] Không thấy Next middleware route guard; kiểm soát role/điều hướng được đặt ở `MainLayout` và `canAccessRoute`.
- [FE] Không thấy nút xóa prediction trong history/detail; `predictionService` có method gọi `DELETE /api/predictions/{id}`.
- [FE/BE] Không thấy trong source bảo đảm clinical schema ở FE trùng schema predict service đang deploy.

