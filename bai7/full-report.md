# Bài tập tình huống Web API: Hệ thống Quản lý Người dùng và Phân quyền theo vai trò (RBAC)

Sinh viên: loegaire, tqt27072006@gmail.com - IT4409 CN Web & DV trực tuyến, HK1 2026-2027

**PHẦN 1: PHÂN TÍCH LỖI THIẾT KẾ API**

Bản đặc tả API của Nhóm 07 vi phạm nghiêm trọng nhiều nguyên tắc kiến trúc RESTful, tiêu chuẩn bảo mật web hiện đại và các yêu cầu nghiệp vụ của hệ thống IAM Portal. Dưới đây là 22 lỗi thiết kế được phân loại theo 4 mức độ: Nghiêm trọng (Critical), Cao (High), Trung bình (Medium) và Thấp (Low). Với mỗi lỗi: vị trí, mô tả, nguyên tắc bị vi phạm, hậu quả, cách sửa, mức độ.

**REV-01 [Nghiêm trọng]**

**Vị trí:** Mục 1 (Phân quyền) và Mục 4 (Code mẫu loadUsers).

**Mô tả:** Backend tin tưởng hoàn toàn header X-User-Role do client tự gửi (lấy từ localStorage sau khi login), không xác thực lại token và quyền trên server. Frontend chỉ "ẩn nút quản trị" cho user thường, coi đó là biện pháp bảo vệ.

**Nguyên tắc vi phạm:** Broken Access Control (OWASP API1/API5), Zero Trust, server-side authorization.

**Hậu quả:** Leo thang đặc quyền toàn diện: bất kỳ ai chỉ cần curl -H "X-User-Role: admin" là gọi được mọi API quản trị. Nút ẩn trên frontend không phải cơ chế bảo vệ, chỉ là UI.

**Cách sửa:** Server xác thực Bearer JWT ở backend, trích xuất userId từ token hợp lệ, truy vấn vai trò/quyền trực tiếp từ DB hoặc cache (Redis); tuyệt đối không đọc vai trò từ header/body do client gửi.

**REV-02 [Nghiêm trọng]**

**Vị trí:** Mục 1 (Địa chỉ server http://iam-app.com/api/), Mục 3 (#1 login, #2, #3, #4, #7) và Mục 4.

**Mô tả:** Dùng giao thức HTTP thuần (không mã hóa) và truyền token xác thực qua query string (?token=a1b2c3d4).

**Nguyên tắc vi phạm:** Bảo mật truyền tải (HTTPS bắt buộc theo yêu cầu phi chức năng), Confidentiality, RFC 6750 (Bearer token phải nằm trong header Authorization).

**Hậu quả:** Mật khẩu và token bị nghe lén qua mạng (MITM); token nằm vĩnh viễn trong access log của web server, proxy, lịch sử trình duyệt và header Referer khi trang tải tài nguyên ngoài.

**Cách sửa:** Bắt buộc HTTPS/TLS 1.2+ tại https://api.iam.example.edu.vn; truyền token qua header Authorization: Bearer <token>, loại bỏ hoàn toàn ?token= khỏi URL.

**REV-03 [Nghiêm trọng]**

**Vị trí:** Mục 2 (Cấu trúc User), Mục 3 (#1 login, #3 getAllUsers, #10 searchUser).

**Mô tả:** Trả về trường password (chuỗi hash bcrypt) và salt trong response của API đăng nhập, lấy danh sách user (50.000 bản ghi) và tìm kiếm user.

**Nguyên tắc vi phạm:** Data Exposure, Principle of Least Privilege, data minimization trong thiết kế DTO.

**Hậu quả:** Lộ thông tin nhạy cảm giúp kẻ tấn công brute-force offline mật khẩu của toàn bộ người dùng, kể cả tài khoản root/admin. Hash bcrypt có chi phí 2^10 nhưng vẫn bị dò được với phần cứng GPU hiện đại.

**Cách sửa:** Loại bỏ tuyệt đối password và salt khỏi mọi DTO/serializer trả về client; tách bạch User entity (server-side) và UserDTO (public fields: id, userName, fullName, email, status, createdAt).

**REV-04 [Nghiêm trọng]**

**Vị trí:** Mục 3 (#1 Đăng nhập: GET /api/login?email=...&password=S3cure!Passw0rd).

**Mô tả:** Dùng phương thức GET cho API đăng nhập (thao tác thay đổi trạng thái: tạo phiên, tăng bộ đếm sai, ghi log) và truyền mật khẩu dạng plaintext trên URL.

**Nguyên tắc vi phạm:** HTTP method semantics (GET phải safe/idempotent); bảo mật thông tin định danh; mật khẩu không bao giờ nằm trên URL.

**Hậu quả:** Mật khẩu thô bị ghi lại trong server logs, browser history, proxy logs, có thể bị HTTP cache lưu lại; mở đường cho ghi lại mật khẩu ở mọi điểm trung gian.

**Cách sửa:** Chuyển sang POST /api/v1/auth/login với email và password nằm trong JSON request body, chỉ qua HTTPS.

**REV-05 [Nghiêm trọng]**

**Vị trí:** Mục 3 (#6 Cập nhật user: UPDATE users SET ? WHERE id = body.id).

**Mô tả:** Mass assignment: ghi đè toàn bộ body vào bản ghi user, cho phép user thường tự gửi trường role: "admin" hoặc is_active, password; đồng thời tự động gán null cho các trường không gửi lên; người dùng thường cũng dùng API này để sửa hồ sơ của mình.

**Nguyên tắc vi phạm:** OWASP API3 (Broken Object Property Level Authorization), whitelist field theo quyền, HTTP PATCH/PUT semantics.

**Hậu quả:** Leo thang đặc quyền từ user thường lên admin; tự mở khóa tài khoản; đổi mật khẩu người khác; mất dữ liệu nghiêm trọng (fullName, email... bị null hóa).

**Cách sửa:** Tách riêng PATCH /users/me (chỉ sửa fullName, phone cho người thường) và PATCH /users/{id} (quản trị viên, whitelist user:update fields: fullName, phone, isActive, email); mật khẩu đổi qua endpoint riêng POST /users/{id}/password; server chọn whitelist theo quyền, không spread body vào SQL; trường không gửi giữ nguyên.

**REV-06 [Nghiêm trọng]**

**Vị trí:** Mục 1 (CORS: Access-Control-Allow-Origin: * + Allow-Credentials: true, Allow-Methods: GET, POST).

**Mô tả:** Cấu hình CORS sai chuẩn: dùng wildcard origin cùng credentials, không cho phép các method PUT, PATCH, DELETE, khiến nhóm "chuyển các API sửa/xóa sang GET và POST để chạy được".

**Nguyên tắc vi phạm:** Chuẩn W3C Fetch/CORS (cấm wildcard '*' khi Allow-Credentials là true); nguyên tắc sửa nguyên nhân gốc thay vì chắp vá.

**Hậu quả:** Trình duyệt chặn mọi request có credentials; cấu hình thiếu method khiến nhóm làm sai semantics (GET xóa dữ liệu); nếu được "sửa" theo hướng chấp nhận mọi origin thì mở cửa cho website khác gọi API với cookie người dùng.

**Cách sửa:** Access-Control-Allow-Origin: https://admin.example.edu.vn (echo origin từ allowlist), Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS, Access-Control-Allow-Headers: Authorization, Content-Type, X-Request-ID; giữ nguyên method PUT/PATCH/DELETE đúng nghĩa.

**REV-07 [Cao]**

**Vị trí:** Mục 1 (Đăng nhập: "server lưu thông tin user đang đăng nhập vào biến session trên server (req.session.currentUser)").

**Mô tả:** Lưu trạng thái đăng nhập vào session phía server nhưng lại cấp "token" cho client; hai cơ chế xác thực lẫn lộn; token tĩnh không có thời hạn.

**Nguyên tắc vi phạm:** Stateless (REST); một cơ chế xác thực nhất quán; yêu cầu phi chức năng về kiến trúc.

**Hậu quả:** Khó scale ngang (sticky session), không thu hồi quyền ngay được (vi phạm BR-07), token không bao giờ hết hạn nên bị đánh cắp là dùng được mãi.

**Cách sửa:** Stateless hoàn toàn: Access Token JWT ngắn hạn (15 phút) + Refresh Token (30 ngày, lưu hash, có rotate và revoke); gắn tokenVersion/permsVersion vào JWT, khi thu hồi vai trò/quyền hoặc khóa tài khoản thì tăng version để token cũ bị từ chối ngay (HTTP 401 TOKEN_REVOKED).

**REV-08 [Cao]**

**Vị trí:** Mục 3 (#7 GET /api/deleteUser/5, #17 GET /api/roles/3/users/5/permissions/delete/user_edit) và Mục 1 ("chuyển các API sửa/xóa sang GET và POST").

**Mô tả:** Sử dụng HTTP GET để thực hiện thao tác xóa dữ liệu và thay đổi trạng thái.

**Nguyên tắc vi phạm:** Tính an toàn (Safe) và Idempotent của GET; Uniform Interface.

**Hậu quả:** Crawler, trình prefetch của trình duyệt hoặc CSRF qua thẻ <img src="/api/deleteUser/5"> có thể kích hoạt xóa dữ liệu hàng loạt; GET dễ bị cache; URL có thể được chia sẻ/tự động truy cập lại.

**Cách sửa:** Dùng DELETE /api/v1/users/{userId}, DELETE /api/v1/users/{userId}/roles/{roleId}; sửa/xóa một phần dùng PATCH; cấu hình CORS đúng thay vì đổi method.

**REV-09 [Cao]**

**Vị trí:** Mục 3 (#1 Đăng nhập: phân biệt "Email không tồn tại trong hệ thống" và "Sai mật khẩu"; ghi chú "(Không giới hạn số lần đăng nhập để người dùng không bị phiền)").

**Mô tả:** Thông báo lỗi xác thực tiết lộ tài khoản có tồn tại (user enumeration) và không giới hạn số lần đăng nhập sai.

**Nguyên tắc vi phạm:** Chống user enumeration; BR-09 (sai quá 5 lần trong 15 phút bị tạm chặn); BR-08 (đăng nhập thất bại phải ghi nhật ký).

**Hậu quả:** Kẻ tấn công dò được danh sách email hợp lệ để brute-force mật khẩu/phishing; brute-force không giới hạn.

**Cách sửa:** Trả thông báo chung "Email hoặc mật khẩu không chính xác" (HTTP 401 INVALID_CREDENTIALS) cho cả hai trường hợp; đếm lần sai theo (email, IP), chặn 15 phút sau 5 lần sai (HTTP 429 TOO_MANY_LOGIN_ATTEMPTS kèm Retry-After: 900); ghi Audit Log cho mọi lần sai (BR-08).

**REV-10 [Cao]**

**Vị trí:** Mục 3 (#5 Tạo user: trả {error: "ER_DUP_ENTRY...", stack, sql}; #14 Xóa role: trả lỗi ER_ROW_IS_REFERENCED_2).

**Mô tả:** Trả về HTTP 500 kèm nguyên văn thông báo lỗi SQL (tên bảng, cột, ràng buộc khóa ngoại), stack trace hệ thống và đường dẫn thư mục máy chủ (/srv/iam-app/node_modules/...) khi gặp lỗi nghiệp vụ.

**Nguyên tắc vi phạm:** Error Handling tập trung; Information Exposure; yêu cầu phi chức năng "không làm lộ thông tin nội bộ"; mã trạng thái đúng (lỗi nghiệp vụ phải là 4xx, không phải 500).

**Hậu quả:** Lộ kiến trúc CSDL (MySQL), schema, đường dẫn server; tạo điều kiện cho SQL Injection; client không thể xử lý lỗi có chủ đích (trùng email phải là 409 chứ không phải 500).

**Cách sửa:** Validate đầu vào trước khi gọi DB; bắt ngoại lệ ở middleware tập trung; log đầy đủ phía server kèm requestId; trả về mã chuẩn hóa: 400 VALIDATION_ERROR (thiếu trường), 409 EMAIL_ALREADY_EXISTS (trùng email), 409 ROLE_IN_USE (xóa role đang dùng); 500 chỉ trả thông báo chung.

**REV-11 [Cao]**

**Vị trí:** Mục 3 (#3 getAllUsers trả 50.000 bản ghi, #20 audit_logs trả 2 triệu dòng, #10 searchUser không phân trang).

**Mô tả:** Trả toàn bộ dữ liệu trong một lần gọi, không phân trang, không lọc, không sắp xếp (vi phạm trực tiếp FR-03, FR-09).

**Nguyên tắc vi phạm:** Yêu cầu phi chức năng (bắt buộc phân trang với danh sách lớn); Scalability & Performance.

**Hậu quả:** Tràn bộ nhớ server (OOM), response hàng trăm MB nghẽn băng thông, treo trình duyệt client, dễ bị dùng để DoS; không đáp ứng yêu cầu "tìm theo tên/email, lọc theo trạng thái, theo vai trò, theo khoảng ngày tạo; sắp xếp; phân trang".

**Cách sửa:** Mọi list endpoint bắt buộc ?page=&limit= (mặc định 20, tối đa 100), ?sort=createdAt:desc, bộ lọc ?search=&status=&roleId=&createdFrom=&createdTo=; response kèm pagination metadata; audit log có thể dùng cursor-based (keyset) pagination để quét hiệu quả.

**REV-12 [Cao]**

**Vị trí:** Mục 2 (User có trường role đơn: "role": "manager"; Role có "perms": "user_view,user_add") và Mục 3 (#15, #17, #19).

**Mô tả:** Mô hình dữ liệu sai nghiệp vụ: user chỉ có 1 role (chuỗi đơn) trong khi đề bài yêu cầu nhiều-nhiều; tập quyền lưu chuỗi phân tách dấu phẩy; #17 xóa một quyền khỏi "role của một user" làm ảnh hưởng toàn bộ user khác mang role đó; #19 trả về chuỗi trần "manager" thay vì danh sách vai trò.

**Nguyên tắc vi phạm:** Mô hình RBAC đúng (user : role = N-N, role : permission = N-N); chuẩn hóa dữ liệu; BR-02 đến BR-06.

**Hậu quả:** Không đáp ứng FR-05 (gán/gỡ nhiều vai trò); xóa quyền trên user làm hỏng vai trò cho tất cả người dùng; không tính được quyền hiệu lực.

**Cách sửa:** Thiết kế quan hệ N-N: users - user_roles - roles - role_permissions - permissions (permissions là danh mục cố định); API trả mảng vai trò [{id, code, name}]; quyền hiệu lực = hợp (union) quyền của mọi vai trò; thao tác quyền chỉ trên role, không trên từng user.

**REV-13 [Trung bình]**

**Vị trí:** Mục 1 ("Tất cả API đều trả về HTTP 200 để frontend dễ xử lý") và Mục 3 (toàn bộ API; code check quyền trả 401).

**Mô tả:** Mọi API trả HTTP 200 kể cả khi thất bại, phân biệt qua field success/status trong body; lỗi phân quyền trả 401 thay vì 403.

**Nguyên tắc vi phạm:** Uniform Interface; ngữ nghĩa mã trạng thái HTTP (RFC 9110): 400/401/403/404/409/429; 401 = chưa xác thực, 403 = đã xác thực nhưng thiếu quyền.

**Hậu quả:** Vô hiệu hóa HTTP client interceptor (Axios), CDN/cache, monitoring; frontend phải parse body để biết lỗi; nhầm lẫn 401/403 làm client redirect login sai ngữ cảnh; response 200 với nội dung lỗi có thể bị cache nhầm.

**Cách sửa:** Dùng đúng mã trạng thái: 200 (thành công), 201 (tạo mới, kèm Location), 204 (xóa/thay đổi không trả body), 400, 401, 403, 404, 409, 429, 500.

**REV-14 [Trung bình]**

**Vị trí:** Mục 3 (URI dùng động từ: getAllUsers, getUserById, createUser, deleteUser, searchUser, addRoleToUser, removeRoleFromUser, getPermissionList; #9 lọc trong path: /users/status/active/page/2).

**Mô tả:** URI chứa động từ, viết hoa thường lẫn lộn (Roles, Email, RoleName, LastLogin); lọc/phân trang nhúng cứng vào path thay vì query string.

**Nguyên tắc vi phạm:** Quy tắc URI RESTful: danh từ số nhiều, chữ thường, kebab-case; path định danh tài nguyên; query cho lọc/sắp xếp/phân trang.

**Hậu quả:** URI rời rạc, không kết hợp được nhiều bộ lọc; mỗi endpoint một kiểu, không đoán được; khó cache và bảo trì.

**Cách sửa:** /users, /users/{userId}, /users/{userId}/roles, /roles/{roleId}/permissions, /permissions, /audit-logs; method thể hiện hành động; query string cho lọc: /users?search=an&status=ACTIVE&page=2.

**REV-15 [Trung bình]**

**Vị trí:** Mục 3 (#4 getUserById?id=5, #15 body {userId, roleName}, #19 userRoles?userId=5).

**Mô tả:** Định danh tài nguyên bằng query param hoặc body thay vì path segment; gán role qua roleName (tên có thể đổi) thay vì roleId.

**Nguyên tắc vi phạm:** Path định danh tài nguyên; quan hệ phân cấp /users/{userId}/roles; tham chiếu bằng định danh bất biến.

**Hậu quả:** Cấu trúc phẳng, không diễn tả quan hệ; roleName đổi tên làm gãy API; cache key khó.

**Cách sửa:** GET /users/{userId}, POST /users/{userId}/roles với body {"roleId": "..."}, GET /users/{userId}/roles.

**REV-16 [Trung bình]**

**Vị trí:** Mục 2 và Mục 3 (payload lẫn lộn PascalCase: ID, Email, RoleName, LastLogin; snake_case: is_active, role_id; camelCase: fullName, userId; khoảng trắng: "user name", "created date"; perms là chuỗi phân tách phẩy).

**Mô tả:** Quy ước đặt tên trường JSON không nhất quán, kiểu dữ liệu tùy tiện (is_active là chuỗi "1", ngày dd/MM/yyyy, LastLogin là unix timestamp).

**Nguyên tắc vi phạm:** JSON naming convention nhất quán; kiểu dữ liệu chuẩn; validate ở server.

**Hậu quả:** Lỗi parse, khó tích hợp frontend, sai sót khi truy xuất; mật khẩu "123" được chấp nhận (không validate độ mạnh).

**Cách sửa:** Thống nhất camelCase cho JSON; boolean cho trạng thái; ISO 8601 UTC cho thời gian; mảng JSON cho danh sách quyền; validate mật khẩu (tối thiểu 12 ký tự, chữ hoa/thường/số), email, bắt lỗi 400 VALIDATION_ERROR kèm details từng trường.

**REV-17 [Trung bình]**

**Vị trí:** Mục 3 (#7 Xóa user trả text/plain "Xóa thành công"; #19 trả chuỗi "manager"; #10 trả {result: [...]} bọc khác; #12 trả {success: true}).

**Mô tả:** Cấu trúc response thành công và lỗi không đồng nhất: {status, token}, {success, data}, {result}, mảng trần, text/plain.

**Nguyên tắc vi phạm:** Content-Type: application/json; charset=utf-8 thống nhất (yêu cầu phi chức năng); cấu trúc lỗi nhất quán có mã lỗi.

**Hậu quả:** Frontend viết parse riêng từng endpoint; code mẫu gọi res.json() trên API #7 trả text/plain sẽ văng SyntaxError; không xử lý được mã lỗi.

**Cách sửa:** Chuẩn hóa: thành công {data: {...}} hoặc {data: [...], pagination: {...}}; lỗi {error: {code, message, details, timestamp, traceId}}; mọi response đều application/json.

**REV-18 [Trung bình]**

**Vị trí:** Mục 3 (#4 getUserById dùng cho cả trang "Hồ sơ của tôi": frontend truyền id của user đang đăng nhập; mọi user đã đăng nhập đều gọi được).

**Mô tả:** API lấy thông tin user cho phép mọi user đã đăng nhập xem chi tiết bất kỳ ai; trang hồ sơ cá nhân dựa vào id truyền lên, không có endpoint /me riêng.

**Nguyên tắc vi phạm:** Broken Object Level Authorization (OWASP API1); IDOR; tách tài nguyên /me cho chủ sở hữu.

**Hậu quả:** Rò rỉ dữ liệu cá nhân toàn bộ hệ thống (kết hợp với REV-03 là lộ cả password hash); user thường dùng id người khác để dò dữ liệu.

**Cách sửa:** GET /users/me riêng cho hồ sơ bản thân; GET /users/{userId} yêu cầu quyền users:read; kiểm tra ownership khi cần.

**REV-19 [Thấp]**

**Vị trí:** Mục 2 (User), Mục 3 (#3, #4).

**Mô tả:** API getAllUsers trả cả các trường hệ thống nhạy cảm khác (failed_attempts, locked_until...) và không có tham số chọn trường (field selection).

**Nguyên tắc vi phạm:** Data minimization; thiết kế DTO theo use case.

**Hậu quả:** Response phình to, lộ thông tin vận hành nội bộ.

**Cách sửa:** DTO riêng cho list (ít trường) và detail (đầy đủ trường công khai); không bao giờ trả trường nội bộ.

**REV-20 [Thấp]**

**Vị trí:** Mục 1 (Đăng nhập: token "a1b2c3d4" chuỗi 8 ký tự).

**Mô tả:** Token không có entropy đủ lớn, dạng chuỗi ngắn dễ đoán, không có cấu trúc, không hết hạn.

**Nguyên tắc vi phạm:** Độ mạnh định danh phiên (session token entropy >= 128 bit); JWT có exp, iat, jti.

**Hậu quả:** Token đoán được/brute-force được; bị đánh cắp thì dùng vĩnh viễn.

**Cách sửa:** JWT ký bằng RS256 (hoặc HS256 với secret mạnh), chứa sub, roles, tokenVersion, exp (15 phút), jti; refresh token chuỗi 256-bit random, lưu hash, rotate mỗi lần dùng.

**REV-21 [Thấp]**

**Vị trí:** Mục 1 (#2 Đăng xuất: GET /api/logout?token=a1b2c3d4).

**Mô tả:** Đăng xuất dùng GET (thay đổi trạng thái phiên) và chỉ "xóa" phía client nếu có; không thu hồi token ở server.

**Nguyên tắc vi phạm:** GET phải safe; đăng xuất phải vô hiệu hóa phiên/token ở server.

**Hậu quả:** Token vẫn hợp lệ sau logout, dùng tiếp được (kết hợp token không hết hạn ở REV-20 thì nguy hiểm hơn).

**Cách sửa:** POST /auth/logout với refresh token trong body; server đưa jti của token vào blacklist (Redis, TTL = thời hạn còn lại) hoặc tăng tokenVersion; xóa refresh token.

**REV-22 [Thấp]**

**Vị trí:** Mục 4 (Code mẫu: fetch(...).then(res => res.json()).then(data => {alert("Đã xóa"); removeRowFromTable(id);}).

**Mô tả:** Frontend không kiểm tra mã trạng thái HTTP, không xử lý lỗi network, không xử lý body lỗi; coi mọi response là thành công.

**Nguyên tắc vi phạm:** Xử lý lỗi đầy đủ ở client; tôn trọng hợp đồng API.

**Hậu quả:** Giao diện hiển thị "Đã xóa" sai ngay cả khi server từ chối (403) hoặc lỗi (500); removeRowFromTable xóa dòng trên UI trong khi dữ liệu thật vẫn còn.

**Cách sửa:** Kiểm tra res.ok / mã trạng thái; bắt lỗi và hiển thị thông điệp từ error.message của body chuẩn; cập nhật UI chỉ sau khi xác nhận thành công.

**PHẦN 2: ĐẶC TẢ THIẾT KẾ HỆ THỐNG WEB API**

**1. Danh sách Tài nguyên và Sơ đồ Quan hệ**

Dựa trên yêu cầu nghiệp vụ của IAM Portal, hệ thống được mô hình hóa thành 6 tài nguyên chính (Resources) và các tài nguyên liên kết nhằm đảm bảo chuẩn hóa dữ liệu và tuân thủ kiến trúc RESTful:

| Tài nguyên | URI chính | Mô tả |
| :---- | :---- | :---- |
| Auth / Session (Phiên xác thực) | /auth/login, /auth/refresh, /auth/logout | Quản lý vòng đời xác thực: cấp phát Access Token (JWT 15 phút), luân chuyển Refresh Token (lưu hash trong DB/Redis để hỗ trợ thu hồi tức thì) và đăng xuất. |
| User (Người dùng) | /users, /users/{userId}, /users/me | Tài khoản người dùng: id (UUID), email (duy nhất, BR-01), userName, fullName, phone, status (ACTIVE | LOCKED), createdAt, updatedAt, lastLoginAt. |
| Role (Vai trò) | /roles, /roles/{roleId} | Nhóm quyền theo chức năng nghiệp vụ: id (UUID), code (duy nhất, ví dụ SUPER_ADMIN), name, description, isSystem (cờ bảo vệ vai trò mặc định theo BR-05), createdAt. |
| Permission (Quyền hạn) | /permissions | Danh mục quyền nguyên tử cố định của hệ thống (chỉ đọc, FR-08): code (ví dụ users:read), name, module, description. |
| User-Role (Gán vai trò) | /users/{userId}/roles, /users/{userId}/roles/{roleId}, /users/{userId}/effective-permissions | Tài nguyên quan hệ N-N giữa User và Role; hỗ trợ gán/gỡ vai trò và tính toán tập quyền hiệu lực (hợp của tất cả quyền thuộc các vai trò của user). |
| Role-Permission (Tập quyền) | /roles/{roleId}/permissions, /roles/{roleId}/users | Quan hệ N-N giữa Role và Permission; xem danh sách user đang mang một vai trò (FR-07). |
| Audit Log (Nhật ký kiểm toán) | /audit-logs | Bản ghi bất biến (append-only) lưu vết mọi thao tác thay đổi dữ liệu và đăng nhập thất bại (BR-08): id, actorId, action, targetType, targetId, metadata, ipAddress, createdAt. |

Sơ đồ quan hệ thực thể:

```
USERS 1 ---- N USER_ROLES N ---- 1 ROLES 1 ---- N ROLE_PERMISSIONS N ---- 1 PERMISSIONS
  |                                                                               |
  +--------------------- 1:N AUDIT_LOGS (actorId) --------------------------------+
```

- user : role = nhiều-nhiều qua bảng user_roles (assigned_by, assigned_at).
- role : permission = nhiều-nhiều qua bảng role_permissions.
- Quyền hiệu lực của user = hợp (union) quyền của mọi vai trò user đang giữ.
- Refresh tokens lưu riêng (user_id, token_hash, expires_at, revoked_at) để hỗ trợ thu hồi.

**2. Quy ước chung (URI, Method, JSON, Lỗi, Phân trang, Header)**

| Hạng mục | Quy ước |
| :---- | :---- |
| Base URL | https://api.iam.example.edu.vn/api/v1 (bắt buộc HTTPS/TLS 1.2+, không hỗ trợ HTTP thuần). |
| Quy tắc URI | Danh từ số nhiều, chữ thường, kebab-case (/users, /audit-logs); không động từ trong URI; tối đa 2 cấp lồng nhau /users/{userId}/roles; hành động trạng thái đặc thù dùng sub-resource: POST /users/{userId}/lock, POST /users/{userId}/unlock. |
| HTTP Methods | GET: đọc (safe, idempotent). POST: tạo mới hoặc hành động (non-idempotent). PUT: thay thế toàn bộ tập hợp, ví dụ PUT /roles/{roleId}/permissions (idempotent). PATCH: cập nhật một phần. DELETE: xóa/gỡ liên kết (idempotent). |
| Định dạng JSON | Content-Type: application/json; charset=utf-8; tên trường camelCase (fullName, createdAt); ID là UUID v4 (tránh lộ số lượng bản ghi như auto-increment); thời gian ISO 8601 UTC (2026-11-30T14:00:00Z); trạng thái boolean. |
| Response thành công | Đơn lẻ: {"data": {...}}. Danh sách: {"data": [...], "pagination": {...}}. Xóa: HTTP 204 No Content, không body. Tạo: HTTP 201 kèm header Location. |
| Response lỗi (thống nhất) | {"error": {"code": "BUSINESS_RULE_VIOLATION", "message": "Thông báo tiếng Việt", "details": [{"field": "email", "reason": "Email đã tồn tại"}], "timestamp": "2026-11-30T13:54:00Z", "traceId": "req-9f8e7d6c"}}. 5xx chỉ trả thông báo chung, không lộ stack/SQL. |
| Phân trang, lọc, sắp xếp | ?page=1&limit=20 (mặc định limit=20, tối đa 100); ?sort=createdAt:desc,fullName:asc; ?search=an&status=ACTIVE&roleId=...&createdFrom=...&createdTo=...; audit log hỗ trợ cursor (?after=<id>). |
| Headers chuẩn | Authorization: Bearer <access_token> (bắt buộc cho API xác thực); Accept: application/json; X-Request-ID: <uuid> (client tùy chọn, server trả X-Trace-ID). |
| Hiệu lực tức thì (BR-07) | JWT 15 phút chứa userId + tokenVersion. Khi thu hồi vai trò/quyền hoặc khóa tài khoản, server tăng tokenVersion trong Redis/DB. Middleware đối chiếu: lệch thì từ chối ngay (401 TOKEN_REVOKED), buộc client gọi /auth/refresh để nhận quyền mới. |

**3. Danh mục Quyền và Ma trận Vai trò - Quyền mặc định**

Hệ thống định nghĩa 12 quyền nguyên tử cố định (FR-08) chia theo 4 phân hệ, cùng 4 vai trò mặc định khởi tạo sẵn (isSystem: true, bảo vệ theo BR-05):

| Quyền | Mô tả | Quản trị viên | Quản lý người dùng | Kiểm toán viên | Thành viên |
| :---- | :---- | :---- | :---- | :---- | :---- |
| profile:read | Xem hồ sơ cá nhân và quyền hiệu lực | Có | Có | Có | Có |
| profile:update | Cập nhật thông tin cá nhân, đổi mật khẩu | Có | Có | Có | Có |
| users:read | Xem danh sách và chi tiết người dùng | Có | Có | Có | Không |
| users:create | Tạo tài khoản người dùng mới | Có | Có | Không | Không |
| users:update | Cập nhật thông tin tài khoản người dùng | Có | Có | Không | Không |
| users:lock | Khóa và mở khóa tài khoản | Có | Có | Không | Không |
| users:delete | Xóa tài khoản người dùng | Có | Không | Không | Không |
| users:assign-roles | Gán/gỡ vai trò (trong phạm vi quyền, BR-02) | Có | Có | Không | Không |
| roles:read | Xem vai trò, chi tiết vai trò, danh mục quyền | Có | Có | Có | Không |
| roles:manage | Tạo/cập nhật/xóa vai trò tùy chỉnh | Có | Không | Không | Không |
| roles:assign-permissions | Cập nhật tập quyền cho vai trò | Có | Không | Không | Không |
| audit-logs:read | Xem và tra cứu nhật ký kiểm toán | Có | Không | Có | Không |

Giới hạn xuyên vai trò: Quản lý người dùng chỉ gán/gỡ vai trò có tập quyền là tập con của quyền hiệu lực của chính mình (BR-02), không gán/gỡ được SUPER_ADMIN; không ai tự xóa/tự khóa/tự gỡ vai trò của mình (BR-03); luôn giữ ít nhất một quản trị viên tối cao đang hoạt động (BR-04); vai trò mặc định không xóa và không sửa tập quyền (BR-05).

**4. Bảng Tổng hợp Endpoint**

| # | Method | URI | Mô tả | Quyền yêu cầu | Thành công |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 01 | POST | /auth/login | Đăng nhập bằng email, mật khẩu (FR-01) | Public | 200 OK |
| 02 | POST | /auth/refresh | Cấp lại Access Token từ Refresh Token (FR-01) | Public (cần Refresh Token) | 200 OK |
| 03 | POST | /auth/logout | Đăng xuất, thu hồi Refresh Token (FR-01) | Authenticated | 204 No Content |
| 04 | GET | /users/me | Xem hồ sơ cá nhân, vai trò, quyền hiệu lực (FR-02) | profile:read | 200 OK |
| 05 | PATCH | /users/me | Cập nhật họ tên, số điện thoại cá nhân (FR-02) | profile:update | 200 OK |
| 06 | PUT | /users/me/password | Đổi mật khẩu của bản thân (FR-02) | Authenticated | 204 No Content |
| 07 | GET | /users | Danh sách người dùng: tìm kiếm, lọc, sắp xếp, phân trang (FR-03) | users:read | 200 OK |
| 08 | POST | /users | Tạo mới tài khoản người dùng (FR-04) | users:create | 201 Created |
| 09 | GET | /users/{userId} | Chi tiết một người dùng (FR-04) | users:read | 200 OK |
| 10 | PATCH | /users/{userId} | Cập nhật thông tin người dùng (FR-04) | users:update | 200 OK |
| 11 | DELETE | /users/{userId} | Xóa tài khoản (FR-04, BR-03, BR-04) | users:delete | 204 No Content |
| 12 | POST | /users/{userId}/lock | Khóa tài khoản (FR-04, BR-03, BR-04, BR-07) | users:lock | 200 OK |
| 13 | POST | /users/{userId}/unlock | Mở khóa tài khoản (FR-04) | users:lock | 200 OK |
| 14 | GET | /users/{userId}/roles | Vai trò của một người dùng (FR-05) | users:read | 200 OK |
| 15 | POST | /users/{userId}/roles | Gán vai trò cho người dùng (FR-05, BR-02) | users:assign-roles | 201 Created |
| 16 | DELETE | /users/{userId}/roles/{roleId} | Gỡ vai trò khỏi người dùng (FR-05, BR-03, BR-04) | users:assign-roles | 204 No Content |
| 17 | GET | /users/{userId}/effective-permissions | Quyền hiệu lực tổng hợp (FR-05) | users:read | 200 OK |
| 18 | GET | /roles | Danh sách vai trò (FR-06) | roles:read | 200 OK |
| 19 | POST | /roles | Tạo vai trò tùy chỉnh (FR-06, BR-01) | roles:manage | 201 Created |
| 20 | GET | /roles/{roleId} | Chi tiết vai trò kèm quyền (FR-06, FR-07) | roles:read | 200 OK |
| 21 | PATCH | /roles/{roleId} | Cập nhật tên, mô tả vai trò (FR-06, BR-05) | roles:manage | 200 OK |
| 22 | DELETE | /roles/{roleId} | Xóa vai trò tùy chỉnh (FR-06, BR-05, BR-06) | roles:manage | 204 No Content |
| 23 | PUT | /roles/{roleId}/permissions | Cập nhật tập quyền của vai trò (FR-07, BR-02, BR-05) | roles:assign-permissions | 200 OK |
| 24 | GET | /roles/{roleId}/users | Người dùng đang mang vai trò (FR-07) | roles:read + users:read | 200 OK |
| 25 | GET | /permissions | Danh mục quyền cố định (FR-08) | roles:read | 200 OK |
| 26 | GET | /audit-logs | Nhật ký kiểm toán: lọc, phân trang (FR-09) | audit-logs:read | 200 OK |

**5. Đặc tả Chi tiết 10 Endpoint Trọng tâm**

10 endpoint dưới đây gồm đầy đủ 6 endpoint bắt buộc theo đề bài (đăng nhập, danh sách người dùng có lọc + phân trang, tạo người dùng, gán vai trò cho người dùng, cập nhật quyền của vai trò, xóa vai trò) và 4 endpoint quan trọng khác (đổi token, hồ sơ cá nhân, khóa tài khoản, nhật ký kiểm toán). Mỗi endpoint có ví dụ request, response thành công và tất cả lỗi có thể xảy ra.

**5.1. Đăng nhập hệ thống (Bắt buộc - FR-01, BR-08, BR-09)**

**Định tuyến:** POST /api/v1/auth/login | Quyền: Public | Ghi Audit Log khi thất bại

Ví dụ Request:

```
POST /api/v1/auth/login HTTP/1.1
Host: api.iam.example.edu.vn
Content-Type: application/json

{"email": "an.nguyen@example.edu.vn", "password": "S3cure!Password2026"}
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC...",
    "refreshToken": "rt_8f9a2c4e1b7d3a6f0e5c8b2a1d4f7e9c",
    "tokenType": "Bearer",
    "expiresIn": 900,
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "email": "an.nguyen@example.edu.vn",
      "fullName": "Nguyễn Văn An",
      "roles": [{"id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "code": "USER_MANAGER", "name": "Quản lý người dùng"}],
      "effectivePermissions": ["profile:read", "profile:update", "users:read", "users:create", "users:update", "users:lock", "users:assign-roles", "roles:read"]
    }
  }
}
```

Tất cả lỗi có thể xảy ra:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | VALIDATION_ERROR | Thiếu email/password hoặc định dạng email không hợp lệ. |
| 401 Unauthorized | INVALID_CREDENTIALS | Email không tồn tại hoặc mật khẩu sai (thông báo chung, không tiết lộ trường nào sai; tăng bộ đếm sai, ghi Audit Log theo BR-08). |
| 403 Forbidden | ACCOUNT_LOCKED | Tài khoản đang ở trạng thái LOCKED bởi quản trị viên (BR-09). |
| 429 Too Many Requests | TOO_MANY_LOGIN_ATTEMPTS | Sai quá 5 lần trong 15 phút; tạm chặn (BR-09); kèm header Retry-After: 900. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi kết nối CSDL hoặc dịch vụ ký JWT; body chỉ có thông báo chung + traceId. |

**5.2. Xem danh sách người dùng có lọc và phân trang (Bắt buộc - FR-03)**

**Định tuyến:** GET /api/v1/users | Quyền yêu cầu: users:read

Ví dụ Request:

```
GET /api/v1/users?search=nguyen&status=ACTIVE&roleId=7c9e6679-7425-40de-944b-e07fc1f90ae7&createdFrom=2026-01-01T00:00:00Z&createdTo=2026-11-30T23:59:59Z&sort=createdAt:desc&page=1&limit=20 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "email": "an.nguyen@example.edu.vn",
      "userName": "an.nguyen",
      "fullName": "Nguyễn Văn An",
      "phone": "0912345678",
      "status": "ACTIVE",
      "roles": [{"id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "code": "USER_MANAGER", "name": "Quản lý người dùng"}],
      "createdAt": "2026-09-15T08:30:00Z",
      "lastLoginAt": "2026-11-30T10:15:00Z"
    }
  ],
  "pagination": {"page": 1, "limit": 20, "totalItems": 42, "totalPages": 3}
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | INVALID_QUERY_PARAMETER | page < 1, limit > 100, status không thuộc [ACTIVE, LOCKED], createdFrom > createdTo, sort field không hợp lệ. |
| 401 Unauthorized | UNAUTHENTICATED | Thiếu header Authorization, token hết hạn hoặc đã bị thu hồi (tokenVersion lệch, BR-07). |
| 403 Forbidden | FORBIDDEN | Không có quyền users:read. |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt 300 requests/phút/user trên API đọc; kèm Retry-After. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi truy vấn CSDL. |

**5.3. Tạo mới người dùng (Bắt buộc - FR-04, BR-01, BR-02, BR-08)**

**Định tuyến:** POST /api/v1/users | Quyền yêu cầu: users:create | Ghi Audit Log

Ví dụ Request:

```
POST /api/v1/users HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "email": "cuong.le@example.edu.vn",
  "password": "Init@Password2026",
  "fullName": "Lê Mạnh Cường",
  "phone": "0987654321",
  "roleIds": ["3fa85f64-5717-4562-b3fc-2c963f66afa6"]
}
```

Response thành công (201 Created, kèm Location: /api/v1/users/{id}):

```
HTTP/1.1 201 Created
Location: https://api.iam.example.edu.vn/api/v1/users/9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
Content-Type: application/json; charset=utf-8

{
  "data": {
    "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "cuong.le@example.edu.vn",
    "fullName": "Lê Mạnh Cường",
    "phone": "0987654321",
    "status": "ACTIVE",
    "roles": [{"id": "3fa85f64-5717-4562-b3fc-2c963f66afa6", "code": "MEMBER", "name": "Thành viên"}],
    "createdAt": "2026-11-30T13:55:00Z"
  }
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | VALIDATION_ERROR | Thiếu trường bắt buộc (email, password, fullName), email sai định dạng, mật khẩu yếu (dưới 12 ký tự, thiếu chữ hoa/thường/số), userName rỗng hoặc roleIds không phải mảng UUID. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ hoặc hết hạn. |
| 403 Forbidden | FORBIDDEN / PRIVILEGE_ESCALATION_DENIED | Không có users:create; hoặc gán vai trò chứa quyền mình không có (BR-02). |
| 409 Conflict | EMAIL_ALREADY_EXISTS / USERNAME_ALREADY_EXISTS | Email hoặc userName đã tồn tại (BR-01). |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt 60 requests/phút/user trên API ghi. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi hệ thống khi lưu trữ. |

Mật khẩu được băm bcrypt (cost 12) trước khi lưu; không bao giờ lưu/gửi lại dạng gốc. Ghi Audit Log USER_CREATED.

**5.4. Gán vai trò cho người dùng (Bắt buộc - FR-05, BR-02, BR-07, BR-08)**

**Định tuyến:** POST /api/v1/users/{userId}/roles | Quyền yêu cầu: users:assign-roles | Ghi Audit Log

Ví dụ Request:

```
POST /api/v1/users/9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d/roles HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
Content-Type: application/json

{"roleId": "7c9e6679-7425-40de-944b-e07fc1f90ae7"}
```

Response thành công (201 Created):

```
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
  "data": {
    "userId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "role": {"id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "code": "USER_MANAGER", "name": "Quản lý người dùng"},
    "assignedBy": "550e8400-e29b-41d4-a716-446655440001",
    "assignedAt": "2026-11-30T14:00:00Z"
  }
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | VALIDATION_ERROR | userId trên path hoặc roleId trong body không đúng định dạng UUID. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ hoặc hết hạn. |
| 403 Forbidden | PRIVILEGE_ESCALATION_DENIED | Thiếu users:assign-roles; hoặc vai trò được gán chứa quyền nằm ngoài tập quyền hiệu lực của người thực hiện (BR-02); hoặc gán SUPER_ADMIN khi không phải Quản trị viên. |
| 404 Not Found | RESOURCE_NOT_FOUND | Không tìm thấy người dùng (userId) hoặc vai trò (roleId). |
| 409 Conflict | ROLE_ALREADY_ASSIGNED | Người dùng đã có vai trò này trước đó. |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt giới hạn API ghi. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi hệ thống. |

Ghi Audit Log USER_ROLE_ASSIGNED; tăng tokenVersion (BR-07) để user nhận quyền ngay lần verify sau.

**5.5. Cập nhật tập quyền của vai trò (Bắt buộc - FR-07, BR-02, BR-05, BR-07, BR-08)**

**Định tuyến:** PUT /api/v1/roles/{roleId}/permissions | Quyền yêu cầu: roles:assign-permissions | Idempotent (thay thế toàn bộ)

Ví dụ Request:

```
PUT /api/v1/roles/a1b2c3d4-e5f6-7890-abcd-ef1234567890/permissions HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "permissionCodes": ["profile:read", "profile:update", "users:read", "roles:read"]
}
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "roleId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "roleCode": "SUPPORT_STAFF",
    "permissions": [
      {"code": "profile:read", "name": "Xem hồ sơ cá nhân và quyền hiệu lực"},
      {"code": "profile:update", "name": "Cập nhật thông tin cá nhân, đổi mật khẩu"},
      {"code": "users:read", "name": "Xem danh sách và chi tiết người dùng"},
      {"code": "roles:read", "name": "Xem danh sách, chi tiết vai trò, danh mục quyền"}
    ],
    "updatedAt": "2026-11-30T14:05:00Z"
  }
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | INVALID_PERMISSION_CODE | permissionCodes không phải mảng hoặc chứa mã quyền không tồn tại trong danh mục hệ thống. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ hoặc hết hạn. |
| 403 Forbidden | SYSTEM_ROLE_IMMUTABLE / PRIVILEGE_ESCALATION_DENIED | Vai trò mặc định isSystem=true không được sửa tập quyền (BR-05); hoặc danh sách quyền chứa quyền người thao tác không có (BR-02). |
| 404 Not Found | ROLE_NOT_FOUND | Không tìm thấy vai trò. |
| 409 Conflict | LAST_SUPER_ADMIN | Thay đổi làm mất quyền của quản trị viên tối cao đang hoạt động cuối cùng (BR-04). |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt giới hạn API ghi. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi giao dịch CSDL hoặc cập nhật tokenVersion (BR-07). |

Ghi Audit Log ROLE_PERMISSIONS_UPDATED; tăng tokenVersion toàn hệ thống cho các user mang vai trò này (BR-07).

**5.6. Xóa vai trò (Bắt buộc - FR-06, BR-05, BR-06, BR-08)**

**Định tuyến:** DELETE /api/v1/roles/{roleId} | Quyền yêu cầu: roles:manage | Ghi Audit Log

Ví dụ Request:

```
DELETE /api/v1/roles/a1b2c3d4-e5f6-7890-abcd-ef1234567890 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
```

Response thành công (204 No Content, không body):

```
HTTP/1.1 204 No Content
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | INVALID_UUID | roleId không đúng định dạng UUID. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ hoặc hết hạn. |
| 403 Forbidden | SYSTEM_ROLE_PROTECTED | Thiếu roles:manage hoặc vai trò là vai trò mặc định của hệ thống (BR-05). |
| 404 Not Found | ROLE_NOT_FOUND | Không tìm thấy vai trò cần xóa. |
| 409 Conflict | ROLE_IN_USE / LAST_SUPER_ADMIN | Vai trò đang được gán cho ít nhất một người dùng (BR-06, details kèm số user); hoặc xóa làm mất admin tối cao cuối (BR-04). |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt giới hạn API ghi. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi hệ thống. |

Ghi Audit Log ROLE_DELETED (giữ snapshot tên role trong metadata vì bản ghi log là bất biến).

**5.7. Làm mới Access Token (FR-01, BR-09)**

**Định tuyến:** POST /api/v1/auth/refresh | Quyền: Public (cần Refresh Token hợp lệ)

Ví dụ Request:

```
POST /api/v1/auth/refresh HTTP/1.1
Host: api.iam.example.edu.vn
Content-Type: application/json

{"refreshToken": "rt_8f9a2c4e1b7d3a6f0e5c8b2a1d4f7e9c"}
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.new...",
    "refreshToken": "rt_1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d",
    "tokenType": "Bearer",
    "expiresIn": 900
  }
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | VALIDATION_ERROR | Thiếu refreshToken trong body. |
| 401 Unauthorized | INVALID_OR_EXPIRED_REFRESH_TOKEN | Refresh Token không tồn tại, hết hạn, đã thu hồi, hoặc Rotation phát hiện dùng lại token cũ (tự động thu hồi cả chuỗi token). |
| 403 Forbidden | ACCOUNT_LOCKED | Tài khoản sở hữu token đã bị khóa (BR-09). |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt 30 requests/phút/token. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi hệ thống. |

**5.8. Xem và cập nhật hồ sơ cá nhân (FR-02)**

**Định tuyến:** GET /api/v1/users/me | Quyền: profile:read; PATCH /api/v1/users/me | Quyền: profile:update

Ví dụ Request (GET):

```
GET /api/v1/users/me HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "an.nguyen@example.edu.vn",
    "fullName": "Nguyễn Văn An",
    "phone": "0912345678",
    "status": "ACTIVE",
    "roles": [{"id": "7c9e6679-7425-40de-944b-e07fc1f90ae7", "code": "USER_MANAGER", "name": "Quản lý người dùng"}],
    "effectivePermissions": ["profile:read", "profile:update", "users:read", "users:create", "users:update", "users:lock", "users:assign-roles", "roles:read"],
    "createdAt": "2026-09-15T08:30:00Z",
    "updatedAt": "2026-10-20T09:12:00Z"
  }
}
```

Ví dụ Request (PATCH, chỉ cho sửa fullName, phone):

```
PATCH /api/v1/users/me HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
Content-Type: application/json

{"fullName": "Nguyễn Văn An (mới)", "phone": "0987654321"}
```

Tất cả lỗi (GET và PATCH):

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | VALIDATION_ERROR | PATCH: trường không nằm trong whitelist (fullName, phone), phone sai định dạng, body rỗng. |
| 401 Unauthorized | UNAUTHENTICATED | Thiếu token, token hết hạn hoặc tokenVersion đã bị vô hiệu hóa do thay đổi quyền (BR-07). |
| 403 Forbidden | FORBIDDEN | Tài khoản bị khóa hoặc thiếu quyền profile:read/profile:update. |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt giới hạn. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi truy xuất dữ liệu hồ sơ. |

Đổi mật khẩu riêng: PUT /api/v1/users/me/password body {"currentPassword", "newPassword"}; thành công 204, thu hồi mọi refresh token cũ, ghi Audit Log PASSWORD_CHANGED.

**5.9. Khóa / mở khóa tài khoản người dùng (FR-04, BR-03, BR-04, BR-07, BR-08)**

**Định tuyến:** POST /api/v1/users/{userId}/lock và POST /api/v1/users/{userId}/unlock | Quyền: users:lock | Ghi Audit Log

Ví dụ Request (khóa):

```
POST /api/v1/users/9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d/lock HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
Content-Type: application/json

{"reason": "Nhân sự nghỉ việc theo quyết định số 124/QĐ-ĐHX"}
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": {
    "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "cuong.le@example.edu.vn",
    "status": "LOCKED",
    "lockedAt": "2026-11-30T14:15:00Z"
  }
}
```

Tất cả lỗi (áp dụng cho cả lock và unlock):

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | INVALID_UUID / VALIDATION_ERROR | userId không hợp lệ; reason quá 500 ký tự. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ. |
| 403 Forbidden | FORBIDDEN | Thiếu quyền users:lock. |
| 404 Not Found | USER_NOT_FOUND | Không tìm thấy người dùng. |
| 409 Conflict | SELF_LOCK_NOT_ALLOWED / LAST_SUPER_ADMIN / ALREADY_IN_STATE | Tự khóa chính mình (BR-03); khóa admin tối cao đang hoạt động cuối (BR-04); khóa khi đã khóa hoặc mở khi đang hoạt động. |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt giới hạn API ghi. |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi hệ thống. |

Khóa thành công: tăng tokenVersion, thu hồi mọi refresh token của user (BR-07, BR-09); ghi Audit Log USER_LOCKED / USER_UNLOCKED.

**5.10. Xem và lọc nhật ký kiểm toán (FR-09)**

**Định tuyến:** GET /api/v1/audit-logs | Quyền yêu cầu: audit-logs:read (chỉ Quản trị viên và Kiểm toán viên)

Ví dụ Request:

```
GET /api/v1/audit-logs?actorId=550e8400-e29b-41d4-a716-446655440001&action=USER_ROLE_ASSIGNED&from=2026-11-01T00:00:00Z&to=2026-11-30T23:59:59Z&page=1&limit=50 HTTP/1.1
Host: api.iam.example.edu.vn
Authorization: Bearer <access_token>
```

Response thành công (200 OK):

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "data": [
    {
      "id": "d290f1ee-6c54-4b01-90e6-d701748f0851",
      "actor": {"id": "550e8400-e29b-41d4-a716-446655440001", "email": "an.nguyen@example.edu.vn"},
      "action": "USER_ROLE_ASSIGNED",
      "targetType": "USER",
      "targetId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "metadata": {"roleCode": "USER_MANAGER"},
      "ipAddress": "10.14.22.105",
      "createdAt": "2026-11-30T14:00:00Z"
    }
  ],
  "pagination": {"page": 1, "limit": 50, "totalItems": 1280, "totalPages": 26}
}
```

Tất cả lỗi:

| HTTP | error.code | Khi nào |
| :---- | :---- | :---- |
| 400 Bad Request | INVALID_QUERY_PARAMETER | action không thuộc danh mục hành động; from > to; định dạng thời gian không chuẩn ISO 8601; limit > 100. |
| 401 Unauthorized | UNAUTHENTICATED | Token không hợp lệ hoặc hết hạn. |
| 403 Forbidden | FORBIDDEN | Không có quyền audit-logs:read (Quản lý người dùng và Thành viên không xem được). |
| 429 Too Many Requests | RATE_LIMIT_EXCEEDED | Vượt 60 requests/phút/user (endpoint giới hạn chặt vì tập dữ liệu triệu dòng). |
| 500 Internal Server Error | INTERNAL_SERVER_ERROR | Lỗi truy vấn hệ thống lưu trữ log. |

Read-only; không ghi log cho thao tác đọc log. Với quét tuần tự triệu dòng, hỗ trợ keyset pagination: GET /api/v1/audit-logs?after=<id>&limit=100.

**6. Chính sách CORS, Giới hạn Tần suất (Rate Limiting) và Bộ nhớ đệm (Cache)**

**6.1. Chính sách CORS**

Frontend quản trị chạy tại origin https://admin.example.edu.vn gọi sang backend https://api.iam.example.edu.vn, trình duyệt gửi Preflight (OPTIONS) trước các request có header Authorization, Content-Type hoặc method PUT, PATCH, DELETE:

- Allowed Origin: chỉ đúng https://admin.example.edu.vn (tuyệt đối không dùng wildcard '*').
- Allowed Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS (đầy đủ, khắc phục lỗi "đổi sang GET/POST" của nhóm 7).
- Allowed Headers: Authorization, Content-Type, Accept, X-Request-ID.
- Exposed Headers: X-Trace-ID, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, Retry-After, Location.
- Preflight Cache: Access-Control-Max-Age: 86400 (24 giờ).

Ví dụ Preflight:

```
# Request
OPTIONS /api/v1/roles/a1b2c3d4-e5f6-7890-abcd-ef1234567890/permissions HTTP/1.1
Host: api.iam.example.edu.vn
Origin: https://admin.example.edu.vn
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type

# Response
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://admin.example.edu.vn
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type, Accept, X-Request-ID
Access-Control-Expose-Headers: X-Trace-ID, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, Retry-After
Access-Control-Max-Age: 86400
Vary: Origin
```

**6.2. Giới hạn Tần suất (Rate Limiting)**

Áp dụng thuật toán Sliding Window trên Redis, phân tầng:

| Phạm vi | Khóa đếm | Hạn mức | Khi vượt |
| :---- | :---- | :---- | :---- |
| POST /auth/login (chống brute-force, BR-09) | (IP + Email) và IP | 5 lần thất bại/15 phút/Email; 20 requests/phút/IP | 429 + Retry-After: 900 |
| POST /auth/refresh | Token | 30 requests/phút/token | 429 + Retry-After |
| API ghi (POST, PUT, PATCH, DELETE) | userId từ JWT | 60 requests/phút/user | 429 kèm X-RateLimit-Reset, Retry-After |
| API đọc (GET /users, /audit-logs...) | userId từ JWT | 300 requests/phút/user | 429 kèm X-RateLimit-Reset, Retry-After |

Ví dụ response 429:

```
HTTP/1.1 429 Too Many Requests
Content-Type: application/json; charset=utf-8
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1796047260
Retry-After: 45

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Bạn đã gửi quá nhiều yêu cầu. Vui lòng thử lại sau 45 giây.",
    "details": [],
    "timestamp": "2026-11-30T14:00:15Z",
    "traceId": "req-77aa88bb99cc"
  }
}
```

Frontend đọc Retry-After để chờ rồi thử lại (exponential backoff), hiển thị thông báo chờ thay vì báo lỗi.

**6.3. Bộ nhớ đệm (HTTP Caching)**

Phân loại theo mức độ nhạy cảm để tuân thủ nguyên tắc Cacheable mà vẫn bảo đảm BR-07 (hiệu lực tức thì):

| Tài nguyên | Header | Lý do |
| :---- | :---- | :---- |
| Xác thực và dữ liệu nhạy cảm (/auth/*, /users/me, /audit-logs) | Cache-Control: no-store, no-cache, must-revalidate | Không lưu bất kỳ đâu, tránh rò rỉ token và dữ liệu cá nhân; quyền hiệu lực luôn cập nhật tức thì (BR-07). |
| Danh sách và chi tiết user, role (/users, /roles) | Cache-Control: private, no-cache + ETag "W/\"u-9f8e7d6c\"" | Browser cache local (private) nhưng phải xác thực lại qua If-None-Match; không đổi trả 304 Not Modified tiết kiệm băng thông. |
| Danh mục quyền cố định (GET /permissions) | Cache-Control: private, max-age=3600, must-revalidate + ETag "perm-v1" | Danh mục cố định (FR-08), ít đổi, cache 1 giờ giảm tải backend. |

Mọi response có Authorization header mặc định private; CDN/proxy không được cache dữ liệu cá nhân.
