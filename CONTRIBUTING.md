# Đóng góp cho OpenSec / Contributing

Cảm ơn bạn đã muốn đóng góp cho OpenSec, chương trình cộng đồng do Công ty Cổ phần HTI Group bảo trợ, không thu lợi nhuận, vì một Việt Nam an toàn trên không gian mạng. Mọi đóng góp đều có giá trị: quy tắc phát hiện, script, tài liệu, bản dịch, báo lỗi hay góp ý.

## Trước khi bắt đầu

- **Lỗ hổng bảo mật:** đừng mở issue công khai. Làm theo [SECURITY.md](SECURITY.md).
- **Lỗi hoặc đề xuất:** tìm trong danh sách issue của kho trước, chưa có thì mở issue mới, mô tả rõ bối cảnh và cách tái hiện.
- **Thay đổi lớn** (tính năng mới, đổi cấu trúc): mở issue để thảo luận trước khi viết mã, tránh mất công cả hai phía.

Ngôn ngữ: tiếng Việt hoặc tiếng Anh đều được, cho issue, pull request và tài liệu.

## Quy tắc bắt buộc về dữ liệu

OpenSec làm việc với dữ liệu an ninh của nhiều doanh nghiệp. Mọi đóng góp phải tuân thủ:

1. **Không đưa bí mật vào kho:** mật khẩu, khoá API, token, khoá riêng, service token Cloudflare. Dùng biến môi trường hoặc tệp mẫu như `.env.example`.
2. **Không đưa dữ liệu thật của doanh nghiệp:** log, tên máy, tên người dùng, địa chỉ IP nội bộ, cảnh báo hay ảnh chụp màn hình từ hệ thống thật. Dùng dữ liệu giả lập hoặc đã ẩn danh hoàn toàn.
3. **Không công bố IoC chưa được phép chia sẻ:** chỉ IoC từ nguồn công khai hoặc đã được gắn nhãn **TLP:CLEAR** mới được đưa vào kho công khai. Không bao giờ ghi tên doanh nghiệp bị tấn công.

Pull request vi phạm các quy tắc trên sẽ bị đóng, và nếu có bí mật bị lộ, chúng tôi sẽ thu hồi ngay rồi xoá khỏi lịch sử.

## Quy trình gửi pull request

1. Fork kho và tạo nhánh mới từ `main`, ví dụ `fix/ten-ngan-gon` hoặc `rule/phat-hien-brute-force-rdp`.
2. Viết thay đổi nhỏ, tập trung vào một việc. Cập nhật tài liệu nếu hành vi thay đổi.
3. Kiểm tra trước khi gửi (xem phần riêng cho từng loại đóng góp bên dưới).
4. Commit kèm **chữ ký DCO** (xem bên dưới) và mô tả rõ *vì sao* thay đổi.
5. Mở pull request, liên kết tới issue liên quan, mô tả cách bạn đã kiểm tra.

Ít nhất một người bảo trì sẽ xem xét. Có thể chúng tôi đề nghị chỉnh sửa trước khi gộp; đó là việc bình thường.

## Đóng góp quy tắc phát hiện (detection rules)

Quy tắc phát hiện của Community SOC được quản lý theo hướng "detection-as-code":

- Mỗi quy tắc nêu rõ: mục tiêu phát hiện, kỹ thuật **MITRE ATT&CK** tương ứng, nguồn log cần có, mức độ nghiêm trọng, và các trường hợp dễ báo nhầm (false positive) đã biết.
- Kèm dữ liệu kiểm thử giả lập cho thấy quy tắc kích hoạt đúng và không kích hoạt với hoạt động bình thường.
- Ưu tiên quy tắc ít báo nhầm: doanh nghiệp nhỏ không có người trực để lọc hàng trăm cảnh báo mỗi ngày.
- Không đưa vào kho IoC hoặc chi tiết có thể nhận diện thành viên (xem Quy tắc bắt buộc về dữ liệu).

## Đóng góp script và cấu hình

- Script phải chạy lặp lại được an toàn (idempotent) và dừng lại khi gặp lỗi.
- Không mở cổng dịch vụ ra Internet theo mặc định; dịch vụ web chỉ lắng nghe trên `127.0.0.1`.
- Ghim phiên bản image và gói phụ thuộc; không dùng tag `latest`.
- Mật khẩu, khoá sinh ngẫu nhiên khi cài đặt, không viết cứng trong mã.

## Đóng góp tài liệu

Tài liệu của OpenSec viết cho hai nhóm người đọc: chủ doanh nghiệp (cần hiểu rủi ro, không cần thuật ngữ) và người làm IT (cần lệnh, cấu hình cụ thể). Hãy viết câu ngắn, nói thẳng việc cần làm, và không dọa dẫm.

## Chữ ký DCO

Chúng tôi dùng [Developer Certificate of Origin](https://developercertificate.org/) (DCO) thay cho thoả thuận chuyển giao bản quyền. Bằng việc ký, bạn xác nhận mình có quyền gửi đóng góp đó theo giấy phép của kho.

Thêm chữ ký bằng cờ `-s` khi commit:

```
git commit -s -m "Thêm quy tắc phát hiện dò mật khẩu RDP"
```

Commit sẽ có dòng `Signed-off-by: Họ Tên <email@example.com>`.

## Giấy phép

Trừ khi kho ghi khác, mã nguồn của OpenSec dùng giấy phép **Apache License 2.0**. Đóng góp của bạn được cấp phép theo cùng giấy phép của kho mà bạn gửi vào.

## Ứng xử

Tôn trọng mọi người, góp ý vào nội dung chứ không nhắm vào cá nhân, và nhớ rằng nhiều người đóng góp là tình nguyện viên. Hành vi quấy rối, xúc phạm sẽ không được chấp nhận. Báo cáo vi phạm tới [baomat@opensec.vn](mailto:baomat@opensec.vn).

## Liên hệ

Câu hỏi chung: mở issue ở kho liên quan hoặc gửi email tới [baomat@opensec.vn](mailto:baomat@opensec.vn). Muốn tham gia lâu dài với vai trò chuyên gia tình nguyện? Xem [opensec.vn/tuyen-dung](https://opensec.vn/tuyen-dung/).

---

**English summary:** Contributions are welcome in Vietnamese or English. Never commit secrets, real member data or non-public IoCs (TLP:CLEAR only). Open an issue before large changes, keep pull requests focused, sign off commits with `git commit -s` (DCO), and report vulnerabilities privately per [SECURITY.md](SECURITY.md). Unless stated otherwise, repositories are licensed under Apache-2.0.
