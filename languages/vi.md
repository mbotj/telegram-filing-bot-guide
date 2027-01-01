# Telegram Bot báo cáo nghiệp vụ · Hướng dẫn sử dụng

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · **Tiếng Việt** · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Quản lý giới hạn báo cáo, nhân viên và đơn hàng theo nhóm. Xem trước và công bố báo cáo, nhận xác nhận khách hàng và theo dõi hoàn thành hoặc hủy bỏ bởi cả hai bên. Giới hạn chỉ là hồ sơ kế toán. Không có tiền được giữ hay chuyển.

[Trang sản phẩm](https://krgbot.com/intl/vi/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=filing_vi) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tất cả bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/vi.md)

## Tính năng

- Đặt số nhóm, tiền tệ, phương pháp thanh toán, giới hạn và trạng thái kích hoạt. Kiểm tra số lượng đã sử dụng và còn lại.
- Quản lý thành viên nhóm, quản trị viên Telegram và quyền báo cáo theo nhóm.
- Nhập khách hàng UID, số tiền, thời hạn, đại diện nhóm, dự án và các quy tắc bổ sung. Xem trước khi xuất bản.
- Đi theo xác nhận khách hàng, hoàn thành hoặc hủy bỏ bởi cả hai bên, từ chối hủy bỏ và đánh giá lẫn nhau theo tình trạng đơn hàng.
- Xem chi tiết, lọc theo trạng thái, xem lại thống kê và xuất hồ sơ. Lưu trữ bảo tồn lịch sử. Kiểm tra xem trước trước khi xoá.
- Đừng bao giờ hạ giới hạn xuống dưới số lượng đang sử dụng. Kiểm tra báo cáo mở và thống nhất sử dụng trước khi khởi động lại.

## Hướng dẫn sử dụng

### 1. Thao tác hằng ngày

Tạo phiên bản khai báo qua bot mẹ, đăng nhập bằng khóa riêng của phiên bản. Quản lý hoạt động, Token và khóa trong trung tâm cá nhân bot mẹ; đăng nhập hai bên riêng. Thêm bot làm quản trị viên nhóm, gửi “公群报备”, chọn nhóm, kiểm tra quyền rồi lưu; nhóm chưa tìm thấy có thể nhập ID. Kiểm tra số nhóm, tiền tệ, cách quyết toán, bật tắt, hạn mức. Cấp quyền nhân sự và quản trị viên Telegram theo nhóm. Tài khoản chỉ đọc không được đăng hay cấu hình; mọi người thao tác đúng phạm vi.

### 2. Tin nhắn và cài đặt

UID khách bắt buộc, tên người dùng tùy chọn. Nhập số tiền, hạn hoặc thời lượng, bên nhóm, dự án và quy tắc bổ sung như giao hàng và nghiệm thu thiết kế. Xem trước nhóm, khách, tiền tệ, số tiền và thời hạn rồi đăng. Đăng không có nghĩa khách đã xác nhận. Theo dõi xác nhận khách và hoàn tất hoặc hủy của hai bên trong chi tiết. Hoàn tất, hủy, từ chối hủy và đánh giá tùy trạng thái và danh tính; một bên bấm không kết thúc quy trình.

### 3. Kiểm tra và phân quyền

Hạn mức ghi nhận sử dụng, không giữ tiền, bảo đảm hay chuyển tiền; không giảm dưới mức đã dùng, lịch sử vẫn giữ. Lọc nhóm, trạng thái, xem chi tiết, thống kê và xuất; lưu trữ giữ đơn và thống kê tiền. Đặt lại an toàn: liệt kê, xử lý từng đơn chưa kết thúc, kiểm tra mức dùng bằng 0 và tính toán khớp rồi xem trước, xác nhận. Không hủy hàng loạt hay xóa sử dụng đang chờ. Xóa loại đơn khỏi truy vấn, thống kê, xuất thường; đơn chưa xong bị hủy và giải phóng hạn mức. Kiểm toán và sao lưu còn, nút tin nhắn cũ hết hiệu lực. Kiểm tra trước; xóa cấu hình nhóm trống khác lưu trữ đơn.

## Câu hỏi thường gặp

### Tôi có thể đăng nhập với chìa khóa cho bot tất cả trong một không?

Dùng chìa khóa quản lý của bot báo cáo trên trang đăng nhập báo cáo chuyên dụng.

### Làm thế nào để kết nối một nhóm?

Thêm bot này làm quản trị viên nhóm và mở báo cáo nhóm công cộng trong nhóm. Chọn nhóm trong thiết lập, kiểm tra quyền và lưu. Nhập nhóm ID nếu nhóm đã thiếu.

### Tên người dùng của khách hàng có thể thay thế UID không?

Không. UID của khách hàng là bắt buộc và tên người dùng là tùy chọn. Kiểm tra danh tính, số tiền, tiền tệ và thời hạn trước khi xuất bản.

### Làm sao tôi hoàn thành hay hủy báo cáo?

Yêu cầu hoàn thành hoặc hủy bỏ trong chi tiết đơn hàng. Kiểm tra xác nhận từ cả hai bên theo tình trạng và quyền hạn của đơn hàng. Bắt đầu quá trình không xác nhận thỏa thuận.
