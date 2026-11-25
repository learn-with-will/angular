# Feedback: Angular revamp

Góp ý của chủ khóa ở các cổng duyệt, và cách đã xử lý (mục 9.1 của `course-shell/REVAMP_PLAN.md`).

| Ngày | Cổng / bài | Góp ý | Cách xử lý |
|---|---|---|---|
| 2026-11-25 | R3 · OUTLINE.md | Chủ khóa cho làm tiếp ("do next step"), không có góp ý về outline | Coi là đã duyệt; bắt đầu R4 (13 bài thí điểm, 16 câu quiz) |
| 2026-11-25 | R4 · 13 bài thí điểm | "Approved, continue": đồng ý giọng văn và khuôn bài, không góp ý thêm | Thí điểm qua cổng duyệt. Bốn bài học rút ra khi viết đã thêm vào mục 4 của `REVAMP_PLAN.md`; tiếp theo là Đợt 2 của shell rồi R5 |

## Ghi chú khi viết R4 (2026-11-25)

Khác với `BRIEFS.md`, đã chạy thử lại trên Angular CLI 22.3.0, Node 24.22.1, Windows:

- 1.3: lệnh dùng `ng new cafe --style=css --ssr=false --ai-config=none` thay vì trả lời câu hỏi, vì câu hỏi
  SSR là yes/no và câu AI tools là danh sách chọn nhiều; cách bấm phím chưa chạy thử được ở chế độ hỏi đáp.
- 1.5: thêm lỗi thật khi đổi selector: trang trắng, console báo `NG05104`.
- 5.1: `(click)="add"` không im lặng: terminal cảnh báo `NG8111: Function in event binding should be invoked: add()`.
- 5.4: `(keyup.Enter)` (chữ hoa) vẫn chạy, nên không phải lỗi. Lỗi thật: `(keyup)` thiếu `.enter` hiện "Code S applied" ngay chữ đầu.
  Bỏ phần keydown/keyup và bảng phím (chưa chạy thử từng trường hợp).
- 5.6: khi `count` cũng là `computed`, dùng `push()` thì **cả** "Drinks in your order: 0" và "Total $0" đứng yên, chỉ danh sách
  món vẫn tăng (brief ghi số món tăng, chỉ đúng khi template đọc thẳng `cart().length`).
- 5.7: "3 drinks $13" đổi thành "Drinks in your order: 3" và "Subtotal $13" (tránh "1 drinks", khớp với 5.2 và 5.5).
- Tiêu đề giữ đúng OUTLINE nhưng bỏ dấu backtick (giao diện hiện nguyên ký tự); chip `api` chỉ thêm khi tiêu đề chưa có tên API.
- Không dùng ảnh: hỗ trợ ảnh trong bài là việc S12 (Đợt 2 của shell).

## Ghi chú khi viết chương 2 (R5, 2026-11-25)

Chạy thử trên Angular CLI 22.3.0, TypeScript 6.0.3:

- `ng serve` **không theo dõi** một file `.ts` mới mà chưa file nào import: thêm lỗi vào đó thì không rebuild, trình duyệt
  không báo gì. Vì vậy bài 2.1–2.3 cho người học thử ngay trong `app.ts`, và bài 2.4 mới tách `Drink` ra `drink.ts`.
- Bỏ hết `export` ở `drink.ts` thì lỗi là `TS2306: File '…/drink.ts' is not a module.` (không phải `TS2459`; lỗi đó chỉ
  xuất hiện khi file còn export thứ khác).
- Gõ sai `prize` thì TypeScript báo `TS2561` kèm "Did you mean to write 'price'?".
- Template đọc được field `private` mà không báo lỗi, nên bài 2.3 không nói "template không đọc được private"; chỉ nói
  `protected` là lựa chọn của style guide Angular.
- `method` chuyển `definedIn` từ bài 5.1 sang 2.3. Hai ghi chú thuật ngữ còn lại (`TypeScript` ở 1.4, `import` ở 1.6) là
  chỗ đã giải thích ngay trong bài, giữ nguyên.
