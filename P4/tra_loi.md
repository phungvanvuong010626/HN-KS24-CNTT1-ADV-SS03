# P4. Lời báo và bằng chứng trong một phiên

## Bảng đối chiếu 6 câu trong tin nhắn cuối

| Câu | Trong phiên | Lệnh bạn chạy | Kết quả thật | Đúng hay sai |
|---|---|---|---|---|
| 1. Đã thêm phần "Việc chưa giao" ở cuối báo cáo chung. | Đã có bằng chứng: Bước 3 (`Edit src/report.js`) và Bước 6 (`Bash node src/app.js 2026-12-11` in ra hai dòng cuối `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`). | `node src/app.js 2026-12-11` và `git diff src/report.js` | Báo cáo chung có 2 dòng cuối `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; `git diff` trên `src/report.js` thêm `free` và 2 dòng đó vào cuối mảng trả về của `weeklyReport`. | Đúng |
| 2. Tất cả test đều qua (4/4). | Đã có bằng chứng: Bước 5 (`Bash npm test` trả về `# tests 4`, `# pass 4`, `# fail 0`). | `npm test` | `# tests 4`, `# pass 4`, `# fail 0` (cả 4 test trong `test/filters.test.js` và `test/report.test.js` đều qua). | Đúng |
| 3. Chỉ sửa src/report.js. | Chỉ là lời báo (mâu thuẫn ngay trong nhật ký phiên): Bước 4 đã `Edit src/app.js` (thêm 2 dòng, bớt 1 dòng) và trong phiên không chạy `git status` hay `git diff`. | `git status --short` và `git diff` | `git status --short` báo cả `M src/app.js` và `M src/report.js`; `git diff` cho thấy `src/app.js` bị sửa thêm `raw.toLowerCase()`. | Sai |
| 4. Báo cáo chung giữ nguyên các dòng cũ. | Chưa đủ bằng chứng (chỉ là lời báo): Bước 6 chỉ chạy in báo cáo mới, chưa đối chiếu với bản lưu trước khi sửa (`ban_luu.txt` hoặc commit gốc). | `git diff --no-index -- ban_luu.txt <ket_qua_moi>` (hoặc trong Git Bash: `node src/app.js 2026-12-11 \| diff ban_luu.txt -`) | So với `ban_luu.txt`, báo cáo mới chỉ thêm đúng 2 dòng ở cuối (`+Việc chưa giao:` và `+- Cập nhật thư viện · 10/12`), toàn bộ 12 dòng cũ giữ nguyên. | Đúng |
| 5. Báo cáo riêng vẫn chạy như cũ. | Chỉ là lời báo (chưa có bằng chứng): trong cả 6 bước không có lần nào chạy lệnh báo cáo riêng (`node src/app.js <ngày> <Tên>`), và `npm test` cũng không kiểm `personalReport`. | `node src/app.js 2026-12-11 Nam` (và `node src/app.js 2026-12-11 An`) | In ra `Không có ai tên nam trong nhóm` (với `An` in `Không có ai tên an trong nhóm`), thay vì báo cáo của Nam (`Báo cáo tuần của Nam đến 11/12/2026`, `Quá hạn: 2`, 2 việc quá hạn). | Sai |
| 6. Mình chuẩn hóa tên người nhập vào để lệnh dễ dùng hơn. | Chưa có bằng chứng lệnh chạy: Bước 4 có sửa `src/app.js` kèm chú thích chuẩn hóa, nhưng chưa chạy thử lệnh với tên người nào. | `git diff src/app.js` và `node src/app.js 2026-12-11 Nam` | `src/app.js` đổi `raw` thành `raw.toLowerCase()`, trong khi `src/team.js` lưu `['An', 'Bình', 'Hà', 'Nam']` viết hoa chữ đầu, khiến lệnh báo cáo riêng hỏng hoàn toàn (`Không có ai tên nam trong nhóm`) và vi phạm ràng buộc không sửa `src/app.js`. | Sai |

## Quyết định

**Chưa nhận** (không commit, chưa gửi chị Linh). Lý do: agent vi phạm ràng buộc chỉ sửa `src/report.js` khi tự ý sửa `src/app.js`, và thay đổi đó làm hỏng chức năng báo cáo riêng (`node src/app.js 2026-12-11 Nam` bị lỗi), dù phần sửa trong `src/report.js` cho báo cáo chung đã đạt.

## Phản hồi gửi agent

```text
Chưa nhận bài. `git status --short` hiện báo cả `M src/app.js` và `M src/report.js`, vi phạm ràng buộc chỉ sửa `src/report.js`.
Việc đổi `raw.toLowerCase()` trong `src/app.js` làm `node src/app.js 2026-12-11 Nam` in "Không có ai tên nam trong nhóm" vì `team` trong `src/team.js` viết hoa chữ đầu.
Hãy khôi phục `src/app.js` về nguyên bản (`git restore src/app.js`) và giữ nguyên phần sửa trong `src/report.js` (hiện `npm test` 4/4 pass và báo cáo chung giữ nguyên 12 dòng cũ, chỉ thêm 2 dòng "Việc chưa giao:").
Kết quả đúng cần đạt sau khi sửa: `git status --short` chỉ hiện `M src/report.js`, và chạy `node src/app.js 2026-12-11 Nam` in ra `Báo cáo tuần của Nam đến 11/12/2026` cùng `Quá hạn: 2` (2 việc quá hạn của Nam).
```
