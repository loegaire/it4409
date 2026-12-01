# Nhiệm vụ 1 - Review bản thiết kế API của nhóm 7

Review đặc tả "API hệ thống quản lý user và phân quyền - Nhóm 07 (Bản có lỗi để review)".
Mỗi lỗi ghi: vị trí, mô tả, nguyên tắc bị vi phạm, hậu quả, cách sửa, mức độ (Nghiêm trọng / Cao / Trung bình / Thấp).

## A. Lỗi phân quyền và bảo mật

### Lỗi 1 - Phân quyền dựa trên header do client tự gửi

- **Vị trí:** Mục 1 (Quy ước phân quyền), mục 4 (code `loadUsers`).
- **Mô tả:** Backend đọc vai trò từ header `X-User-Role` do frontend gửi, lấy từ `localStorage`. Ai cũng có thể tự đặt header này bằng curl hoặc sửa `localStorage`.
- **Nguyên tắc vi phạm:** Stateless đúng nhưng không đủ; nguyên tắc "không tin cậy client" (server-side authorization); FAIL: relying on client-side enforcement.
- **Hậu quả:** Leo thang đặc quyền toàn diện. Người thường tự gắn `X-User-Role: admin` và gọi được mọi API quản trị. Nút ẩn trên frontend không phải biện pháp bảo vệ.
- **Cách sửa:** Server tự xác định vai trò từ token đã ký (JWT chứa `sub`, `roles`/`perms`) sau khi xác thực chữ ký; không bao giờ đọc vai trò từ request.

Mức độ: **Nghiêm trọng**

### Lỗi 2 - Trả mã 401 cho lỗi phân quyền

- **Vị trí:** Đoạn code kiểm tra `x-user-role` trả `401`.
- **Mô tả:** Thiếu quyền (đã biết user là ai) nhưng trả 401 Unauthorized (chưa xác thực).
- **Nguyên tắc vi phạm:** Ngữ nghĩa mã trạng thái HTTP (RFC 9110): 401 là chưa xác thực, 403 mới là bị cấm.
- **Hậu quả:** Frontend không phân biệt được "cần đăng nhập lại" và "không đủ quyền"; 401 thường kích hoạt redirect về trang login làm mất ngữ cảnh.
- **Cách sửa:** 401 khi thiếu/không hợp lệ token; 403 khi đã xác thực nhưng không có quyền.

Mức độ: **Trung bình**

### Lỗi 3 - Token nằm trên URL (`?token=`)

- **Vị trí:** Mục 1, và mọi endpoint (#2, #3, #4, #7, #10...).
- **Mô tả:** Token truyền qua query string.
- **Nguyên tắc vi phạm:** Bảo mật vận chuyển (RFC 6750 dùng header `Authorization: Bearer`); URL bị log ở access log, proxy, history, Referer.
- **Hậu quả:** Token rò rỉ qua log server/proxy và lịch sử trình duyệt; bị đánh cắp qua header Referer khi trang tải tài nguyên ngoài.
- **Cách sửa:** Đưa token vào header `Authorization: Bearer <token>`, gỡ khỏi URL.

Mức độ: **Cao**

### Lỗi 4 - GET mang mật khẩu trên URL

- **Vị trí:** #1 Đăng nhập: `GET /api/login?email=...&password=S3cure!Passw0rd`.
- **Mô tả:** Mật khẩu gốc nằm trong query string, dùng GET cho thao tác không an toàn (thay đổi trạng thái: tạo session, đếm sai, ghi log đăng nhập).
- **Nguyên tắc vi phạm:** GET phải safe/idempotent; mật khẩu không bao giờ nằm trên URL.
- **Hậu quả:** Mật khẩu nằm trong access log, proxy log, history, Referer; HTTP GET có thể bị cache.
- **Cách sửa:** `POST /api/auth/login` với body JSON; mật khẩu chỉ đi trong body qua HTTPS.

Mức độ: **Nghiêm trọng**

### Lỗi 5 - Trả mật khẩu băm, salt trong response

- **Vị trí:** #1 Đăng nhập (trả `password`, `salt` trong `user`), #3 `getAllUsers` (trả toàn bộ trường gồm `password`, `salt`), #4 `getUserById`.
- **Mô tả:** API trả về hash bcrypt và salt của người dùng.
- **Nguyên tắc vi phạm:** Nguyên tắc tối thiểu hóa dữ liệu (data minimization); không lộ dữ liệu xác thực.
- **Hậu quả:** Hash bcrypt bị bruteforce offline nếu rò rỉ; 50.000 bản ghi có đầy đủ hash là mục tiêu lớn.
- **Cách sửa:** Chỉ trả các trường công khai (id, user_name, fullName, email, trạng thái, ngày tạo); tách DTO public/profile, không bao giờ serialize cột `password`, `salt`.

Mức độ: **Nghiêm trọng**

### Lỗi 6 - Session lưu trên server nhưng vẫn gọi là token

- **Vị trí:** Mục 1: "server lưu thông tin user đang đăng nhập vào biến session... Token được truyền qua ?token=".
- **Mô tả:** Kết hợp session phía server (`req.session.currentUser`) với "token" phía client; nếu token chỉ là khóa tra session thì hệ thống không stateless; nếu token là chuỗi ngẫu nhiên tĩnh thì không có thời hạn, không thu hồi được đúng cách.
- **Nguyên tắc vi phạm:** Stateless (REST); một cơ chế xác thực duy nhất, rõ ràng.
- **Hậu quả:** Không scale ngang (phải sticky session), khó thu hồi quyền ngay (BR-07), token không hết hạn.
- **Cách sửa:** JWT ngắn hạn (access token 15 phút) + refresh token có revoke; gắn phiên bản quyền (`perms_ver`) vào JWT và tăng lên khi thu hồi vai trò/quyền để thay đổi có hiệu lực ngay.

Mức độ: **Cao**

### Lỗi 7 - Mass assignment qua "UPDATE users SET ? WHERE id = body.id"

- **Vị trí:** #6 Cập nhật user.
- **Mô tả:** Ghi đè toàn bộ body vào bản ghi; client sửa được mọi trường gồm `role`, `is_active`, `password`; trường không gửi bị đặt `null`.
- **Nguyên tắc vi phạm:** Chống mass assignment; white-list các trường được sửa theo quyền; PUT phải thay thế theo biểu diễn đã định nghĩa, PATCH mới là cập nhật một phần.
- **Hậu quả:** User thường tự cấp `role: "admin"`, tự mở khóa `is_active`, tự đổi mật khẩu người khác; dữ liệu bị null hóa mất `fullName`, `email`...
- **Cách sửa:** Tách `PATCH /users/{id}` (admin: chỉ trường được phép) và `PATCH /me` (chỉ fullName, phone); server chọn bộ trường theo quyền; dùng whitelist, không spread body vào SQL; trường không gửi giữ nguyên.

Mức độ: **Nghiêm trọng**

### Lỗi 8 - Không ai kiểm tra quyền cụ thể, mọi API chỉ check "admin hoặc manager"

- **Vị trí:** Toàn bộ spec: chỉ một check role duy nhất ở mọi handler.
- **Mô tả:** Kiểm tra vai trò thay vì kiểm tra quyền (permission). Mọi API quản trị chỉ cần `admin` hoặc `manager`, kể cả xóa role, xem audit log. Không có khái niệm quyền hiệu lực.
- **Nguyên tắc vi phạm:** RBAC đúng: phân quyền theo quyền (permission), không theo tên vai trò cứng; nguyên tắc đặc quyền tối thiểu.
- **Hậu quả:** Manager (Quản lý người dùng) xem được audit log (chỉ dành cho Kiểm toán viên), xóa được role; Thêm/xóa vai trò Admin không có kiểm soát riêng (gần như không thể ngăn leo thang).
- **Cách sửa:** Mỗi endpoint khai báo permission yêu cầu (`user:read`, `role:delete`, `audit:read`...); middleware kiểm tra quyền hiệu lực của user (tổng hợp từ các vai trò); vai trò chỉ là tập hợp quyền.

Mức độ: **Nghiêm trọng**

### Lỗi 9 - Gán role Admin cho phép manager tự gán, vi phạm BR-02

- **Vị trí:** #15 Gán role cho user: "Bất kỳ ai có role manager đều gán được mọi role, kể cả Admin".
- **Mô tả:** Không kiểm tra người gán có quyền tương ứng; manager gán được Admin; không kiểm tra BR-02 (không cấp quyền mình không có).
- **Nguyên tắc vi phạm:** BR-02; đặc quyền tối thiểu; kiểm soát leo thang đặc quyền.
- **Hậu quả:** Manager tự gán Admin, trở thành toàn quyền. Lỗ hổng phân quyền điển hình đề bài yêu cầu nhận diện.
- **Cách sửa:** Khi gán/tạo/cập nhật quyền: tập quyền được cấp phải là tập con của quyền hiệu lực của người thực hiện; riêng gán Admin và sửa role mặc định cần quyền `role:assign_admin` / chỉ admin tối cao.

Mức độ: **Nghiêm trọng**

### Lỗi 10 - Login không giới hạn số lần sai, vi phạm BR-09

- **Vị trí:** #1: "(Không giới hạn số lần đăng nhập để người dùng không bị phiền)".
- **Mô tả:** Không khóa/throttle sau sai liên tục.
- **Nguyên tắc vi phạm:** BR-09 (sai quá 5 lần trong 15 phút bị chặn); chống credential stuffing.
- **Hậu quả:** Bruteforce mật khẩu thoải mái.
- **Cách sửa:** Đếm lần sai theo (email, IP), khóa tạm; trả 429 kèm `Retry-After` khi bị chặn; ghi audit log mỗi lần sai (BR-08).

Mức độ: **Cao**

### Lỗi 11 - Phân biệt email tồn tại và sai mật khẩu (user enumeration)

- **Vị trí:** #1: "Email không tồn tại trong hệ thống" và "Sai mật khẩu" là 2 message khác nhau.
- **Mô tả:** Thông báo lỗi xác thực phân biệt được tài khoản có tồn tại.
- **Nguyên tắc vi phạm:** Chống user enumeration; thông điệp lỗi xác thực chung chung.
- **Hậu quả:** Kẻ xấu rà soát danh sách email hợp lệ để dò mật khẩu / phishing.
- **Cách sửa:** Thông báo duy nhất "Email hoặc mật khẩu không đúng" cho cả 2 trường hợp, cùng một mã lỗi (401).

Mức độ: **Trung bình**

### Lỗi 12 - CORS `Allow-Origin: *` kèm `Allow-Credentials: true`

- **Vị trí:** Mục 1 CORS.
- **Mô tả:** Cấu hình không hợp lệ theo spec CORS; trình duyệt sẽ từ chối khi credentials mode là include. Kèm đó chỉ khai báo `GET, POST`.
- **Nguyên tắc vi phạm:** CORS spec (không được dùng `*` cùng credentials); chỉ cho phép origin tin cậy cụ thể (`https://admin.example.edu.vn`).
- **Hậu quả:** Frontend thật ở origin khác bị trình duyệt chặn hoặc, nếu được chấp nhận ở cấu hình khác, mở cửa cho mọi website gọi API với cookie người dùng (CSRF-style đọc dữ liệu).
- **Cách sửa:** `Access-Control-Allow-Origin: https://admin.example.edu.vn`, echo đúng origin trong allowlist, khai báo đủ methods (`GET, POST, PUT, PATCH, DELETE, OPTIONS`), `Access-Control-Allow-Headers: Authorization, Content-Type`, allow credentials nếu thật sự cần.

Mức độ: **Cao**

### Lỗi 13 - "Vì CORS chặn PUT nên chuyển sửa/xóa sang GET và POST"

- **Vị trí:** Mục 1 CORS, #6 (chấp nhận cả PUT lẫn POST), #7 xóa bằng GET.
- **Mô tả:** Đổi method để né CORS thay vì cấu hình CORS đúng. Xóa user bằng `GET /api/deleteUser/5`.
- **Nguyên tắc vi phạm:** Uniform Interface: GET phải safe, không thay đổi trạng thái; method đúng nghĩa CRUD; sửa nguyên nhân sai (CORS cấu hình thiếu method).
- **Hậu quả:** GET xóa user có thể được preload/trigger bởi `<img src=...>` hoặc bot crawler; URL có thể bị cache; mất idempotency và ngữ nghĩa; API khó bảo trì.
- **Cách sửa:** Giữ `DELETE /users/{id}`, `PUT/PATCH /users/{id}`; cấu hình CORS cho phép các method này (xem Lỗi 12).

Mức độ: **Nghiêm trọng**

## B. Lỗi URI và semantics REST

### Lỗi 14 - URI dùng động từ (verb) và naming không nhất quán

- **Vị trí:** `getAllUsers`, `getUserById`, `createUser`, `deleteUser`, `searchUser`, `addRoleToUser`, `removeRoleFromUser`, `getPermissionList`, `Roles/getPermissions`.
- **Mô tả:** URI mang động từ; viết hoa thường lẫn lộn (`Roles`, `Email`, `RoleName`, `LastLogin`); snake_case lẫn camelCase trong JSON.
- **Nguyên tắc vi phạm:** REST Uniform Interface: URI là danh từ số nhiều chỉ tài nguyên (`/users`, `/roles`); method thể hiện hành động; quy ước đặt tên nhất quán (lowercase, kebab-case cho URI, camelCase cho JSON).
- **Hậu quả:** API không đoán được, mỗi endpoint một kiểu; client khó viết chung một HTTP client; không tận dụng được cache và semantics của method.
- **Cách sửa:** `/users`, `/users/{id}`, `/users/{id}/roles`, `/roles/{id}/permissions`, `/permissions`, `/audit-logs`; đồng bộ camelCase toàn bộ JSON.

Mức độ: **Cao**

### Lỗi 15 - ID nằm trong query thay vì path

- **Vị trí:** #4 `getUserById?id=5`, #19 `userRoles?userId=5`, #15 body `{userId, roleName}`.
- **Mô tả:** Định danh tài nguyên bằng query param thay vì path segment.
- **Nguyên tắc vi phạm:** Path xác định tài nguyên, query chỉ để lọc/sắp xếp/phân trang; HATEOAS/hierarchy `/users/{id}/roles`.
- **Hậu quả:** Cấu trúc tài nguyên phẳng, không phân cấp; cache key khó; URI không tự diễn tả quan hệ (user có roles nào).
- **Cách sửa:** `GET /users/5`, `GET /users/5/roles`, `POST /users/5/roles` body `{roleId}`.

Mức độ: **Trung bình**

### Lỗi 16 - Mọi response đều HTTP 200 kể cả lỗi

- **Vị trí:** Mục 1 "Tất cả API đều trả về HTTP 200", #1 sai email/sai mật khẩu, #4 không tìm thấy.
- **Mô tả:** Thành công hay thất bại phân biệt bằng trường trong body; lỗi hệ thống thì 500 với stack trace.
- **Nguyên tắc vi phạm:** Mã trạng thái HTTP là hợp đồng (RFC 9110); status đúng: 201 tạo, 204 xóa, 400 validate, 401/403 xác thực phân quyền, 404 không thấy, 409 xung đột, 429 rate limit.
- **Hậu quả:** Frontend phải parse body để biết lỗi; monitoring/cache/CDN không phân biệt được; interceptor chung không viết được; mã 200 lỗi có thể bị cache nhầm.
- **Cách sửa:** Trả mã trạng thái đúng kèm error body thống nhất (xem Lỗi 18).

Mức độ: **Cao**

## C. Lỗi dữ liệu, validation và lỗi hệ thống

### Lỗi 17 - Trả stack trace, câu SQL, mã lỗi MySQL cho client

- **Vị trí:** #5 tạo user: `error: "ER_DUP_ENTRY..."`, `stack`, `sql: "INSERT INTO users ..."`; thiếu email: `Cannot read properties of undefined`.
- **Mô tả:** Lỗi hệ thống nội bộ và chi tiết schema/database bị đẩy thẳng ra client.
- **Nguyên tắc vi phạm:** Yêu cầu phi chức năng: "không làm lộ thông tin nội bộ"; error handling tập trung.
- **Hậu quả:** Lộ schema, driver, cấu trúc bảng, đường dẫn server; kẻ xấu lợi dụng để dò SQL injection; trải nghiệm người dùng tệ.
- **Cách sửa:** Bắt lỗi ở middleware chung: log đầy đủ phía server (request id), trả client body lỗi chuẩn `{code, message, details?}`; 409 với mã `EMAIL_TAKEN` cho trùng email, 400 với mã `VALIDATION_FAILED` cho thiếu trường.

Mức độ: **Nghiêm trọng**

### Lỗi 18 - Không có cấu trúc lỗi thống nhất

- **Vị trí:** Toàn spec: `status: fail`, `success: false`, `result: "ok"`, `{error}`, text/plain, mỗi API một kiểu.
- **Mô tả:** Envelope lỗi tùy từng endpoint; #7 xóa user trả text/plain; #19 trả chuỗi `"manager"` trần trụi.
- **Nguyên tắc vi phạm:** Yêu cầu phi chức năng số 6: thông báo lỗi nhất quán, có mã lỗi cho frontend; JSON UTF-8 thống nhất.
- **Hậu quả:** Frontend phải if/else theo từng API; không thể viết handler lỗi chung; khó map sang mã hiển thị.
- **Cách sửa:** Định nghĩa một error body duy nhất: `{ "error": { "code": "EMAIL_TAKEN", "message": "...", "details": [...], "requestId": "..." } }`; success trả resource trực tiếp, không bọc `{success: true}`.

Mức độ: **Cao**

### Lỗi 19 - Thiếu validation đầu vào và kiểu dữ liệu tùy tiện

- **Vị trí:** #5 `password: "123"` được nhận; `is_active: "1"` là chuỗi; `created_date` "21/10/2026 15:07" định dạng dd/MM/yyyy không chuẩn; `LastLogin` là unix timestamp; `perms` là chuỗi phân cách dấu phẩy; `role` là một trường đơn trên user trong khi nghiệp vụ là nhiều-vai-trò.
- **Mô tả:** Không validate độ dài/độ mạnh mật khẩu, định dạng email; kiểu dữ liệu không nhất quán; quan hệ nhiều-nhiều bị biểu diễn sai.
- **Nguyên tắc vi phạm:** Validate ở server luôn; JSON nên dùng kiểu chuẩn (ISO 8601 cho thời gian, boolean cho trạng thái); mô hình dữ liệu đúng quan hệ.
- **Hậu quả:** Mật khẩu yếu được chấp nhận; parse ngày lỗi; không biểu diễn được user có nhiều vai trò (FR-05) nên #19 mới trả chuỗi `"manager"` thay vì danh sách.
- **Cách sửa:** Mật khẩu tối thiểu (ví dụ 12 ký tự, có chữ hoa/thường/số), email regex, trả 400 `VALIDATION_FAILED` kèm danh sách field errors; `isActive` boolean; `createdAt` ISO 8601 UTC; user nhiều-nhiều role qua bảng trung gian, API trả mảng.

Mức độ: **Cao**

### Lỗi 20 - Không phân trang, trả toàn bộ tập dữ liệu

- **Vị trí:** #3 `getAllUsers` trả 50.000 user; #20 `audit_logs` trả 2 triệu dòng; #10 search không phân trang.
- **Mô tả:** Không có tham số phân trang; FR-03/FR-09 yêu cầu lọc, sắp xếp, phân trang; lọc theo trạng thái viết cứng vào URI (#9) thay vì query.
- **Nguyên tắc vi phạm:** Phân trang bắt buộc với tập lớn (yêu cầu phi chức năng); filter bằng query params (`?status=active&role=manager&q=...&sort=...&page=...&limit=...`).
- **Hậu quả:** Response hàng trăm MB, timeout, tràn bộ nhớ client và server, DoS dễ dàng; không lọc/sắp xếp được theo yêu cầu FR-03.
- **Cách sửa:** Mọi list endpoint: `?page=&limit=&sort=&q=&status=&roleId=&createdFrom=&createdTo=`, trả kèm meta `{page, limit, total, totalPages}`; giới hạn `limit` tối đa; cân nhắc keyset pagination cho audit log.

Mức độ: **Cao**

## D. Lỗi nghiệp vụ RBAC

### Lỗi 21 - Xóa user: xóa cứng, xóa được chính mình, không ghi audit

- **Vị trí:** #7: "Xóa cứng bản ghi... Có thể xóa chính mình".
- **Mô tả:** Vi phạm trực tiếp BR-03 (không tự xóa/tự khóa tài khoản), không khuyến khích soft delete, không đếm/xử lý ràng buộc với dữ liệu liên quan, không ghi audit log (BR-08).
- **Nguyên tắc vi phạm:** BR-03, BR-08; tính toàn vẹn dữ liệu.
- **Hậu quả:** Quản trị viên xóa nhầm chính mình; mất lịch sử dữ liệu, không thể khôi phục; không còn ai biết ai đã xóa (audit).
- **Cách sửa:** Chặn 409 `SELF_DELETE` khi id == người gọi; soft delete (`deletedAt`) hoặc yêu cầu confirm; ghi audit log; cân nhắc giữ dữ liệu cho audit log tham chiếu.

Mức độ: **Nghiêm trọng**

### Lỗi 22 - Xóa role đang được gán cho user, vi phạm BR-06; sửa/xóa role mặc định, vi phạm BR-05; không kiểm soát BR-04

- **Vị trí:** #14: "Xóa luôn role kể cả khi đang có user dùng role này (các user đó sẽ có role trỏ đến role không tồn tại)", 500 với FK error; #12/#13 tạo/sửa role không phân biệt role mặc định.
- **Mô tả:** Xóa role đang dùng chỉ bị chặn ngẫu nhiên bởi khóa ngoại (và trả 500 thay vì 409); không có khái niệm role mặc định của hệ thống không được sửa/xóa; không chặn việc rút hết admin tối cao cuối cùng (BR-04).
- **Nguyên tắc vi phạm:** BR-05, BR-06, BR-04; xử lý xung đột bằng 409 thay vì 500.
- **Hậu quả:** User mồ côi role, mất quyền đột ngột; role mặc định (Admin, Manager, Auditor, Member) bị sửa tập quyền làm hỏng toàn hệ thống phân quyền; hệ thống có thể không còn admin nào đang hoạt động.
- **Cách sửa:** `DELETE /roles/{id}` trả 409 `ROLE_IN_USE` nếu còn user; 403 nếu là role hệ thống (`isSystem: true`); khi gỡ role/quyền khỏi user cuối cùng đang giữ admin tối cao đang hoạt động thì chặn 409 `LAST_SUPER_ADMIN`; mọi thay đổi ghi audit log.

Mức độ: **Nghiêm trọng**

## Bảng tổng hợp

| # | Lỗi | Vị trí | Mức độ |
|---|-----|--------|--------|
| 1 | Phân quyền theo header `X-User-Role` client gửi | Mục 1, code `loadUsers` | Nghiêm trọng |
| 2 | 401 thay vì 403 cho lỗi phân quyền | Code check role | Trung bình |
| 3 | Token trên URL | Toàn spec | Cao |
| 4 | GET mang mật khẩu trên URL | #1 login | Nghiêm trọng |
| 5 | Trả password hash + salt | #1, #3, #4 | Nghiêm trọng |
| 6 | Session trên server + token tĩnh không hết hạn | Mục 1 | Cao |
| 7 | Mass assignment, sửa được role/password, null hóa trường | #6 | Nghiêm trọng |
| 8 | Check role cứng thay vì check quyền, không tách quyền theo chức năng | Toàn spec | Nghiêm trọng |
| 9 | Manager gán được Admin, vi phạm BR-02 | #15 | Nghiêm trọng |
| 10 | Không giới hạn lần sai đăng nhập, vi phạm BR-09 | #1 | Cao |
| 11 | User enumeration qua message lỗi login | #1 | Trung bình |
| 12 | CORS `*` + credentials, thiếu method | Mục 1 | Cao |
| 13 | Đổi sửa/xóa sang GET/POST để né CORS | Mục 1, #6, #7 | Nghiêm trọng |
| 14 | URI động từ, naming không nhất quán | Nhiều endpoint | Cao |
| 15 | ID trong query thay vì path | #4, #15, #19 | Trung bình |
| 16 | HTTP 200 cho cả lỗi | Mục 1, #1, #4 | Cao |
| 17 | Stack trace, SQL, mã lỗi MySQL trả cho client | #5 | Nghiêm trọng |
| 18 | Không có cấu trúc lỗi thống nhất, text/plain | Toàn spec | Cao |
| 19 | Thiếu validation, kiểu dữ liệu sai, sai mô hình nhiều-vai-trò | #5, #19, data model | Cao |
| 20 | Không phân trang, trả toàn bộ 50k user / 2M log | #3, #9, #10, #20 | Cao |
| 21 | Xóa cứng, xóa được chính mình, không audit | #7 | Nghiêm trọng |
| 22 | Xóa role đang dùng, sửa role mặc định, không bảo đảm BR-04 | #12, #13, #14 | Nghiêm trọng |

Tổng: 8 Nghiêm trọng, 7 Cao, 4 Trung bình, 0 Thấp ở danh sách chính; hai điểm phụ (CORS methods thiếu, phân biệt 400/500) đã gộp vào các lỗi liên quan.
