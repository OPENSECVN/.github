# Chính sách bảo mật / Security Policy

OpenSec là chương trình cộng đồng về an ninh mạng, nên chúng tôi rất coi trọng các báo cáo lỗ hổng trong chính dự án của mình. Cảm ơn bạn đã giúp OpenSec an toàn hơn.

## Phạm vi

Chính sách này áp dụng cho:

- Mọi kho mã nguồn thuộc tổ chức [OPENSECVN](https://github.com/OPENSECVN) trên GitHub.
- Website [opensec.vn](https://opensec.vn) và các tên miền phụ do OpenSec vận hành.

Không thuộc phạm vi: hệ thống của các doanh nghiệp thành viên hoặc khách hàng của OpenSec, dịch vụ của bên thứ ba (GitHub, Cloudflare, Google…). Hãy báo trực tiếp cho chủ sở hữu các hệ thống đó.

## Cách báo cáo

**Xin đừng mở issue, pull request hay thảo luận công khai về lỗ hổng.**

Gửi email tới **[baomat@opensec.vn](mailto:baomat@opensec.vn)** với tiêu đề bắt đầu bằng `[SECURITY]`, gồm:

- Kho hoặc trang bị ảnh hưởng, phiên bản hoặc commit nếu có.
- Mô tả lỗ hổng và ảnh hưởng có thể xảy ra.
- Các bước tái hiện, bằng chứng khái niệm (PoC) tối thiểu cần thiết.
- Cách bạn muốn được ghi nhận (tên, nickname, hoặc ẩn danh).

Bạn cũng có thể dùng tính năng [Private vulnerability reporting](https://docs.github.com/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) của GitHub ở kho tương ứng nếu tính năng này được bật.

## Chúng tôi phản hồi thế nào

| Bước | Thời gian mục tiêu |
|---|---|
| Xác nhận đã nhận báo cáo | 2 ngày làm việc |
| Đánh giá ban đầu và mức độ nghiêm trọng | 7 ngày làm việc |
| Khắc phục và công bố phối hợp | Tối đa 90 ngày, sớm hơn với lỗi nghiêm trọng |

Chúng tôi sẽ thông báo tiến độ cho bạn, thống nhất thời điểm công bố, và ghi nhận đóng góp của bạn trong thông báo bảo mật nếu bạn đồng ý. OpenSec là chương trình không thu lợi nhuận và hiện **không có chương trình trả thưởng** (bug bounty).

## Nghiên cứu thiện chí

Chúng tôi sẽ không khởi kiện hay yêu cầu xử lý đối với nghiên cứu bảo mật được thực hiện thiện chí và tuân thủ các điều sau:

- Chỉ kiểm tra trong phạm vi nêu trên, và dừng lại ngay khi đã chứng minh được lỗ hổng.
- Không truy cập, sửa đổi, tải về hay lưu giữ dữ liệu không phải của bạn, đặc biệt là dữ liệu cá nhân. Nếu vô tình truy cập, hãy dừng lại, báo cho chúng tôi và xoá dữ liệu đó.
- Không làm gián đoạn dịch vụ: không tấn công từ chối dịch vụ (DoS), không quét với cường độ gây ảnh hưởng, không gửi thư rác.
- Không lừa đảo, giả danh hay tấn công phi kỹ thuật (social engineering) nhân viên, tình nguyện viên hay thành viên của OpenSec; không tấn công vật lý.
- Giữ bí mật thông tin lỗ hổng cho đến khi được khắc phục hoặc hết thời hạn công bố phối hợp.

Cam kết này không thay thế quy định pháp luật và không áp dụng cho hệ thống của bên thứ ba.

---

**English summary:** Please report vulnerabilities in OPENSECVN repositories or opensec.vn privately to **baomat@opensec.vn** (subject starting with `[SECURITY]`); do not open public issues. We aim to acknowledge within 2 business days, assess within 7 business days, and fix and coordinate disclosure within 90 days. We do not offer bug bounties. Good-faith research that stays in scope, avoids personal data, causes no service disruption and keeps findings confidential until fixed will not be pursued legally by OpenSec.
