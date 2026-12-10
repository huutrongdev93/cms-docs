# Release Notes

### Phiên bản hỗ trợ

| Cms Version |  PHP Support  |  Release   |    Support    |
|:-----------:|:-------------:|:----------:|:-------------:|
|      8      | 8.4.x - 8.5.x | 30/03/2026 |  Đang hỗ trợ  |
|      7      | 8.2.x - 8.3.x | 10/08/2024 | `Dừng hỗ trợ` |
|      6      | 8.0.x - 8.1.x | 25/07/2022 | `Dừng hỗ trợ` |
|      5      | 8.0.x - 8.1.x | 10/12/2021 | `Dừng hỗ trợ` |
|      4      | 7.0.x - 7.3.x | 29/09/2020 | `Dừng hỗ trợ` |
|      3      |      5.6      | 18/09/2019 | `Dừng hỗ trợ` |

### version 8.8.0 - 09.12.2026

<span class="badge text-bg-green">Add</span> `DB::afterCommit()` dùng được để chạy việc sau khi giao dịch database hoàn tất, và `Model::flushColumnCache()` để làm mới danh sách cột sau khi thêm cột mới.

<span class="badge text-bg-green">Add</span> Filter `theme_social_fields` giờ áp dụng cho cả trang cấu hình mạng xã hội, nên theme và plugin có thể thêm mạng xã hội mới từ một chỗ.

<span class="badge text-bg-blue">Update</span> Đăng nhập nhân viên hỗ trợ từ CRM chuyển sang cơ chế uỷ quyền của CRM, không còn gõ mật khẩu CRM trên site khách. Tài khoản hỗ trợ tự đăng xuất khi nhân viên không còn phụ trách site.

<span class="badge text-bg-blue">Update</span> Xử lý lỗi rõ ràng hơn: cảnh báo PHP có thể bắt bằng `try/catch`, log ghi kèm vết của lỗi gốc, và `response()->error()` nhận trực tiếp một exception. Muốn trả mã HTTP 4xx từ exception thì dùng exception HTTP của Symfony; mã tự đặt bằng `getCode()` sẽ được trả về 500.

<span class="badge text-bg-blue">Update</span> `app()->environment()`, `isLocal()` và `isProduction()` đọc theo `APP_ENV` trong `.env`, để trống được coi là `production`. File `.env` luôn được đọc, kể cả khi đã có cache cấu hình.

<span class="badge text-bg-blue">Update</span> Route nhóm `api` không tự mở session nữa; session chỉ mở khi code gọi `session()`. Code API đọc thẳng `$_SESSION` cần tự mở session trước.

<span class="badge text-bg-blue">Update</span> Kiểm tra dữ liệu (validate) bỏ qua ô để trống khi trường không bắt buộc, và báo lỗi bình thường thay vì dừng trang khi nhận dữ liệu sai kiểu.

<span class="badge text-bg-blue">Update</span> Cải tiến trình dựng trang, giảm reload khi chỉnh sửa.

<span class="badge text-bg-blue">Update</span> Cập nhật các thư viện nền (Illuminate, Symfony) lên bản vá mới nhất trong cùng dòng phiên bản.

<span class="badge text-bg-blue">Update</span> Tăng cường bảo vệ tài khoản và xử lý dữ liệu gửi lên.

<span class="badge text-bg-blue">Update</span> Khi có lỗi, ajax và API trả về JSON với đúng mã HTTP để phía giao diện dễ xử lý.

<span class="badge text-bg-blue">Update</span> Trình dựng trang lưu ảnh theo đường dẫn tương đối ở mọi vị trí, thuận tiện khi đổi tên miền. Trang đã dựng từ trước cần bấm Xuất bản lại để áp dụng.

<span class="badge text-bg-red">Fix</span> Danh sách tỉnh, phường xã luôn có dữ liệu và được làm mới định kỳ, kể cả sau khi dịch vụ địa chỉ tạm gián đoạn.

<span class="badge text-bg-red">Fix</span> Trình dựng trang giữ nguyên cấu hình của element khi plugin chứa element đó đang tắt, và xoá một bố cục phụ không ảnh hưởng tới bố cục mặc định.

<span class="badge text-bg-red">Fix</span> Bài viết và danh mục dựng bằng trình dựng trang hiển thị đúng ngoài site; trang chi tiết sản phẩm luôn tìm được bố cục mặc định.

<span class="badge text-bg-red">Fix</span> Tuỳ chọn hệ thống, metadata và quyền của tài khoản luôn đọc đúng giá trị mới nhất sau khi lưu.

<span class="badge text-bg-red">Fix</span> Đổi tên miền hoặc chuyển hosting xong, cấu hình và ngôn ngữ tự nhận theo nơi mới mà không cần xoá cache bằng tay.

<span class="badge text-bg-red">Fix</span> Bộ nhớ đệm cấu hình luôn gọn nhẹ khi site chạy ở chế độ tắt debug.

<span class="badge text-bg-red">Fix</span> Element nội dung trang hiển thị đúng bài soạn trong quản trị khi đặt trong bố cục trang. Hãy cập nhật thêm element này từ kho element.

<span class="badge text-bg-red">Fix</span> Tuỳ chọn khoảng cách giữa các thẻ ở trang chi tiết bài viết có tác dụng trên cả máy tính và điện thoại.

### version 8.7.2 - 23.11.2026

<span class="badge text-bg-blue">Update</span> Cập nhật các thư viện nền (Illuminate, Guzzle, Symfony HTTP, phpseclib, Dompdf, PhpSpreadsheet, Flysystem) lên bản vá bảo mật mới nhất trong cùng dòng phiên bản

<span class="badge text-bg-blue">Update</span> Phiên đăng nhập dùng cấu hình mã phiên mặc định của PHP 8.4 trở lên.

### version 8.7.1 - 20.11.2026

<span class="badge text-bg-green">Add</span> Chạy CMS không cần database: đặt `DB_ENABLED=false` trong `.env` cho site chỉ phục vụ vài endpoint API đơn giản. CMS tự tắt admin, theme, plugin và không đòi cài đặt. Xem [Chạy Không Cần Database](../13-Api%20Security/04-Khong-Database.md).

<span class="badge text-bg-green">Add</span> Biến `APP_URL` trong `.env` (ví dụ `APP_URL=https://example.com`) để chốt tên miền dùng trong link gửi qua email, như link đặt lại mật khẩu.

<span class="badge text-bg-green">Add</span> Filter `admin_table_capability` để plugin khai quyền cần có khi tải bảng dữ liệu của module mình trong trang quản trị.

<span class="badge text-bg-blue">Update</span> Cấu hình gửi mail hỗ trợ đầy đủ Brevo và SendGrid: chọn dịch vụ và nhập API key trong phần cấu hình mail là gửi được.

<span class="badge text-bg-blue">Update</span> Controller trả về `JsonResponse` (hoặc `Response`) giờ giữ nguyên mã trạng thái và header, tiện cho việc viết API trả 201, 404, 422…

<span class="badge text-bg-blue">Update</span> Tăng cường kiểm tra quyền và làm sạch dữ liệu ở khu vực quản trị và giao diện.

<span class="badge text-bg-red">Fix</span> Trường lặp (repeater) lồng trong một trường lặp khác hiển thị đúng bố cục trong form quản trị.

<span class="badge text-bg-red">Fix</span> Nhập file JSON trong trình dựng trang giờ dùng được cả với file xuất từ trang khác.

### version 8.7.0 - 16.11.2026

<span class="badge text-bg-green">Add</span> Đăng nhập sai nhiều lần liên tiếp sẽ tạm khoá trong 15 phút, áp dụng cho cả trang quản trị, trang thành viên và API.

<span class="badge text-bg-green">Add</span> Filter `admin_ajax_model_capability` và `admin_builder_ajax_capability` để plugin khai quyền cần có cho các thao tác xoá, khôi phục, lưu và dựng trang với module của mình.

<span class="badge text-bg-green">Add</span> Filter `theme_table_ajax_allowed` để theme và plugin khai bảng dữ liệu được phép tải qua ajax ngoài site.

<span class="badge text-bg-green">Add</span> Biến `HTTP_VERIFY_SSL` trong `.env`. Đặt `HTTP_VERIFY_SSL=true` để CMS kiểm chứng chỉ khi tải gói cập nhật và kho ứng dụng; nên bật trên máy chủ đã có bộ chứng chỉ gốc.

<span class="badge text-bg-blue">Update</span> Tăng cường kiểm tra quyền và làm sạch dữ liệu ở khu vực quản trị. Tài khoản nhân viên giờ cần đúng quyền của từng khu vực (cấu hình, giao diện, menu, widget, thư viện) mới thao tác được; nếu nhân viên báo bị từ chối, hãy xem lại phân quyền của chức vụ.

<span class="badge text-bg-blue">Update</span> Đổi mật khẩu sẽ đăng xuất các phiên API cũ; đăng xuất sẽ huỷ ghi nhớ đăng nhập trên mọi thiết bị.

<span class="badge text-bg-blue">Update</span> Sự kiện `saving` và `creating` của model có thể huỷ thao tác lưu bằng cách trả về `false` hoặc `SKD_Error`; hook riêng khai trong `$rules['hooks']` của model nay được gọi.

<span class="badge text-bg-blue">Update</span> Cấu hình cache trong `config/cache.php` nay có hiệu lực với driver; trang quản trị danh mục và menu nhiều cấp tải nhanh hơn.

<span class="badge text-bg-blue">Update</span> File `.htaccess` của bản cài mới chặn truy cập trực tiếp vào file cấu hình và mã nguồn. Site đang chạy không bị ghi đè `.htaccess`, nên cần tự bổ sung nếu muốn dùng.

<span class="badge text-bg-red">Fix</span> Xoá hàng loạt nay xoá đủ khi chọn nhiều hơn 100 dòng.

<span class="badge text-bg-red">Fix</span> Xoá thư viện ảnh và xoá bài viết hoạt động ổn định; xoá danh mục làm mới đường dẫn và menu ngay.

<span class="badge text-bg-red">Fix</span> Trình dựng trang hiển thị được các section cũ hoặc section nhập từ nơi khác; phím tắt Ctrl + H mở lại bảng phím tắt.

### version 8.6.2 - 11.11.2026

<span class="badge text-bg-green">Add</span> Hook `ajax_menu_location_success` chạy sau khi đổi vị trí hiển thị của menu, tiện cho plugin cần làm mới cache trang.

<span class="badge text-bg-blue">Update</span> Ô tìm kiếm trên điện thoại có giao diện mới: nút xoá từ khoá, nút Đóng, gợi ý kết quả ngay khi gõ từ 2 ký tự, nút "Xem tất cả kết quả", bấm ra ngoài hoặc phím Esc để đóng.

<span class="badge text-bg-blue">Update</span> Menu trên điện thoại có giao diện mới, kèm lối vào tài khoản và đăng xuất. <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Đóng menu điện thoại bằng cách bấm ra ngoài không còn đưa trang về đầu.

### version 8.6.1 - 31.10.2026

<span class="badge text-bg-green">Add</span> Field nền (Background) có thêm ảnh nền và vị trí ảnh riêng cho điện thoại.

<span class="badge text-bg-blue">Update</span> Cập nhật CMS từ admin nhanh và ổn định hơn: chỉ sao lưu những file sắp thay, website tự mở lại nếu quá trình cập nhật dừng giữa chừng. Cải tiến này có tác dụng từ lần cập nhật sau bản 8.6.1.

<span class="badge text-bg-blue">Update</span> Thanh nút đáy trên điện thoại có giao diện mới: nút gọi nổi ở giữa theo màu nhấn của thanh, ô Zalo chỉ hiện khi đã nhập Zalo, ô danh mục hiện khi bật "icon danh mục". <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-blue">Update</span> Khối dựng bằng Page Builder ở trang con hiển thị nền trải hết chiều rộng màn hình.

<span class="badge text-bg-red">Fix</span> Nút Menu ở thanh nút đáy trên điện thoại mở được menu.

<span class="badge text-bg-red">Fix</span> Liên kết tới một phần của trang (`#muc`) cuộn tới đúng vị trí trên trang hiện tại.

<span class="badge text-bg-red">Fix</span> Trang danh sách sản phẩm dựng bằng Page Builder: các element có form riêng (ô tìm kiếm, form liên hệ…) hoạt động bình thường bên cạnh bộ lọc.

<span class="badge text-bg-red">Fix</span> Mục menu trỏ tới file (ví dụ `tai-lieu.pdf`) giữ đúng đường dẫn khi lưu; ảnh xem trước của video YouTube hiển thị đúng; tùy chọn lưu giá trị `true` được đọc lại đúng.

### version 8.6.0 - 20.10.2026

<span class="badge text-bg-green">Add</span> Page Builder cho bấm thẳng vào từng thành phần trong element (tiêu đề, nút, ảnh…) để mở đúng ô cấu hình, bấm lần nữa để sửa chữ trực tiếp. Element tự viết khai các thành phần này bằng hàm `parts()`.

<span class="badge text-bg-green">Add</span> Ô chọn menu trong Page Builder có link "Sửa menu này" để sửa menu ngay trong trình dựng, không phải rời trang.

<span class="badge text-bg-blue">Update</span> Tên font có chữ số (ví dụ "Baloo 2") chọn ở tùy chọn giao diện hay trong Page Builder nay được áp dụng đúng.

<span class="badge text-bg-blue">Update</span> Script của element chỉ chạy một lần dù element xuất hiện ở nhiều vùng (header, trang, footer).

<span class="badge text-bg-red">Fix</span> Cột đặt "Ẩn theo thiết bị" giữ đúng bố cục Flexbox ở các thiết bị còn hiển thị.

<span class="badge text-bg-red">Fix</span> Mục menu dạng liên kết tới một phần của trang (`trang#muc`) hoặc có tham số (`trang?x=1`) được lưu đúng khi tạo.

<span class="badge text-bg-red">Fix</span> Trình soạn thảo trong admin nạp nhẹ hơn và chạy ổn định với mọi cấu hình font.

### version 8.5.2 - 15.10.2026

<span class="badge text-bg-green">Add</span> Tab Giao diện → Mobile có thêm ô chọn màu nền, màu chữ, màu nhấn cho thanh nút ở đáy điện thoại, và màu hai nút của thanh "Thêm vào giỏ" nổi ở trang sản phẩm.

<span class="badge text-bg-blue">Update</span> Mẫu trang liên hệ dựng sẵn nay vẫn được nạp khi trang `lien-he` được tạo sau lần cập nhật, tự khai đủ các element mà mẫu dùng và tạo sẵn form `lien-he` nếu plugin form đăng ký đang bật.

<span class="badge text-bg-blue">Update</span> Field `posts()` dùng được bên trong `repeater()` của Page Builder.

<span class="badge text-bg-blue">Update</span> Controller được gọi qua đường dẫn slug nhận thêm tham số `$objectType` (loại đối tượng của đường dẫn), dùng khi một controller phục vụ nhiều loại đối tượng.

<span class="badge text-bg-red">Fix</span> Trang dựng bằng Page Builder hiển thị đúng slider và các khối có cấu hình JSON, và không còn bị lề ngang nhân đôi khi nằm trong layout trang nội dung.

<span class="badge text-bg-red">Fix</span> Ô "Khoảng cách" của cột trong Page Builder và bo góc dưới phải hoạt động đúng.

<span class="badge text-bg-red">Fix</span> Trang 404 hiển thị đầy đủ trên máy chủ chạy PHP-FPM / LiteSpeed.

<span class="badge text-bg-red">Fix</span> Hiệu ứng xuất hiện khi cuộn ổn định hơn: thẻ bài viết hiện cùng một nhịp, nội dung vẫn hiển thị khi thư viện hiệu ứng không tải được; tiêu đề "Bài viết liên quan" theo đúng tùy chọn căn lề.

<span class="badge text-bg-red">Fix</span> Thanh nút ở đáy điện thoại không còn che nội dung cuối trang; ô đường dẫn ở form danh mục lưu đúng slug.

### version 8.5.1 - 12.10.2026

<span class="badge text-bg-green">Add</span> Trang liên hệ có mẫu dựng sẵn bằng Page Builder (thông tin liên hệ, nút gọi/nhắn, form, bản đồ). Mẫu tự nạp một lần cho trang `lien-he` chưa được tùy biến; trang đã tự dựng hoặc có view riêng trong theme-child giữ nguyên.

<span class="badge text-bg-green">Add</span> Tab **Cấu hình → Liên hệ** có thêm ô **Giờ làm việc**.

<span class="badge text-bg-blue">Update</span> Trường Typography cho chỉnh chiều cao dòng theo từng thiết bị khi cỡ chữ đang chỉnh theo thiết bị. Nhập số nhỏ hơn 4 (ví dụ 1.5) để dùng tỉ lệ theo cỡ chữ, số lớn hơn được tính bằng px.

<span class="badge text-bg-blue">Update</span> Trường `inputResponsive` nhận thêm thuộc tính `step`.

<span class="badge text-bg-blue">Update</span> Nút menu, tìm kiếm, thanh điều hướng dưới và nút chia sẻ bài viết trên điện thoại to hơn, dễ chạm hơn.

<span class="badge text-bg-blue">Fix</span> Trường `Background` fix lỗi image size tự reset về cover. <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Ô chọn nhiều giá trị đặt trong Repeater lưu và hiển thị lại đúng dữ liệu.

<span class="badge text-bg-red">Fix</span> Tùy chọn dạng danh sách (ví dụ chọn thiết bị hiển thị) giữ đúng các mục đã lưu thay vì bị trộn với giá trị mặc định.

### version 8.5.0 - 08.10.2026

<span class="badge text-bg-green">Add</span> Website có thể cho phép ChatGPT, Claude.ai, Gemini và các ứng dụng khác truy cập bằng luồng "Đăng nhập → Cho phép" (OAuth 2.1) thay vì dán API key. Ứng dụng đã kết nối được quản lý ở **Cấu hình hệ thống → API & Ứng dụng**; tab chỉ hiện khi có plugin khai tài nguyên qua filter `oauth_resources`.

<span class="badge text-bg-green">Add</span> Tab **API & Ứng dụng** có nút kiểm tra máy chủ có chuyển header `Authorization` cho PHP hay không, kèm dòng cần thêm vào `.htaccess` nếu thiếu. Bản cập nhật không tự sửa `.htaccess` của website.

<span class="badge text-bg-blue">Update</span> Breadcrumb ở trang quản trị của plugin tự lấy tên theo menu, hiển thị tiếng Việt đúng với mục đang mở.

<span class="badge text-bg-blue">Update</span> Thông báo bật, tắt plugin luôn ghi rõ tên plugin.

<span class="badge text-bg-blue">Update</span> Bổ sung bản dịch tiếng Việt cho trình soạn thảo và chỉnh nhiều câu chữ trong trang quản trị.

<span class="badge text-bg-red">Fix</span> Website ổn định hơn khi có nhiều lượt truy cập cùng lúc ngay sau khi bật hoặc tắt plugin.

<span class="badge text-bg-red">Fix</span> Form quản trị lưu xong chuyển về trang danh sách; nhấn Enter trong ô nhập không còn gửi form ngoài ý muốn; tắt Page Builder có hộp xác nhận.

<span class="badge text-bg-red">Fix</span> Đổi mật khẩu cho tài khoản khác không còn ảnh hưởng tới phiên đăng nhập của người đang thao tác.

<span class="badge text-bg-red">Fix</span> Bài viết, trang chưa có ảnh đại diện hiển thị ảnh mặc định ở trang quản trị.

<span class="badge text-bg-red">Fix</span> Trên điện thoại, menu tài khoản của khách hiển thị đầy đủ phía trên thanh nút cuối màn hình; thông báo khi đổi mật khẩu rõ ràng hơn.

### version 8.4.0 - 06.10.2026

<span class="badge text-bg-green">Add</span> Tích hợp sẵn Laravel AI SDK trong lõi. Plugin gọi AI trực tiếp (OpenAI, Gemini, Anthropic…) mà không phải tự cài thư viện; nhà cung cấp, API key và model được cấu hình một lần ở **Cấu hình hệ thống → AI**. Tab này chỉ hiện khi có plugin dùng AI. Xem mục tài liệu AI.

<span class="badge text-bg-green">Add</span> Hàm `request.stream()` ở JavaScript nhận kết quả AI theo từng đoạn, hiển thị chữ ngay khi đang sinh thay vì chờ xong cả bài.

<span class="badge text-bg-blue">Update</span> Page Builder: khi các cột của một hàng có tổng độ rộng tablet vượt 100%, hàng tự xuống dòng trên máy tính bảng, nên cột khai 100% ở tablet hiển thị đúng một cột mỗi hàng.

<span class="badge text-bg-blue">Update</span> Khối (block) lưu trong Page Builder mang theo đầy đủ thiết lập của hàng lồng nhau và widget con trong container khi chèn sang trang khác.

<span class="badge text-bg-blue">Update</span> Đường dẫn thẻ và trang tìm kiếm luôn đúng khi website cài trong thư mục con.

<span class="badge text-bg-red">Fix</span> Callback khai bằng tên (`data-callback`, tham số `callback` của bảng và form quản trị) chạy đúng trở lại.

<span class="badge text-bg-red">Fix</span> Trang quản trị luôn hiển thị trạng thái mới nhất sau khi thao tác, không còn bị trình duyệt trả lại bản cũ.

<span class="badge text-bg-red">Fix</span> Giao diện mặc định: trang 404 có tiêu đề H1 và theo màu chủ đạo; máy tính bảng dọc chỉ hiện một header; logo trên điện thoại không bị méo; breadcrumb dài tự xuống dòng.

### version 8.3.1 - 24.09.2026

<span class="badge text-bg-green">Add</span> Bổ sung bản dịch tiếng anh cho giao diện admin

<span class="badge text-bg-green">Add</span> Mở được các tính năng trình duyệt như thanh toán bằng ví (Apple Pay, Google Pay qua Stripe) bằng khoá `permissions_policy_extend`

<span class="badge text-bg-green">Add</span> Luật kiểm tra số điện thoại nhận thêm số Mỹ và Canada.

<span class="badge text-bg-blue">Update</span> Model Thời gian tạo và cập nhật lấy theo đúng múi giờ khai trong cấu hình ứng dụng.

<span class="badge text-bg-blue">Update</span> Email gửi từ hệ thống tự điền người gửi theo cấu hình SMTP hoặc email liên hệ của website, nên plugin không cần tự khai báo.

<span class="badge text-bg-blue">Update</span> Có thể nạp script từ URL không có đuôi `.js` (ví dụ `https://js.stripe.com/v3/`) bằng trình quản lý asset của theme.

<span class="badge text-bg-red">Fix</span> Ô chọn giờ trong form quản trị giữ đúng giá trị đã lưu.

<span class="badge text-bg-red">Fix</span> trình quản lý tệp lỗi khi mở trong nhiều modal liên tiếp <span class="badge text-bg-yellow">Tâm</span>

### version 8.3.0 - 21.09.2026

<span class="badge text-bg-green">Add</span> Trình quản lý tệp được viết lại hoàn toàn. Nhẹ hơn nhiều, không còn phụ thuộc thư viện ngoài.

<span class="badge text-bg-green">Add</span> Nhật ký thao tác thư viện: ai tải lên, đổi tên, di chuyển hay xoá tệp nào, lúc nào. Mở từ dấu ba chấm trên thanh công cụ của trình quản lý tệp.

<span class="badge text-bg-green">Add</span> Hộp thoại Dung lượng cho biết thư viện đang chiếm bao nhiêu, thư mục và tệp nào nặng nhất, và dọn được ngay những tệp chắc chắn thừa — bản thu nhỏ không còn ảnh gốc, mảnh tải lên bỏ dở.

<span class="badge text-bg-green">Add</span> Quyền mới `file_manager` quyết định ai được dùng trình quản lý tệp. Vai trò quản trị đã được bật sẵn khi cập nhật.

<span class="badge text-bg-blue">Update</span> Thư mục chứa hàng chục nghìn tệp giờ mở và cuộn nhanh hơn nhiều.

<span class="badge text-bg-blue">Update</span> Tăng cường kiểm tra nội dung tệp tải lên và chặt chẽ hơn ở việc phục vụ tệp trong thư mục uploads. Website chạy nginx nên thêm cấu hình chặn thực thi cho thư mục uploads — xem tài liệu cài đặt.

<span class="badge text-bg-blue">Update</span> Trang Cập nhật hệ thống trong quản trị hiển thị phiên bản đang chạy, và có nút kiểm tra lại phiên bản ngay.

<span class="badge text-bg-blue">Update</span> Trang nâng cấp cơ sở dữ liệu được thiết kế lại, nói rõ những gì sẽ chạy trước khi bạn bấm.

### version 8.2.5 - 19.09.2026

<span class="badge text-bg-green">Add</span> Popup video của giao diện mặc định mở được thêm link YouTube Shorts, YouTube Live, TikTok, Facebook, Google Drive và Dailymotion. Người dùng cũng có thể dán nguyên mã nhúng `<iframe>` thay cho link. Theme gọi hàm `theme_video_fancybox($url)` để lấy sẵn `href` và `data-type` cho fancybox.

<span class="badge text-bg-blue">Update</span> Khi cập nhật CMS từ trang quản trị, website chuyển sang chế độ bảo trì trong suốt quá trình cài và tự trở về đúng trạng thái trước đó khi xong — kể cả khi cài không thành công.

<span class="badge text-bg-blue">Update</span> Trình cập nhật báo rõ nguyên nhân khi không tải được gói cập nhật, thay vì một thông báo thất bại chung chung.

<span class="badge text-bg-blue">Update</span> Filter `pre_insert_{bảng}_check` nay nhận đối tượng model đang được tạo, đọc thẳng được các giá trị sắp lưu.

<span class="badge text-bg-red">Fix</span> Cookie đặt bằng `Cookie::queue()` nay hết hạn đúng số phút đã khai báo; truyền `0` phút là cookie phiên, mất khi đóng trình duyệt.

<span class="badge text-bg-red">Fix</span> Danh mục bài viết hiển thị đúng dạng cây cha – con ở mọi nơi dùng danh sách dạng cây.

<span class="badge text-bg-red">Fix</span> Mục menu trỏ về trang chủ bằng `./` được giữ nguyên khi lưu.

<span class="badge text-bg-red">Fix</span> Trang dùng giao diện riêng theo đường dẫn (ví dụ trang Liên hệ) hiển thị đầy đủ tiêu đề, breadcrumb và thẻ `<h1>` khi website có bố cục trang dựng bằng Page Builder.

### version 8.2.4 - 11.09.2026

<span class="badge text-bg-green">Add</span> Cấu hình hệ thống → Cronjob nay cho biết cron của máy chủ có đang chạy hay không và lần chạy gần nhất là lúc nào, kèm câu lệnh đặt cron dựng sẵn để sao chép. Trang cũng liệt kê các tác vụ định kỳ đang có; plugin và giao diện tự khai tác vụ của mình qua filter `cms_cronjob_tasks`.

<span class="badge text-bg-green">Add</span> Mỗi mục trong trang Cấu hình hệ thống hiển thị được một nhãn nhỏ để báo mục đó đang cần bạn xử lý. Khai thêm khoá `badge` khi đăng ký tab qua filter `admin_system_tabs`.

<span class="badge text-bg-blue">Update</span> Ảnh trong khu quản trị luôn giữ đúng tỉ lệ. Việc tự kèm chiều rộng và chiều cao thật của file, thêm ở 8.2.3, nay chỉ áp dụng cho giao diện ngoài site, và cũng được bỏ qua khi bạn đã tự khai kích thước trong `style` của thẻ ảnh.

<span class="badge text-bg-blue">Update</span> Giao diện dùng tính năng tự kèm kích thước ảnh cần có quy tắc `img { height: auto }`. Theme mặc định đã có sẵn; theme con nào bỏ quy tắc này thì nên thêm lại, hoặc đặt `dimensions` thành `false` trong `config/media.php`.

<span class="badge text-bg-red">Fix</span> Mở một đường dẫn trang chi tiết không tồn tại nay hiển thị trang 404 bình thường, kể cả khi giao diện có gắn thêm hook theo từng loại trang.

### version 8.2.3 - 09.09.2026

<span class="badge text-bg-green">Add</span> Ảnh do `Image::` sinh ra nay tự kèm chiều rộng và chiều cao thật của file, nên trình duyệt chừa sẵn chỗ và trang không bị đẩy khi ảnh tải xong. Ảnh nằm trên CDN hoặc tên miền khác thì không đọc được, bạn tự khai bằng `->size()` hoặc `->width()->height()`. Muốn tắt hẳn thì đặt `dimensions` thành `false` trong `config/media.php`.

<span class="badge text-bg-green">Add</span> Hai method mới cho ảnh: `->eager()` cho ảnh nằm trong màn hình đầu (banner, ảnh đại diện trang chi tiết) để trình duyệt tải trước, và `->lazy()` cho phần còn lại. Mặc định vẫn là lazy nên bạn chỉ cần gọi `->eager()` ở đúng vài chỗ.

<span class="badge text-bg-green">Add</span> Ba header mới có thể cấu hình trong `config/security-headers.php`: `referrer_policy`, `strict_transport_security` và `dns_prefetch_control`. Header HTTPS chỉ được gửi khi site thật sự chạy qua HTTPS.

<span class="badge text-bg-blue">Update</span> Ảnh dùng lazy loading sẵn có của trình duyệt thay vì thư viện JavaScript. Cách khai cũ `->attributes(['lazy' => 'default'])` vẫn chạy như trước, element và theme của bạn không phải sửa gì.

<span class="badge text-bg-blue">Update</span> Giao diện ngoài nhẹ hơn khoảng 300 KB JavaScript: jQuery UI, es6-shim và thư viện lazy load đã được gỡ vì không còn đoạn mã nào gọi tới. Theme con hay plugin nào thật sự cần thì nạp lại trong hook `theme_custom_assets`.

<span class="badge text-bg-blue">Update</span> Người dùng phóng to được trang trên điện thoại. Trang nào bắt buộc phải khoá thì ghi đè riêng cho trang đó qua filter `theme_head_meta_tags`.

<span class="badge text-bg-blue">Update</span> Trang kết quả tìm kiếm không còn được đưa vào chỉ mục của công cụ tìm kiếm, nhưng liên kết trong kết quả vẫn được đi tiếp. Áp dụng kể cả khi site không cài plugin SEO.

<span class="badge text-bg-blue">Update</span> Request của khách chưa đăng nhập không còn tạo phiên làm việc trên máy chủ. Ít rác trên đĩa hơn, và CDN cache được các trang công khai như `sitemap.xml`.

<span class="badge text-bg-red">Fix</span> Page Builder — khoảng cách, nền, bo góc và khoảng hở của hàng và cột hiển thị ngoài site đúng như bạn thấy trong trình dựng. Bản cập nhật tự dựng lại các bản CSS đã lưu; nếu bạn bung mã nguồn đè thay vì cập nhật qua quản trị thì vào `/upgrade` một lần. <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> View để lại file biên dịch rỗng — thường gặp ngay sau khi cập nhật — nay tự biên dịch lại thay vì hiển thị khối trắng.

<span class="badge text-bg-red">Fix</span> Chính sách cache của trang chi tiết do đúng controller của trang đó quyết định, không còn tầng luật thứ hai đè lên.

### version 8.2.2 - 07.09.2026

<span class="badge text-bg-green">Add</span> Page Builder — hai filter mới cho plugin tự dựng trình dựng riêng: `element_builder_permissions` để mở/khoá quyền thao tác, và `builder_index_layouts` để lọc khuôn của mình khỏi danh sách khuôn giao diện của theme. Hook nhớ tự giới hạn theo route của bạn.

<span class="badge text-bg-green">Add</span> Theme — bảng dài trong nội dung bài viết và mô tả sản phẩm tự cuộn ngang trên điện thoại. Element hoặc ajax chèn HTML mới thì gọi `Theme.contentTable.refresh(scope)` để áp lại.

<span class="badge text-bg-green">Add</span> Theme — kiểu chữ mặc định cho vùng nội dung soạn bằng trình soạn thảo: cỡ tiêu đề, khoảng cách và viền bảng đã cân đối sẵn. Mọi chỉnh tay trong trình soạn thảo vẫn được ưu tiên. Đổi tông màu bảng trong theme-child qua các biến `--content-line`, `--content-head-bg`, `--content-zebra-bg`.

<span class="badge text-bg-blue">Update</span> Site cài mới luôn dùng InnoDB cho toàn bộ bảng, không còn phụ thuộc mặc định của máy chủ. Site cũ đang nằm ở MyISAM được chuyển dần sang InnoDB mỗi lần cập nhật; bảng quá lớn sẽ bỏ qua để bạn chạy tay ngoài giờ. Muốn ép engine khác thì khai `DB_ENGINE` trong `.env`.

<span class="badge text-bg-blue">Update</span> Đăng nhập qua API — token làm mới nay theo từng phiên đăng nhập, nên xử lý một phiên bất thường không còn đăng xuất các thiết bị khác của cùng tài khoản.

<span class="badge text-bg-red">Fix</span> Page Builder — bản nháp tự động lưu đúng ngay từ lần đầu của mỗi khu vực, và không còn ảnh hưởng tới bản nháp của khu vực khác.

<span class="badge text-bg-red">Fix</span> Page Builder — dán element vào bên trong vùng chứa của element cha (hộp sidebar, hộp nội dung, tab) nay vào đúng vị trí.

<span class="badge text-bg-red">Fix</span> Quản trị — một tooltip lỗi do theme hoặc plugin ghi đè cấu hình Bootstrap không còn làm hỏng form vừa nạp bằng ajax.

<span class="badge text-bg-red">Fix</span> Theme — nút gọi ở thanh điều hướng trên điện thoại quay số được kể cả khi số hotline nhập kèm dấu cách, và tự ẩn khi chưa khai số.

### version 8.2.1 - 03.09.2026

<span class="badge text-bg-blue">Update</span> Tham số thứ ba của các field trong form quản trị là **vị trí** của field, không phải giá trị. muốn đặt giá trị thì dùng `$form->setFieldValue($name, $value)`.

<span class="badge text-bg-blue">Update</span> `Cms::version()` luôn trả về phiên bản mã nguồn đang chạy, kể cả ngay sau khi cập nhật.

<span class="badge text-bg-red">Fix</span> Page Builder — bấm **Xuất bản** không còn làm theme mất font, logo hay đổi màu cho tới lần dọn cache kế tiếp.

<span class="badge text-bg-red">Fix</span> Thiết lập lưu ở **Giao diện** giữ nguyên sau mỗi lần dọn cache.

<span class="badge text-bg-red">Fix</span> Nâng phiên bản mã nguồn mà bản đó không có thay đổi cơ sở dữ liệu thì không còn bị đưa sang trang `/upgrade`.

<span class="badge text-bg-red">Fix</span> Trang danh sách trong quản trị dùng được trên điện thoại: phân trang tự xuống dòng, bảng cuộn ngang thay vì vỡ chữ.

<span class="badge text-bg-red">Fix</span> Field ngày/giờ trong form quản trị lưu và hiển thị lại đúng với định dạng `dd/mm/yyyy`.

<span class="badge text-bg-red">Fix</span> `AdminMenu::add()` và `addSub()` giữ nguyên URL có chữ `admin/` nằm ở giữa đường dẫn, menu không còn trỏ sai.

<span class="badge text-bg-red">Fix</span> Nút xác nhận hàng loạt trong bảng dữ liệu gửi kèm khoá `id` bên cạnh `data`.

### version 8.2.0 - 27.08.2026

<span class="badge text-bg-green">Add</span> Đa ngôn ngữ — mỗi ngôn ngữ có thể dùng một đường dẫn riêng thay vì chung một slug. Site nâng cấp lên giữ nguyên toàn bộ đường dẫn cũ, không có URL nào tự đổi; muốn dùng thì bật ở **Cấu hình hệ thống → Đường dẫn** (tab chỉ hiện trên site nhiều ngôn ngữ), tại đó cũng có công cụ sinh slug cho dữ liệu đang có.

<span class="badge text-bg-green">Add</span> `Url::localized()` và `Url::localizedSlugs()` để lấy đường dẫn của một đối tượng ở ngôn ngữ khác — dùng cho language switcher, hreflang và sitemap. Nếu bạn đang dựng link bằng cách đổi tiền tố ngôn ngữ trên đường dẫn hiện tại thì nên chuyển sang hai hàm này, vì cách cũ chỉ đúng khi mọi ngôn ngữ dùng chung slug.

<span class="badge text-bg-green">Add</span> `FormAdmin::slugField()` — ô nhập đường dẫn dành cho form quản trị, tự tách thành từng ngôn ngữ khi tính năng ở trên được bật. Plugin muốn có mặt trong công cụ sinh slug thì đăng ký qua filter `slug_backfill_modules`.

<span class="badge text-bg-green">Add</span> Trạng thái website: công khai / đóng / đóng riêng trang chủ / mở bằng mật khẩu. Trang thông báo bảo trì đổi được bằng filter `cms_maintenance_html`. Khu vực quản trị, trang cài đặt và trang cập nhật luôn vào được kể cả khi site đang đóng. <span class="badge text-bg-yellow">Hòa</span>

<span class="badge text-bg-green">Add</span> Page Builder — bảng cấu trúc trang (Ctrl+I): xem cây hàng / cột / element, tìm nhanh và thêm hàng ngay trong bảng, khỏi phải rà bằng mắt trong khung xem thử.

<span class="badge text-bg-blue">Update</span> Cache — viết driver riêng giờ chỉ cần cài `has` / `get` / `save` / `delete` / `flush`, những thứ suy ra được đã có sẵn ở lớp cha.

<span class="badge text-bg-blue">Update</span> Tăng cường kiểm tra quyền và làm sạch dữ liệu ở khu vực quản trị

<span class="badge text-bg-red">Fix</span> Page Builder — element rỗng vẫn bấm chọn được, context menu hiện đúng tên element, element con giữ nguyên style, và cột trong hàng có khoảng cách không còn tràn ngang.

<span class="badge text-bg-red">Fix</span> Trình quản lý tệp — tải lên video và file dung lượng lớn nay ra đúng một file hoàn chỉnh, và giới hạn mỗi file nâng lên 100 MB.

<span class="badge text-bg-red">Fix</span> Panel tìm kiếm của theme hiển thị trên cả desktop lẫn mobile.

<span class="badge text-bg-red">Fix</span> Widget khu vực `footer-top` hiển thị đúng vị trí.

<span class="badge text-bg-red">Fix</span> Lỗi không xóa được menu <span class="badge text-bg-yellow">Tâm</span>

> Bản này có thay đổi cơ sở dữ liệu. Cài qua trình cập nhật trong quản trị thì migration chạy tự động; nếu bung mã nguồn đè thủ công, vào `/upgrade` một lần để hoàn tất.

### version 8.1.8 - 25.08.2026

<span class="badge text-bg-red">Fix</span> Page Builder — CSS xem trước bị ngược thứ tự với website chạy thật

<span class="badge text-bg-red">Fix</span> Page Builder — Element con trong container mất toàn bộ style

<span class="badge text-bg-red">Fix</span> Page Builder — Mở khóa admin quyền sắp xếp lại nội dung <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-green">Add</span> Element — thêm hook `element_aos_options` cho phép mở rộng class hiệu ứng <span class="badge text-bg-yellow">Tâm</span>


### version 8.1.7 - 19.08.2026

<span class="badge text-bg-green">Add</span> Thêm cơ chế nạp thêm `theme-child/language` vào namespace `theme::`

<span class="badge text-bg-green">Add</span> Thêm field `letterSpacing` vào field Typography

<span class="badge text-bg-green">Add</span> Mail - Bổ sung `SkillDo\Support\Mail::attach` để đính kèm file khi gửi mail

<span class="badge text-bg-red">Fix</span> Page Builder - Fix lỗi class CSS tuỳ chỉnh ở tab nâng cao và hiệu ứng cuộn không có tác dụng

<span class="badge text-bg-red">Fix</span> Page Builder - Fix lỗi row xung đột `background` trong `boxStyle` và `background`

<span class="badge text-bg-red">Fix</span> Fix lỗi Option::get mất `$default` khi option không tồn tại

<span class="badge text-bg-red">Fix</span> Fix lỗi xóa hàng loạt ở table Page/Post/Tag

### version 8.1.6 - 17.08.2026

<span class="badge text-bg-red">Fix</span> Page Builder — hiệu ứng khi cuộn (AOS) cho mọi element

<span class="badge text-bg-red">Fix</span> Sửa migration 8.1.5 chưa được chạy

<span class="badge text-bg-red">Fix</span> Menu — Fix lỗi clear slug (vi dụ `/#sosanh` thành `sosanh`)

### version 8.1.5 - 14.08.2026

<span class="badge text-bg-red">Fix</span> Page Builder — thứ tự tab/field không lưu được

<span class="badge text-bg-red">Fix</span> Chống clickjacking không hoạt động

<span class="badge text-bg-red">Fix</span> Bài viết liên quan / breadcrumb rỗng

### version 8.1.4 - 10.08.2026

<span class="badge text-bg-blue">Update</span> CSP — cho phép *.youtube-nocookie.com (nhúng YouTube chế độ không cookie).

<span class="badge text-bg-red">Fix</span> URL thẻ và tìm kiếm trả về đường dẫn tuyệt đối — Url::tag()

<span class="badge text-bg-red">Fix</span> Xoá nhầm cả bảng — 3 lỗi nghiêm trọng ở tầng Eloquent

<span class="badge text-bg-red">Fix</span> Log mất trắng context (LogDaily/LogSingle) khi gặp byte không hợp lệ UTF-8

<span class="badge text-bg-red">Fix</span> Cache menu không được xoá do sai khóa

<span class="badge text-bg-red">Fix</span> Cấu hình hệ thống ghi đè ngược version

<span class="badge text-bg-red">Fix</span> Preview builder trang nội dung mất CSS/JS header–footer

### version 8.1.3 - 06.08.2026

<span class="badge text-bg-green">Add</span> Hệ thống Thẻ (tag) - Thêm tính năng quản lý thẻ (tag) cho bài viết, cho phép người dùng tạo, chỉnh sửa và xóa thẻ, cũng như gán thẻ.

<span class="badge text-bg-blue">Update</span> Hệ thống cập nhật (Update) - Cập nhật cơ chế kiểm tra và cài đặt bản cập nhật mới cho CMS, giúp người dùng dễ dàng nâng cấp hệ thống.

<span class="badge text-bg-red">Fix</span> Template CSS — sửa lỗi gõ nhầm: trạng thái active gọi cssBorder() cho boxShadow <span class="badge text-bg-yellow">Tâm</span>

### version 8.1.2 - 05.08.2026

<span class="badge text-bg-green">Add</span> Element Builder - nạp thêm element đăng ký từ plugin đang active

<span class="badge text-bg-green">Add</span> Routing — Router::gatherRouteMiddleware() nay thật sự tôn trọng withoutMiddleware(): trước đây excluded_middleware được ghi vào action nhưng không nơi nào đọc ra

<span class="badge text-bg-green">Add</span> Trình soạn thảo TinyMCE — AdminHeaderService bỏ lớp nháy kép thừa quanh danh sách plugin và toolbar

<span class="badge text-bg-blue">Update</span> Trường nhập liệu Field\Price thêm cấu hình số lẻ thập phân (mặc định 0, đổi qua filter form_price_decimals hoặc args['decimals']) và đẩy xuống JS bằng data-decimals

<span class="badge text-bg-red">Fix</span> i18n / hook / DB — LanguageServiceProvider sửa điều kiện luôn false và tiền tố cắt sai khiến namespace ngôn ngữ element chưa bao giờ được đăng ký

### version 8.1.1 - 01.08.2026

<span class="badge text-bg-green">Add</span> CSS bundle & đường dẫn tài nguyên: thêm `Support\CssUrl` để viết lại `url()` trong CSS/LESS về đường dẫn tính từ gốc site trước khi gộp vào file bundle.

<span class="badge text-bg-green">Add</span> Thêm Motion Effects ở cấp row

<span class="badge text-bg-blue">Update</span> Tên file bundle theo base path

<span class="badge text-bg-red">Fix</span> Element instance bị dùng chung

<span class="badge text-bg-red">Fix</span> Namespace ngôn ngữ của element không chạy

<span class="badge text-bg-red">Fix</span> Form nhóm lồng nhau làm toàn bộ field bên trong group vắng mặt → mất bước làm sạch dữ liệu khi lưu.

<span class="badge text-bg-red">Fix</span> `DB::select()` / `DB::raw()` — bổ sung `$bindings`, `$useReadPdo` vào chữ ký. Tham số truyền vào trước đây bị nuốt im lặng, câu lệnh có placeholder lỗi "Invalid parameter number".

<span class="badge text-bg-red">Fix</span> WidgetBase xác định thư mục widget theo class con (`ReflectionClass` trên `get_class($this)`) thay vì class cha.

### version 8.1.0 - 27.07.2026

<span class="badge text-bg-green">Add</span> Middleware TrailingSlash. Chuẩn hóa URL, redirect 301 xóa dấu / thừa ở cuối

<span class="badge text-bg-green">Add</span> Quản lý key quyền Builder. Hiển thị key đang sử dụng và bổ sung nút Xóa key

<span class="badge text-bg-blue">Update</span> Page Builder – Vá DOM trực tiếp thay vì reload iframe.

<span class="badge text-bg-blue">Update</span> Cải thiện hiệu năng (Memoize ElementBuilder::getSection() theo phạm vi request, Chỉ đồng bộ MASTER_DATA sau message thực sự đổi dữ liệu)

<span class="badge text-bg-red">Fix</span> Làm sạch nội dung WYSIWYG khi lưu element

<span class="badge text-bg-red">Fix</span> Giới hạn lịch sử builder 20 phiên bản/section

<span class="badge text-bg-red">Fix</span> ButtonBuilding: tab style (normal/hover/active) sửa lỗi trùng id khi trên cùng form có nhiều nút. <span class="badge text-bg-yellow">Nhàn</span>

<span class="badge text-bg-red">Fix</span> xử lý đúng đường dẫn dạng uploads/... (khi URL bị bỏ tên miền) — tránh nối lặp uploads/source/ <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> parse object_type cho post/post_categories dựa trên post_type/cate_type rõ ràng thay vì tách chuỗi theo dấu<span class="badge text-bg-yellow">Tâm</span>

### version 8.0.4 - 15.07.2026

<span class="badge text-bg-red">Fix</span> Fix lỗi không truy cập được route có chữ ký method có nhiều tham số optional <span class="badge text-bg-yellow">Tâm</span>

### version 8.0.3 - 10.07.2026

<span class="badge text-bg-red">Fix</span> Fix lỗi Image::large không lấy đúng image large <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi chọn layout builder không load taxonomy <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi Field Time không lấy đúng type <span class="badge text-bg-yellow">Nhàn</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi thêm menu tùy chọn <span class="badge text-bg-yellow">Hòa</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi load file env và cache không đúng

<span class="badge text-bg-red">Fix</span> Fix lỗi Database Column Cleaner đối với các trường có dữ liệu null

<span class="badge text-bg-blue">Update</span> Upload cài đặt font từ máy local

<span class="badge text-bg-blue">Update</span> Upload cài đặt font từ server

### version 8.0.2 - 12.06.2026

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật SEC-02 SQLi

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật SEC-03, SEC-05 Stored XSS

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật SEC-08

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật SEC-13

<span class="badge text-bg-red">Fix</span> Fix lỗi SEC-09 - xem được review của builder khi chưa đăng nhập

<span class="badge text-bg-red">Fix</span> Fix lỗi element trong nested row lồng nested row khác không cập nhật được config

<span class="badge text-bg-blue">Update</span> PERF-01 — N+1 metadata khi nạp menu

<span class="badge text-bg-blue">Update</span> PERF-02 — N+1 đệ quy cây danh mục

<span class="badge text-bg-blue">Update</span> PERF-04 — hasTable() không cache (Metadata.php)


### version 8.0.1 - 04.06.2026

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật LGRT-2026-06

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật CSRF-2026-06

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật TA-SIB-2026-06

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật TA-STE-2026-06

<span class="badge text-bg-red">Fix</span> Fix lỗi bảo mật UT-SE-2026-06

<span class="badge text-bg-blue">Update</span> Tối ưu code cải thiện tốc độ load cache

<span class="badge text-bg-blue">Update</span> Tối ưu code cải thiện tốc độ load theme menu

<span class="badge text-bg-blue">Update</span> Tối ưu code cải thiện tốc độ load của loader

### version 8.0.0 - 30.03.2026

<span class="badge text-bg-green">Add</span> triển khai framework hoàn toàn mới trên nền tảng Illuminate components từ Laravel

<span class="badge text-bg-green">Add</span> Triển khai cơ chế loader cms hoàn toàn mới

<span class="badge text-bg-green">Add</span> Hệ thống builder mới tích hợp xâu

<span class="badge text-bg-green">Add</span> Các lớp bảo mật mới (Cơ chế sinh mật khẩu, Headers, CORS...)

<span class="badge text-bg-green">Add</span> Form - Thêm nhiều Field mới

<span class="badge text-bg-green">Add</span> Jquery - Nâng cấp thư viện jquery lên phiên bản 4.0.0

### version 7.5.7 - 28.08.2025

<span class="badge text-bg-red">Fix</span> Fix một số lỗi

### version 7.5.6 - 16.07.2025

<span class="badge text-bg-green">Add</span> Thêm class Location2 lấy địa chỉ theo đơn vị hành chính mới

<span class="badge text-bg-green">Add</span> Thêm validate rule kiểu array

<span class="badge text-bg-red">Fix</span> Fix lỗi phân trang dính index_php <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi url current dính index.php <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Fix ẩn hiện bài viết không reset cache

<span class="badge text-bg-red">Fix</span> Fix lỗi count trong Model User lấy query sai

<span class="badge text-bg-red">Fix</span> Fix lỗi api bị chặn options

<span class="badge text-bg-red">Fix</span> Fix lỗi builder download đè lên widget có sẳn

### version 7.5.5 - 21.05.2025

<span class="badge text-bg-green">Add</span> Bổ sung phương thức xác thực request requiredIf

<span class="badge text-bg-green">Add</span> Thêm button ẩn hiện danh mục

<span class="badge text-bg-blue">Update</span> Tối ưu việc lưu metadata

<span class="badge text-bg-red">Fix</span> Fix lỗi Theme::isProduct và Theme::isProductCategory chỉ chạy ở root <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi select2 trong dialog model không thể search

<span class="badge text-bg-red">Fix</span> Fix lỗi checkbox khi options chỉ có một giá trị thì giá trị checked không nhận value là array

### version 7.5.4 - 12.05.2025

<span class="badge text-bg-red">Fix</span> Fix lỗi không load wysiwyg khi chỉnh sửa danh mục <span class="badge text-bg-yellow">Tâm - Trang</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi không load wysiwyg khi chỉnh sửa widget <span class="badge text-bg-yellow">Thái</span>

<span class="badge text-bg-red">Fix</span> Fix lỗi không load đúng ngôn ngữ <span class="badge text-bg-yellow">Châu Thạch</span>

### version 7.5.3 - 28.04.2025

<span class="badge text-bg-green">Add</span> Bổ sung bulk action cho table user (điều chỉnh trạng thái hàng loạt)

<span class="badge text-bg-red">Fix</span> Fix chuyển hướng đăng nhập

<span class="badge text-bg-red">Fix</span> Sữa lỗi lấy request()->query() dính biến index_php <span class="badge text-bg-yellow">Dương</span>

### version 7.5.2 - 21.04.2025

<span class="badge text-bg-blue">Update</span> Cập nhật singleton cho class request

<span class="badge text-bg-blue">Update</span> Thêm lựa chọn rel trong plugin link của tinymce

<span class="badge text-bg-red">Fix</span> Sữa lỗi Language::has

<span class="badge text-bg-red">Fix</span> Sữa lỗi Route default khi đăng ký route api

### version 7.5.1 - 17.04.2025

<span class="badge text-bg-green">Add</span> `TableBuilder` bổ sung function `headerButton` tạo button cho header table

<span class="badge text-bg-green">Add</span> `Model` bổ sung function `inserts` tạo nhiều row cùng một lúc

<span class="badge text-bg-green">Add</span> Bổ sung menu mobile cho admin

<span class="badge text-bg-red">Fix</span> `TableBuilder` Sữa lỗi cache page hiện tại khác 1 mà số lượng data chỉ có 1 page làm lỗi không có dữ liệu khi hiển thị table

<span class="badge text-bg-red">Fix</span> Method Str::price clear string tốt hơn với giá tiền có . và , <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Sữa lỗi danh mục dạng cây <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> popover không hiển thị kết quả post có taxonomy <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> gallery không hiển ảnh khi là đường link youtube <span class="badge text-bg-yellow">Trang</span>

### version 7.5.0 - 12.02.2025

<span class="badge text-bg-red">Fix</span> Sữa lỗi không có quyền truy cập ở danh mục bài viết <span class="badge text-bg-yellow">Dương - Trang</span>

<span class="badge text-bg-red">Fix</span> Sữa lỗi không có quyền xóa thành viên <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-green">Add</span> Thêm phưng thức `reducer` vào thư viện SkilldoUtil (javascript)

<span class="badge text-bg-green">Add</span> Tách Widget footer ra thành mục quản lý riêng

<span class="badge text-bg-green">Add</span> Table Builder bổ sung cơ chế table child

<span class="badge text-bg-blue">Update</span> Filter Background bổ sung blend-mode color cho tùy chọn ảnh nền

<span class="badge text-bg-blue">Change</span> Filter Background Ẩn các tùy chọn nâng cao của tùy chọn ảnh nền

<span class="badge text-bg-blue">Update</span> Mở lại chức năng builder

### version 7.4.6 - 10.01.2025

<span class="badge text-bg-red">Fix</span> Lỗi validate rule GreaterThan, LessThan <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi load file validate core

<span class="badge text-bg-blue">Update</span> Hỗ trợ thêm js cho validate custom

<span class="badge text-bg-blue">Update</span> Điều chỉnh giao diện cho repeater

### version 7.4.5 - 03.01.2025

<span class="badge text-bg-red">Fix</span> Lỗi ký tự ø trong slug <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi hình ảnh watermark <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi xóa bài viết thư viện kèm theo bị xóa sai <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi css khi sử dụng widget ở nhiều trang khác nhau <span class="badge text-bg-yellow">Thạch</span>

### version 7.4.2 - 19.12.2024

<span class="badge text-bg-red">Fix</span> Lỗi load bản dịch cho menu <span class="badge text-bg-yellow">Hòa</span>

<span class="badge text-bg-red">Fix</span> Lỗi input fontIcon <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> Lỗi trang system info <span class="badge text-bg-yellow">Tâm</span>

### version 7.4.1 - 13.12.2024

<span class="badge text-bg-red">Fix</span> Lỗi load bản dịch ngôn ngữ ở admin <span class="badge text-bg-yellow">Tâm - Hòa</span>

<span class="badge text-bg-red">Fix</span> Lỗi load bản dịch khi chỉ có duy nhất 1 ngôn ngữ không phải tiếng việt <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Lỗi xóa gallery item bị mất toàn bộ item <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-green">Add</span> Thêm các hooks `plugin_active`, `plugin_update`, `plugin_deactivate`, `plugin_delete`

<span class="badge text-bg-green">Add</span> Kiểm tra thông tin server có đầy đủ để chạy cms không

<span class="badge text-bg-green">Add</span> Thêm trung tâm hỗ trợ

<span class="badge text-bg-blue">Update</span> Thay đổi tên session theo từng dự án khác nhau

<span class="badge text-bg-blue">Update</span> Method `find` trong Model có thể chạy event

### version 7.4.0 - 09.12.2024

<span class="badge text-bg-red">Fix</span> Bị lặp lại hook ở components/page-default/page-save.blade.php <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Delete</span> Gở bỏ helper phiên bản 2.0 (`url`, `cookie`, `date`, `session`)

<span class="badge text-bg-red">Delete</span> Gở bỏ thư mục language củ

<span class="badge text-bg-red">Delete</span> Gở bỏ thư viện HMVC

<span class="badge text-bg-green">Update</span> Trang update cms luôn kiểm tra và lấy version mới nhất

<span class="badge text-bg-green">Update</span> Tối ưu code cải thiện tốc độ load admin

<span class="badge text-bg-green">Add</span> Thêm hook `cms_class_autoloader_map` hỗ trợ việc autoload class

<span class="badge text-bg-green">Add</span> `Dark mode` chế độ tối cho giao diện admin

### version 7.3.6 - 04.12.2024

<span class="badge text-bg-red">Fix</span> Lỗi load sai layout trong post <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi route có thể bị trùng lặp trong trường hợp đặc biệt

<span class="badge text-bg-green">Update</span> Cập nhật js load table dễ sử dụng và cải thiện tốc độ

<span class="badge text-bg-green">Add</span> Thêm method `dataDisplay` vào class table hỗ trợ custom dữ liệu hiển thị

<span class="badge text-bg-green">Add</span> Method `defer` thực hiện các function sau khi response được gửi đến client

<span class="badge text-bg-green">Update</span> Tối ưu code tăng hiệu xuất

### version 7.3.5 - 28.11.2024

<span class="badge text-bg-red">Fix</span> Lỗi không xóa được danh mục post categories <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> Lỗi lưu post chuyển hướng bị sai <span class="badge text-bg-yellow">Trang - Hòa</span>

<span class="badge text-bg-red">Fix</span> Không hiển thị ảnh cho widget field container box <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Lỗi Validate\Unique

### version 7.3.4 - 27.11.2024

<span class="badge text-bg-red">Fix</span> Lỗi không load lại cache khi cập nhật trang nội dung <span class="badge text-bg-yellow">Nhàn</span>

<span class="badge text-bg-red">Fix</span> Lỗi cập nhật thứ tự table <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi hiển thị hình ảnh layout <span class="badge text-bg-yellow">Hòa</span>

<span class="badge text-bg-red">Fix</span> Lỗi hiển thị admin menu <span class="badge text-bg-yellow">Dương</span>

### version 7.3.3 - 25.11.2024

<span class="badge text-bg-red">Fix</span> Lỗi hiển thị với widget ở chế độ in-container

<span class="badge text-bg-red">Fix</span> Lỗi popoverAdvance trong repeater không hiển thị giá trị sau khi chọn

<span class="badge text-bg-red">Fix</span> Lỗi hiển thị sai số lượng data public và trash table ở admin

<span class="badge text-bg-green">Update</span> Có thể truyền Query build vào method `withTrashed`, `onlyTrashed`

<span class="badge text-bg-green">Update</span> Model Hỗ trợ sử dụng `count` với arrow (Post::withTrashed()->count())

<span class="badge text-bg-green">Update</span> Model Hỗ trợ sử dụng `delete` với arrow (Post::onlyTrashed()->delete())

<span class="badge text-bg-green">Add</span> Thêm class `Image` thao tác hiển thị image

<span class="badge text-bg-green">Add</span> module hỗ trợ ajax load mặc định không cần tự tạo

<span class="badge text-bg-green">Add</span> Thêm method `queryFilter`, `queryDisplay` vào class table hỗ trợ lọc dữ liệu table

### version 7.3.2 - 15.11.2024

<span class="badge text-bg-red">Fix</span> Lỗi mất slug <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-green">Add</span> Thêm `namespace` vào table routes

<span class="badge text-bg-green">Update</span> Tối ưu components `Admin::btnConfirm` bổ sung callback

<span class="badge text-bg-green">Update</span> Tối ưu lại class table

### version 7.3.1 - 06.10.2024

<span class="badge text-bg-red">Fix</span> Lỗi load bản dịch sau một số cài đặt <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Một số lỗi lấy ngôn ngữ khi build sql

<span class="badge text-bg-green">Add</span> Thêm channel Log `single` hỗ trợ tạo log theo file

<span class="badge text-bg-green">Add</span> Thêm hook `admin_user_table_column_username`

<span class="badge text-bg-green">Add</span> Thêm method `notLang` vào model để loại bỏ lấy dữ liệu language khi cần

<span class="badge text-bg-green">Add</span> Thêm method `withTrashed`, `onlyTrashed` vào model để lấy dữ liệu softDelete

### version 7.3.0 - 24.10.2024

_`Version này có cập nhật cách viết model`_

<span class="badge text-bg-red">Fix</span> Không sử dụng được bulk button để xóa trang nội dung <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi trang chủ khi sử dụng plugin đa ngôn ngữ <span class="badge text-bg-yellow">Nhàn - Dương</span>

<span class="badge text-bg-red">Fix</span> Lỗi trang danh mục, chi tiết bài viết khi sử dụng plugin đa ngôn ngữ <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-green">Update</span> Cải tiến admin menu

<span class="badge text-bg-green">Update</span> Khi đăng ký ajax có thể kèm theo phương thức http request mà ajax sẽ chạy

<span class="badge text-bg-green">Update</span> FormAdmin đã có thể thêm field giống Form

<span class="badge text-bg-green">Update</span> Sử dụng `SoftDeletes` mặc dịnh của Model cho Model User

<span class="badge text-bg-blue">Change</span> Tách hỗ trợ route của Model thành trails `ModelRoute`

<span class="badge text-bg-blue">Change</span> Tách hỗ trợ language của Model thành trails `ModelLanguage`

<span class="badge text-bg-blue">Change</span> Tách hỗ trợ metadata của Model thành trails `ModelMeta`

<span class="badge text-bg-green">Add</span> Thêm method hỗ trợ `storage`, `validate`, `object`, `array`, `date` trong SkilldoUtil

### version 7.2.1 - 16.10.2024

<span class="badge text-bg-red">Fix</span> Không xóa được dữ liệu trong thùng rác <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi up hình ảnh định dạng webp <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi widget bị lệch vị trí khi chọn box `in-container` <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi không edit được post khi tắt hiển thị

<span class="badge text-bg-red">Fix</span> Lỗi không kiểm tra được ssl của cloudflare

<span class="badge text-bg-green">Add</span> Thêm cấu hình namespace cho một nhóm route

<span class="badge text-bg-green">Add</span> Thêm method `provinceName`, `districtName`, `wardName` lấy tên local bằng id

### version 7.2.0 - 08.10.2024

<span class="badge text-bg-red">Fix</span> Sử dụng widget giống nhau trong cùng 1 screen load chồng config

<span class="badge text-bg-blue">Update</span> Hỗ trợ việc load controller từ plugin

<span class="badge text-bg-blue">Update</span> Hỗ trợ việc load route api từ plugin

<span class="badge text-bg-blue">Update</span> Hỗ trợ việc load Middleware từ plugin

<span class="badge text-bg-blue">Update</span> Tối ưu Rest, Route hỗ trợ việc tạo api

<span class="badge text-bg-blue">Update</span> Model đã hỗ trợ việc tạo macro

<span class="badge text-bg-green">Add</span> Thêm thư viện Firebase JWT

### version 7.1.6 - 04.10.2024

<span class="badge text-bg-red">Fix</span> Lỗi không lấy được margin, padding trong css tablet, mobile của cssText <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Lỗi không lấy được bài viết liên quan taxonomy <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi truy cập hệ thống > thông tin hệ thống <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> Lỗi bảo mật hệ thống <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi không tạo được các loại ảnh thumb, medium,... <span class="badge text-bg-yellow">Tâm</span>

<span class="badge text-bg-red">Fix</span> Lỗi softDelete không nhận điều kiện <span class="badge text-bg-yellow">Châu Thạch</span>

### version 7.1.5 - 28.09.2024

<span class="badge text-bg-red">Fix</span> Lỗi xem trang thông tin thành viên root trong admin <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi upload ảnh trùng tên bị đè mất ảnh <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi lấy attribute của menu item <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi nhận diện css cho widget sidebar

<span class="badge text-bg-red">Fix</span> Lỗi widget field col không trigger sựu kiện change <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-blue">Change</span> Thay đổi hiển thị js widget loại bỏ `$({})` mặc định

<span class="badge text-bg-blue">Change</span> Thay đổi method `make` của model thành `query`

<span class="badge text-bg-blue">Change</span> Thay đổi `WidgetSidebar::add` nếu không truyền loại widget sẽ tự động đăng ký cho tất cả loại

<span class="badge text-bg-blue">Update</span> Tối ưu cơ chế load widget studio tăng tốc độ tải widget

<span class="badge text-bg-green">Add</span> Thêm search cho widget studio

### version 7.1.4 - 25.09.2024

<span class="badge text-bg-red">Fix</span> Trùng class widget và heading widget <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi chức năng login as <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-blue">Change</span> Thay đổi service tải dữ liệu update

<span class="badge text-bg-green">Update</span> Tối ưu code

### version 7.1.3 - 22.09.2024

<span class="badge text-bg-red">Fix</span> Lỗi thêm danh mục taxonomy <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> Lỗi hiển thị cây danh mục sau khi chọn trong post taxonomy

<span class="badge text-bg-red">Fix</span> Lỗi không lưu được imageRepeat trong field background

<span class="badge text-bg-red">Fix</span> Lỗi không lấy được margin, padding trong css tablet, mobile của cssButton <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi không thêm dữ liệu vào menu khi mới tạo menu lần đầu <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-green">Update</span> Tối ưu model add, save

### version 7.1.2 - 18.09.2024

<span class="badge text-bg-red">Fix</span> Lỗi module không truy cập được page add, edit <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi post không thêm xóa danh mục <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi sẵp xếp thứ tự theme/menu

<span class="badge text-bg-green">Add</span> Thêm Middleware `RateLimit` quản lý số lượt request / khoản thời gian

<span class="badge text-bg-green">Add</span> Thêm Middleware `SecurityAgents` kiểm tra và block request có Agents không hợp lệ

<span class="badge text-bg-green">Update</span> Cải thiện Auth::check

### version 7.1.1 - 16.09.2024

<span class="badge text-bg-red">Fix</span> Lỗi theme/menu và gallery hiển thị sai dữ liệu <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> Lỗi theme/menu không hiển thị location đã chọn <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-green">Update</span> Cải thiện trình hiển thị lỗi ở các file view

<span class="badge text-bg-green">Update</span> Cập nhật sửa đổi trait SoftDelete của Model

<span class="badge text-bg-green">Add</span> Thêm method `now` và `carbon` hỗ trợ xử lý dữ liệu thời gian

### version 7.1.0 - 13.09.2024

_`Version này cập nhật cách viết model vui lòng đọc lại documnet`_

<span class="badge text-bg-red">Fix</span> Lỗi router account <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi bản dịch thông báo javascript

<span class="badge text-bg-red">Fix</span> Lỗi bulkAction sau khi delete hoặc restore không xóa các column đã chọn

<span class="badge text-bg-red">Fix</span> Lỗi bulkAction xóa nhiều bài viết không hoạt động <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> Lỗi sai đường dẫn logout trong trang account <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Delete</span> Xóa nhật ký hoạt động củ tách thành plugin log mới (chuẩn bị ra mắt)

<span class="badge text-bg-red">Delete</span> Loại bỏ MY_Model

<span class="badge text-bg-red">Delete</span> Xóa thư viện Security thay thế bằng Middleware

<span class="badge text-bg-blue">Change</span> Thay đổi core thư viện cache (loại bỏ thư viện cache của codeigniter)

<span class="badge text-bg-green">Update</span> Tối ưu lại thư viện Storage

<span class="badge text-bg-green">Update</span> Thay đổi sâu nhiều thành phần Model

<span class="badge text-bg-green">Add</span> Thêm Model Event vào Model

<span class="badge text-bg-green">Add</span> Thêm Model SoftDelete vào Model

<span class="badge text-bg-green">Add</span> SkillDo/Log thư viện ghi log mới

<span class="badge text-bg-green">Add</span> Tự động ghi toàn bộ log error vào thư mục logs

<span class="badge text-bg-green">Add</span> Thêm chức năng Middleware vào cms

### version 7.0.6 - candidates - 26.08.2024

<span class="badge text-bg-red">Fix</span> lỗi input-dimension không hiển thị giá trị khi nhập 0 <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> lỗi input-dimension không cho submit khi nhập số thập phân <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> lỗi text-building kiểu chữ không hiển thị giá trị sau khi lưu <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> lỗi thêm nhiều gallery item một lúc <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> lỗi không tạo được column danh mục taxonomy trong table post <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-red">Fix</span> lỗi function SkilldoUtil.isset

### version 7.0.5 - candidates - 21.08.2024

<span class="badge text-bg-red">Fix</span> lỗi không tạo được gallery trong admin

<span class="badge text-bg-red">Fix</span> lỗi login-as bị chuyển hướng sai khi logout

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Location</span> lỗi khi truyền sai dữ liệu lấy địa chỉ

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Javascript</span> SkilldoMessage header đa ngôn ngữ <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-blue">Change</span> <span class="badge text-bg-pink">Language</span> Tách bản dịch cho core cms và trang admin thành 2

<span class="badge text-bg-blue">Change</span> Thay đổi giao diện trang admin 404

<span class="badge text-bg-green">Add</span> Thêm bản dịch cho backend/404-error

<span class="badge text-bg-green">Add</span> Thêm bản dịch cho backend/galleries-index

<span class="badge text-bg-green">Update</span> Cập nhật bản dịch cho backend/menu-index

<span class="badge text-bg-green">Update</span> Áp dụng Validation (server) khi lưu theme options

<span class="badge text-bg-green">Update</span> Tối ưu hiển thị media review của các trường image trong admin

<span class="badge text-bg-green">Add</span> SkilldoUtil.elementSize lấy width và height của một dom

<span class="badge text-bg-green">Add</span> SkilldoUtil.windowSize lấy width và height của một window hoặc gán function vào sự kiện resize

### version 7.0.4 - public beta - 20.08.2024

<span class="badge text-bg-red">Fix</span> lỗi lưu post không có kết nối với danh mục <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> lỗi url chuyển hướng trong auth nếu user đã đăng nhập

<span class="badge text-bg-green">Add</span> Thêm hooks user_form_profile

<span class="badge text-bg-blue">Change</span> Optimize code

### version 7.0.3 - public beta - 18.08.2024

<span class="badge text-bg-red">Fix</span> lỗi logout khi redirect lưu cache trình duyệt

<span class="badge text-bg-red">Fix</span> lỗi review image <span class="badge text-bg-yellow">Châu Thạch</span>

<span class="badge text-bg-blue">Change</span> Đổi service lấy danh sách fonts google

<span class="badge text-bg-green">Add</span> Thêm hooks admin_pre_user_update, admin_pre_user_update_meta, admin_user_update_success

### version 7.0.2 - public beta - 15.08.2024

<span class="badge text-bg-red">Fix</span> lỗi route khi bật đa ngôn ngữ  <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Location</span> lỗi thư viện Location lấy sai tên full_name  <span class="badge text-bg-yellow">Trang</span>

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Widget</span> lỗi widget kéo thả không cập nhật thứ tự  <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Theme menu</span> lỗi khi edit menu không hiện data đã lưu <span class="badge text-bg-yellow">Dương</span>

### version 7.0.1 - public beta - 13.08.2024

<span class="badge text-bg-red">Fix</span> lỗi không vào được trang update phiên bản bằng button upload

<span class="badge text-bg-red">Fix</span> <span class="badge text-bg-pink">Theme menu</span> lỗi thêm menu không xóa cache củ <span class="badge text-bg-yellow">Dương</span>

<span class="badge text-bg-blue">Change</span> <span class="badge text-bg-pink">Cache</span> Đổi class CacheHandler thành class SkillDo\Cache

<span class="badge text-bg-blue">Change</span> <span class="badge text-bg-pink">Mail</span> Đổi class Mail thành class SkillDo\Mail

<span class="badge text-bg-green">Add</span> Thêm class SkillDo\Location xử lý thông tin địa chỉ

<span class="badge text-bg-green">Add</span> Thêm class SkillDo\Service\ServiceLocation lấy thông tin địa chỉ từ service

