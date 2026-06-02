     1|     1|# Daily Interview Gym
     2|     2|
     3|     3|Mục tiêu: rèn trí óc, kiến thức dev, phản xạ phỏng vấn, và khả năng xử lý câu chưa biết.
     4|     4|
     5|     5|Lịch: mỗi ngày 14:00 qua Telegram.
     6|     6|
     7|     7|Cách luyện:
     8|     8|1. Teo gửi 1 thử thách chính mỗi ngày.
     9|     9|2. Bạn trả lời như đang phỏng vấn thật.
    10|    10|3. Teo chấm theo correctness, clarity, depth, structure, confidence.
    11|    11|4. Nếu chưa biết, Teo chuyển sang Tutor Mode và dạy từ gốc.
    12|    12|5. Điểm yếu sẽ được gom lại để ôn dần.
    13|    13|
    14|    14|Loại câu hỏi sẽ được đan lẫn:
    15|    15|- IQ / logic / problem solving
    16|    16|- Coding / data structures / algorithms
    17|    17|- JavaScript / TypeScript / dev fundamentals
    18|    18|- Backend / API / database
    19|    19|- System design / architecture
    20|    20|- Debugging / production incident
    21|    21|- Behavioral / communication
    22|    22|- Product mindset / tình huống đi làm
    23|    23|
    24|    24|Nguyên tắc:
    25|    25|- Không cần trả lời hoàn hảo ngay.
    26|    26|- Ưu tiên cách suy nghĩ rõ ràng hơn là đoán đáp án.
    27|    27|- Với câu chưa biết, luyện cách bình tĩnh reasoning thay vì hoảng.
    28|    28|
    29|
    30|## Weekly log convention
    31|
    32|Mỗi tuần dùng 1 file trong `weekly/YYYY-Www.md`. File này ghi lại:
    33|- câu hỏi đã hỏi
    34|- câu trả lời của user nếu có
    35|- giải thích / đáp án mẫu
    36|- điểm yếu cần ôn
    37|- follow-up
    38|
    39|Mục tiêu: tránh lặp câu hỏi và có lịch sử review rõ ràng.
    40|

## Upgrade: Error Bank + Review Queue

Daily Interview Gym dùng thêm 3 file:

- `error-bank.md`: lưu pattern lỗi tư duy/kiến thức/diễn đạt cần sửa.
- `review-queue.md`: lưu câu/chủ đề cần hỏi lại bằng spaced repetition.
- `answer-frameworks.md`: lưu khung trả lời để luyện phản xạ phỏng vấn.

Sau mỗi lần user trả lời, Teo nên:
1. Ghi câu hỏi + câu trả lời + giải thích vào file tuần hiện tại trong `weekly/`.
2. Nếu có lỗi đáng nhớ, thêm vào `error-bank.md`.
3. Nếu cần ôn lại, thêm biến thể vào `review-queue.md`.
4. Nếu thiếu cấu trúc trả lời, gợi ý framework phù hợp từ `answer-frameworks.md`.
5. Cuối tuần, script push sẽ commit/push các thay đổi `interview-gym` lên GitHub.
