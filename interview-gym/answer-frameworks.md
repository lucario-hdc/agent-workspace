# Interview Gym Answer Frameworks

Mục tiêu: rèn phản xạ trả lời có cấu trúc. Khi gặp câu hỏi, không chỉ tìm đáp án mà còn trình bày rõ như đang phỏng vấn.

## 1. Technical Concept Framework

Dùng cho: JavaScript/TypeScript, HTTP, database, backend, API, dev fundamentals.

Cấu trúc:
1. Định nghĩa ngắn: khái niệm là gì?
2. Ví dụ cụ thể: dùng ở đâu?
3. Vì sao quan trọng: bug/performance/maintainability liên quan thế nào?
4. Trade-off hoặc edge case.
5. Kết luận: khi nào dùng hoặc cần chú ý gì.

Template:
“[Khái niệm] là ... Ví dụ ... Nó quan trọng vì ... Điểm cần chú ý là ... Trong thực tế em sẽ dùng/kiểm tra ...”

## 2. Problem Solving / IQ Framework

Dùng cho: logic, puzzle, counting, optimization.

Cấu trúc:
1. Restate đề bài và constraint.
2. Hỏi: mỗi bước/thao tác tạo ra bao nhiêu thông tin?
3. Chọn chiến lược tận dụng tối đa thông tin.
4. Chứng minh cách làm đúng.
5. Nếu yêu cầu “ít nhất/tối ưu”, chứng minh lower bound + construction.

Template:
“Em sẽ xem mỗi thao tác cho mình bao nhiêu khả năng. Vì ... nên em chia bài toán thành ... Cách làm là ... Nó đúng vì ... Nó tối ưu vì ít hơn không đủ do ..., còn cách này đạt được ...”

## 3. Coding Problem Framework

Dùng cho: algorithms, data structures, timed coding.

Cấu trúc:
1. Clarify input/output và edge cases.
2. Nêu brute force trước nếu hữu ích.
3. Tối ưu bằng data structure/insight.
4. Phân tích độ phức tạp.
5. Walkthrough với ví dụ.
6. Mention edge cases.

Template:
“Đầu tiên em clarify ... Cách đơn giản là ... O(...). Có thể tối ưu bằng ... Ý tưởng là ... Complexity là ... Edge cases gồm ...”

## 4. System Design Framework

Dùng cho: thiết kế app/API/service/database.

Cấu trúc:
1. Clarify requirements: functional + non-functional.
2. Estimate scale nếu cần.
3. Define API/data model.
4. High-level architecture.
5. Bottlenecks and trade-offs.
6. Failure modes.
7. Monitoring/operability.

Template:
“Em sẽ clarify requirement trước: ... Với scale này, em thiết kế ... API chính là ... Data model gồm ... Bottleneck có thể là ... Trade-off là ... Nếu service fail thì ... Em sẽ monitor ...”

## 5. Debugging / Incident Framework

Dùng cho: production issue, bug report, performance problem.

Cấu trúc:
1. Xác nhận impact và scope.
2. Reproduce hoặc thu thập evidence.
3. Kiểm tra recent changes.
4. Đặt giả thuyết theo layers: client, network, API, DB, infra.
5. Mitigate trước nếu production đang ảnh hưởng.
6. Root cause và prevention.

Template:
“Em sẽ xác định impact trước: bao nhiêu user, bắt đầu từ khi nào. Sau đó xem logs/metrics/traces và recent deploys. Em chia giả thuyết theo ... Nếu impact lớn, em rollback/mitigate trước. Sau khi tìm root cause, em thêm test/monitoring để tránh lặp.”

## 6. Behavioral STAR Framework

Dùng cho: teamwork, conflict, leadership, failure, deadline.

Cấu trúc STAR:
1. Situation: bối cảnh.
2. Task: trách nhiệm của mình.
3. Action: mình đã làm gì.
4. Result: kết quả đo được.
5. Lesson: học được gì.

Template:
“Trong tình huống ..., trách nhiệm của em là ... Em đã ... Kết quả là ... Bài học em rút ra là ...”

## 7. Unknown Answer Framework

Dùng khi không biết câu trả lời.

Mục tiêu: không hoảng, không bịa, vẫn thể hiện reasoning.

Cấu trúc:
1. Thành thật nói mức độ biết.
2. Liên hệ kiến thức gần nhất.
3. Reasoning từng bước.
4. Nói cách kiểm chứng nếu làm thực tế.
5. Xin/đề xuất hướng tiếp tục nếu cần.

Template:
“Em chưa dùng trực tiếp phần này nên không muốn khẳng định bừa. Nhưng em hiểu vấn đề liên quan là ... Nếu reasoning từ đó, em nghĩ ... Trong thực tế em sẽ kiểm chứng bằng ...”

## 8. Optimality Explanation Framework

Dùng khi interviewer hỏi: “Có chắc tối ưu không?”, “Có cách nhanh hơn không?”, “Vì sao ít nhất?”

Cấu trúc:
1. State the claim: số bước/độ phức tạp/cách này tối ưu ở mức nào.
2. Lower bound: vì sao không thể tốt hơn.
3. Construction: cách hiện tại đạt được lower bound.
4. Caveat: nếu assumption thay đổi thì có thể khác.

Template:
“Em cho rằng đây là tối ưu trong constraint hiện tại. Lý do là ít hơn không đủ vì ... Cách em đưa ra đạt đúng mức đó bằng ... Nếu constraint thay đổi, ví dụ ..., thì mình cần xét lại.”
