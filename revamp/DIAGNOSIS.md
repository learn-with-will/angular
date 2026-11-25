# Chẩn đoán khóa Angular cũ

Kết quả bước R1 (mục 6.3 của `course-shell/REVAMP_PLAN.md`) cho khóa Angular, lập ngày 2026-11-20.
Đo trên 212 bài `bites` ở commit `e64f8dc`.

| Số liệu | Giá trị |
|---|---|
| Số bài | 212, trong 14 chủ đề |
| Loại bài | api 70, technique 55, concept 47, pitfall 24, pattern 11, tool 5 |
| Tiêu đề chỉ là tên API | 42 |
| Tiêu đề bắt đầu bằng "Pitfall:" | 24 |
| Bài có mục *Go deeper* | 212 / 212 |
| Bài chỉ có bảng làm visual | 144 (68%) |
| Bài có sơ đồ | 58 |
| Bài có ảnh | 0 |
| Độ dài câu | trung vị 14 từ; 495 câu dài hơn 25 từ |

## Chẩn đoán: từ phản hồi đến nguyên nhân

### 1. "Chia chủ đề và bài học kỳ cục"

| Bằng chứng | Hệ quả cho người học |
|---|---|
| Thanh bên và nút Trước/Sau đi theo A–Z: [`lesson.ts:105`](../../course-shell/src/app/features/lesson/lesson.ts) ghi *"Every bite in this lesson's topic, A–Z, for the side outline and prev/next"*. Manifest cũng sắp theo slug ([`generate-manifest.mjs:205`](../../course-shell/scripts/generate-manifest.mjs)) | Chủ đề *Getting started* đọc theo thứ tự: Modern Angular defaults → ng generate → ng new → … → **What Angular is** (cuối cùng). Chủ đề *Components* mở đầu bằng `afterNextRender()` |
| Trang chủ: *"212 short lessons, one idea each, in any order"*, nút chính là **Surprise me** và **Browse A–Z** | Sản phẩm được thiết kế như sổ tra cứu, không phải khóa học cho người mới |
| Bài cần kiến thức của chủ đề sau: *components* (thứ 2) và *templates* (3) dùng `signal()` dạy ở *signals* (4); *http* (9) có bài "Requests are cold" cần Observable dạy ở *rxjs* (10); `async pipe` ở chủ đề 5 | Người học gặp khái niệm chưa ai giải thích |
| "Ngăn kéo tạp": *architecture* chứa 6 bài TypeScript, micro frontends, `@defer`, route providers; *performance* chứa SSR và kéo thả CDK; *di* chứa facade và optimistic update | Không đoán được bài nằm ở đâu, chủ đề không có mục tiêu chung |
| Một ý rải ở nhiều bài: dọn dẹp tài nguyên ở 4 bài thuộc 4 chủ đề (`ng-on-destroy`, `pitfall-forgotten-cleanup`, `unsubscribe-cleanup`, `effect-cleanup`); two-way binding 2 bài; pure pipe 2 bài; lazy loading 3 bài | Lặp lại, người học không biết bài nào là "bài chính" |
| Quy tắc 3–5 phút (≈ 330 từ tối thiểu): 212/212 bài có *Go deeper*; 6 bài CVA, 5 bài Cypress, 7 bài interceptor | Bài nhập môn bị nhồi chi tiết nâng cao; chủ đề khó bị chặt vụn, đọc "cụt ngủn" |

### 2. "Tiêu đề chưa hợp lý"

- 42 tiêu đề chỉ là tên API: `signal()`, `ngProjectAs`, `@Component`, *useClass, useValue, useFactory, useExisting*,
  *combineLatest, forkJoin, zip, withLatestFrom*.
- 24 tiêu đề bắt đầu bằng *Pitfall:*, tách lỗi ra xa bài dạy cách làm đúng.
- Tiêu đề dạng khẩu hiệu, phải đọc bài mới hiểu: *Requests are cold*, *Interceptor order is design*,
  *Annotate the boundaries, infer the rest*.
- Bốn kiểu đặt tên trộn lẫn (tên API, câu khẳng định, danh từ, "Pitfall: …"), nên danh sách bài không đọc
  được như một lộ trình.

### 3. "Ngôn từ khó hiểu, rắc rối, cụt ngủn"

Câu không quá dài (trung vị 14 từ). Cái khó nằm ở chỗ khác:

- **Thuật ngữ đi trước giải thích.** Câu đầu của bài *Injection context*: "a moment when Angular is actively
  creating something and knows which **injector** to use". Người mới chưa biết injector là gì.
- **Nhắc trước thứ chưa học.** Bài `signal()` nhắc `computed()`, `effect()`, "re-check the whole tree",
  `Object.is`, `.mutate()` và `asReadonly()`, trong khi đây là bài nhập môn.
- **Nói kết luận, thiếu bước ở giữa.** Ví dụ: "There is no `.mutate()`. Signals treat their value as
  immutable." Người mới không biết `.mutate()` là gì, cũng không cần biết.
- **Một ý nói ba lần** (`summary`, *In one line*, *Remember*), trong khi phần giải thích ở giữa lại ngắn.
- **Danh từ trừu tượng**: idempotent, memoization, cold, cross-cutting, model → view.

### 4. "Thiếu ảnh minh họa, ví dụ chưa tường minh"

- Ở 144 bài (68%), "hình minh họa" duy nhất là một bảng. Quy tắc hiện tại
  ([CONTENT_GUIDE.md](../../course-shell/CONTENT_GUIDE.md)) bắt mỗi bài phải có một visual và cho bảng được
  tính là visual, nên người viết thêm bảng cho đủ. Trong khi đó, chỗ thật sự cần sơ đồ (luồng thực thi, dữ
  liệu đi qua các phần) thì chỉ 58 bài có.
- Mỗi bài một ví dụ "đồ chơi" khác nhau (`Counter`, `StarRating`, `MyService`, `Hello`), không ghi tên file,
  không cho thấy code chạy ra cái gì.
- Có khẳng định sai vì chưa chạy thử. Bài `pitfall-mutating-signal-array` nói `push()` vào mảng trong signal
  thì "changes nothing on screen". Chạy thật trên Angular 22.3 trong một hàm xử lý click: trang **vẫn cập
  nhật** số lượng, còn tổng tiền tính bằng `computed()` thì **đứng yên ở $0**. Lỗi có thật, nhưng triệu
  chứng bài cũ mô tả sai.
- Có ví dụ chỉ chạy trên một số phiên bản: **6 bài** viết arrow function trong template, như
  `(click)="count.update(n => n + 1)"`. Angular 20.3 báo *Parser Error: Unexpected token >*, Angular 22.3
  thì biên dịch được. Khóa ghi "Angular 20 and later", nên những ví dụ này phải ghi phiên bản (`since`)
  hoặc đổi sang gọi method.

### 5. "Thiết kế bài học khó nắm bắt"

Khuôn hiện tại: *In one line → The idea → See it → Go deeper → Watch out → Remember*.

- Đi từ khái niệm đến ví dụ, nên người mới đọc lý thuyết trước khi thấy mình cần nó.
- Không có mục tiêu ("sau bài này bạn làm được gì"), không ghi bài cần học trước, không có "bài tiếp theo".
- *Go deeper* bắt buộc, nên bài nào cũng có một phần vượt sức người mới.
- *Watch out* hay nói về lỗi của thứ chưa học.

