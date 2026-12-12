# Việc làm Data

Website tổng hợp việc làm ngành data tại Việt Nam. Lương được quy đổi hết sang triệu VNĐ/tháng (ngoại tệ theo tỷ giá hiện tại, có dấu ≈). Chạy hoàn toàn miễn phí trên GitHub:

| File | Việc |
|---|---|
| `scrape.py` | Lấy job từ VietnamWorks, CareerViet, LinkedIn Jobs, Ybox, TopDev, Glints và trang tuyển dụng của các công ty: 19 ngân hàng (Vietcombank, VietinBank, Techcombank, VPBank, ACB, VIB…), chứng khoán (SSI, VNDIRECT, TCBS), VNPAY, VNG, MoMo, VNPT, NashTech, Grab, Endava, Samsung, NVIDIA, NAB, Prudential…; và job remote (xem mục Remote) |
| `local.py` | Lấy job từ ITviec, TopCV, CareerLink, JobsGo, Vieclam24h, ViecOi và trang tuyển dụng VietinBank (các trang chặn máy chủ GitHub) |
| `index.html` | Trang web: hai mục Việt Nam / Remote, lưới thẻ việc làm, rê chuột (hoặc chạm trên điện thoại) để xem nhanh, tìm kiếm (gõ không dấu cũng được), lọc theo mức lương, tỉnh thành, thời điểm đăng, kinh nghiệm, nguồn |
| `archive/` | Kho lưu trữ mọi job từng thấy, kể cả đã quá 30 ngày (trang web chỉ hiện 30 ngày gần nhất) |
| `archive.py` | Gộp kho thành cơ sở dữ liệu SQLite `archive.db` để truy vấn |

## Website

Link sẽ có dạng `https://vieclamdata.github.io`

Trang tự cập nhật 6 tiếng/lần. Nếu một nguồn bị hỏng (trang đổi giao diện hoặc chặn), workflow báo đỏ. Log sẽ ghi dòng `Nguồn cần kiểm tra: <tên>`. Các nguồn khác vẫn cập nhật bình thường. 

**Kỹ năng trên thẻ việc làm** được đọc từ mô tả tin theo danh sách `SKILLS` trong `scrape.py` (thêm kỹ năng = thêm một dòng tên + từ khóa). Tin nào danh sách không kèm mô tả thì `run()` đọc trang chi tiết của tin, mỗi tin một lần.

**Chương trình Management Trainee / Graduate / Future Leader / Quản trị viên tập sự**: tên thường không ghi "data", nên được giữ khi mô tả tin đòi kỹ năng data (SQL, Python, Power BI…, xem `TRAINEE_RE` và `DATA_SKILLS`).

Chỉ tin ở Việt Nam và đúng ngành data mới được lấy. Công ty tự làm trang tuyển dụng riêng thì mỗi trang một hàm (`vng`, `momo`, `be`, `vnpt`, `nashtech`, `seabank`, `msb`, `ssi`, `tcbs`, `vnpay` trong `scrape.py`), nằm trong `SOURCES` như các trang tuyển dụng. Trang nào đổi giao diện thì workflow báo đỏ với tên hàm đó. Đã thử nhưng chưa làm được: FPT, Tiki, Ahamove, BIDV, Kienlongbank, vì các trang này tải danh sách bằng JavaScript hoặc chặn API; VinBigData không còn cập nhật từ 2022.

**Logo:** trang tuyển dụng của công ty không kèm logo, nên logo lấy từ thư mục `logos/`, tên file là tên công ty viết không dấu, nối bằng gạch ngang (`Nam A Bank` → `logos/nam-a-bank.png`; `logos/vnpt.png` dùng cho mọi đơn vị có chữ VNPT). Thêm công ty mới thì thêm một file PNG vuông khoảng 160px, nền trong suốt hoặc trắng. Không có file thì dùng logo của tin khác cùng tên công ty (từ ITviec, TopCV...), vẫn không có thì trang hiện chữ cái đầu.

Cấp bậc kinh nghiệm được đoán từ tên vị trí ("Senior", "Trưởng phòng", "Intern", "CVCC"...). Nếu tên không ghi thì dùng nhãn cấp bậc của nguồn, cuối cùng là số năm kinh nghiệm. Từ khóa nằm ở `LEVELS` trong `scrape.py`.

**Số năm kinh nghiệm** ("2–3 năm", "5+ năm", "Không yêu cầu") lấy từ trường của nguồn (VietnamWorks, Glints, TopCV), nếu không có thì đọc từ mô tả tin ("Tối thiểu 2 năm kinh nghiệm", "3+ years of experience"...), xem `EXP_RE` trong `scrape.py`. Sửa `SKILLS` hoặc `EXP_RE` thì lần chạy sau tin cũ cũng được đọc lại từ mô tả đầy đủ trong kho. Kiểm tra sau khi sửa từ khóa: `python test_scrape.py`.

**Khung xem nhanh** chia mô tả tin thành các mục Mô tả công việc / Yêu cầu / Quyền lợi, mỗi mục một danh sách gạch đầu dòng (tối đa 8 ý). Mục được nhận ra từ tiêu đề trong mô tả ("Yêu cầu công việc", "3. QUYỀN LỢI:", "What you will do"...), xem `SECTIONS` trong `scrape.py`; tiêu đề lạ thì thêm từ khóa vào đó. Tin không có mô tả (trang chỉ có tên vị trí) thì hiện link sang trang gốc.

**Nghề định lượng** (Quant Analyst/Researcher/Developer, Actuary / định phí, mô hình rủi ro, kiểm định mô hình, kinh tế lượng) được giữ như tin data, xem `QUANT` trong `scrape.py`. "Định lượng" đứng một mình không tính vì còn là việc bếp, kho.

## Remote

Mục **Remote** trên trang web hiện job data làm từ xa, lấy từ các trang việc làm remote trong [awesome-remote-job](https://github.com/lukasz-madon/awesome-remote-job) có API hoặc RSS công khai: We Work Remotely, Remote OK, Remotive, Working Nomads, Real Work From Anywhere, Remote First Jobs (JobsCollider). Job remote nằm chung `jobs.json` với `region = "REMOTE"` (job Việt Nam là `"VN"`).

Chỉ giữ tin **người ở Việt Nam ứng tuyển được**: tin ghi toàn cầu (Worldwide, Anywhere), châu Á, APAC hoặc Việt Nam, xem `WORLD_RE` trong `scrape.py`. Tin "US Only", "Europe", "CET ± 3 giờ"... bị bỏ, nên mỗi lần chỉ còn khoảng 80–90 tin. Lương ngoại tệ quy đổi sang triệu VNĐ/tháng như tin Việt Nam; lương theo giờ tính 160 giờ/tháng.

Remotive, Remote OK, Remote First Jobs cho dùng API miễn phí với điều kiện ghi nguồn và link về tin gốc (trang web đã làm: dòng nguồn trên thẻ, nút ứng tuyển). Remotive xin gọi tối đa 4 lần/ngày, đúng nhịp 6 tiếng/lần của bot.

Đã thử nhưng không lấy: AI Dev Jobs (gần như toàn tin chỉ tuyển ở Mỹ), các trang còn lại trong danh sách không có API/RSS hoặc phải trả phí.

## Kho lưu trữ (cơ sở dữ liệu)

`jobs.json` / `local.json` chỉ giữ job 30 ngày gần nhất cho trang web. Mỗi lần chạy, mọi job còn được ghi vào kho `archive/<nguồn>-<tháng thấy lần đầu>.jsonl` (mỗi dòng một job). Bot ghi `archive/jobs-*`, `local.py` ghi `archive/local-*`, nên hai bên không xung đột.

Kho là file chữ để git chỉ lưu phần thay đổi. Sau mỗi lần chạy, bot tạo cơ sở dữ liệu SQLite `archive.db` từ toàn bộ kho và đăng lên Release `db` của repo (ghi đè bản cũ, không nằm trong lịch sử git nên repo không phình). Tải bản mới nhất, mở bằng DB Browser for SQLite, DBeaver, Python...:

**https://github.com/vieclamdata/vieclamdata.github.io/releases/download/db/archive.db**

Muốn tạo ngay trên máy (ví dụ vừa chạy `local.py`): `git pull` rồi `python archive.py`.

Kho lưu **toàn bộ thông tin** của tin, còn `jobs.json` chỉ giữ phần trang web cần: `full` = mô tả đầy đủ (mô tả, yêu cầu, quyền lợi; tin không kèm mô tả thì đọc từ trang chi tiết, mỗi tin một lần), `salary_raw` = lương ghi nguyên văn, `raw` = bản ghi gốc của nguồn (JSON từ API, hoặc chữ trên thẻ tin với trang HTML: hạn nộp, loại hình, số lượng...). Các trường này nằm ở `ARCHIVE_ONLY` trong `scrape.py`.

Kho được dựng lại từ lịch sử git từ tháng 9/2026; job bị xóa trước đó và không còn trong lịch sử thì không lấy lại được. Tin cào trước 16/10/2026 chưa có `full`, `raw`: tin còn đăng sẽ được bổ sung ở các lần chạy sau, tin đã gỡ thì chỉ có phần đã lưu trong `jobs.json` cũ.

## Chưa hỗ trợ

- **Indeed**: trang 1 đọc được (12/2026) nhưng từ trang 2 bị chặn; tìm "BI" khớp cả "thiết bị".
- **Glassdoor**: xếp theo độ liên quan (tin cũ hàng trăm ngày lên đầu), phần lớn lấy lại từ Indeed.
- **FPT, Tiki, Shopee**: trang tuyển dụng không hiện danh sách tin công khai (Shopee tải bằng JavaScript, không có API mở).
- **Devwork**: ẩn tên công ty khi chưa đăng nhập. **Navigos Search, Robert Walters, HRchannels**: chặn hoặc không có trang tìm kiếm.
- **123job, Joboko, Timviec365**: chủ yếu đăng lại tin từ trang khác → trùng lặp, nên không lấy.
