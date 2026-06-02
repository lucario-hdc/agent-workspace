# Interview Gym Review Queue

Mục tiêu: lưu các chủ đề/câu hỏi cần ôn lại bằng spaced repetition. Câu đã yếu sẽ được hỏi lại dưới dạng biến thể, không lặp y chang.

## Review cadence gợi ý

- D+3: hỏi lại biến thể gần giống.
- D+7: hỏi biến thể khó hơn hoặc yêu cầu giải thích sâu hơn.
- D+14: hỏi trong bối cảnh mới.
- D+30: hỏi tổng hợp hoặc mock interview.

## Format

```md
## R-YYYYMMDD-XX - Tên review

Original date: YYYY-MM-DD
Next review: YYYY-MM-DD
Status: Pending / Done / Skipped
Linked error: E-YYYYMMDD-XX
Topic: ...
Review type: Variant / Tutor recap / Mock follow-up / Flashcard

Prompt idea:
- ...

Success criteria:
- ...
```

## Pending reviews

### R-20260602-01 - 9 quả bóng, 1 quả nặng hơn

Original date: 2026-06-02
Next review: 2026-06-05
Status: Pending
Linked error: E-20260602-01, E-20260602-02
Topic: Logic / balance scale / information branching
Review type: Variant

Prompt idea:
- Nếu có 9 quả bóng giống nhau, trong đó 1 quả nặng hơn, dùng cân thăng bằng, cần ít nhất mấy lần cân? Vì sao?

Success criteria:
- User chia 9 thành 3-3-3.
- User giải thích mỗi lần cân có 3 kết quả.
- User chứng minh 1 lần không đủ, 2 lần đủ.

### R-20260602-02 - Lower bound explanation practice

Original date: 2026-06-02
Next review: 2026-06-09
Status: Pending
Linked error: E-20260602-02
Topic: Communication / proof of optimality
Review type: Tutor recap

Prompt idea:
- Khi một interviewer hỏi “làm sao em biết cách này là tối ưu?”, em nên trả lời theo framework nào? Áp dụng vào bài cân bóng.

Success criteria:
- User nêu được lower bound + construction.
- User nói rõ “ít hơn không đủ” trước khi nói “cách này đủ”.
