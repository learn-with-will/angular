# Course pack: Angular (khóa thí điểm)

Kế hoạch chung cho mọi khóa nằm ở **`course-shell/REVAMP_PLAN.md`**. Thư mục này chỉ chứa phần riêng của khóa
Angular, theo mục 3.2 của kế hoạch đó. Angular là khóa thí điểm (mục 7 của kế hoạch chung).

| File | Nội dung |
|---|---|
| [DIAGNOSIS.md](DIAGNOSIS.md) | Chẩn đoán khóa cũ (bước R1): số liệu và dẫn chứng |
| [OUTLINE.md](OUTLINE.md) | 3 chặng, 31 chương, 198 bài: slug, `kind`, `aliases`, nguồn. Nguồn duy nhất cho cấu trúc khóa |
| [topics.json](topics.json) | `content/topics.json` sinh từ OUTLINE |
| [BRIEFS.md](BRIEFS.md) | Mô tả 13 bài thí điểm (Chương 1 và 5) và thuật ngữ cho `glossary.json` |
| [SAMPLE_LESSON.md](SAMPLE_LESSON.md) | Bài 5.2 viết xong theo khuôn mới |
| `FEEDBACK.md` | (tạo khi có góp ý ở cổng duyệt) |

Chỗ làm: worktree `learning-portal/angular-pilot`, nhánh `revamp/pilot`. Khi bắt đầu, chép thư mục này vào đó.
Đổi bài hoặc chương: sửa `OUTLINE.md` trước, rồi sinh lại `topics.json` (`npm run revamp:outline -- ../angular-pilot --write`
trong `course-shell`, sau khi có việc S15).
