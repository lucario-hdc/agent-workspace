# Interview Gym Error Bank

Mục tiêu: lưu lại các lỗi tư duy, lỗi kiến thức, lỗi diễn đạt, hoặc phản xạ phỏng vấn cần sửa. Không chỉ tránh lặp câu hỏi; quan trọng hơn là tránh lặp pattern lỗi.

## Cách dùng

Mỗi khi user trả lời xong, nếu có lỗi đáng nhớ thì thêm vào đây.

Format:

```md
## E-YYYYMMDD-XX - Tên lỗi ngắn

Date: YYYY-MM-DD
Source question: weekly/YYYY-Www.md#...
Category: Logic / Coding / JS-TS / System Design / Debugging / Behavioral / Product Mindset / Communication
Severity: Low / Medium / High
Status: Open / Improving / Resolved

Pattern:
- Mô tả lỗi lặp lại hoặc điểm yếu.

Example from answer:
- Trích hoặc tóm tắt cách user trả lời.

Why it matters:
- Vì sao lỗi này làm giảm điểm khi phỏng vấn.

Correction rule:
- Quy tắc sửa ngắn gọn.

Practice next:
- Câu biến thể hoặc bài luyện tiếp theo.
```

## Active errors

### E-20260602-01 - Tư duy nhị phân khi công cụ có 3 trạng thái

Date: 2026-06-02
Source question: weekly/2026-W23.md - 8 quả bóng, 1 quả nặng hơn
Category: Logic / Problem Solving
Severity: Medium
Status: Open

Pattern:
- Khi gặp bài cân thăng bằng, user chia đôi 4-4 như binary search, chưa tận dụng việc mỗi lần cân có 3 kết quả: trái nặng, phải nặng, cân bằng.

Example from answer:
- “Chia đôi để cân, 3 lần là ra.”

Why it matters:
- Trong phỏng vấn, cách này có thể đúng nhưng chưa tối ưu. Interviewer thường đánh giá khả năng tận dụng toàn bộ thông tin từ công cụ/constraint.

Correction rule:
- Trước khi chọn chiến lược, hỏi: “Mỗi thao tác tạo ra bao nhiêu kết quả phân biệt?” Nếu là cân thăng bằng, nghĩ theo 3 nhánh thay vì 2 nhánh.

Practice next:
- Biến thể 9 quả bóng, 1 quả nặng hơn.
- Biến thể 12 quả bóng, 1 quả khác trọng lượng nhưng chưa biết nặng hay nhẹ.

### E-20260602-02 - Chưa chứng minh lower bound khi nói “ít nhất”

Date: 2026-06-02
Source question: weekly/2026-W23.md - 8 quả bóng, 1 quả nặng hơn
Category: Logic / Communication
Severity: Medium
Status: Open

Pattern:
- User đưa ra số lần cân nhưng chưa chứng minh vì sao số lần đó là ít nhất.

Example from answer:
- “Có chắc chắn là ít nhất và chắc chắn nhất.”

Why it matters:
- Khi interviewer hỏi “tối ưu không?”, cần chứng minh cả hai vế: ít hơn không thể, và cách hiện tại làm được.

Correction rule:
- Với câu tối ưu/ít nhất, trả lời theo 2 bước:
  1. Lower bound: vì sao ít hơn không đủ.
  2. Construction: cách làm đạt được bound đó.

Practice next:
- Giải thích vì sao 2 lần cân đủ cho 9 quả.
- Giải thích Big O tối ưu cho một bài array/hash map đơn giản.
