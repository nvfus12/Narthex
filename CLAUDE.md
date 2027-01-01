# Narthex — Bộ tài liệu xây dựng LLM (tiếng Việt)

Dự án: bộ tài liệu kỹ thuật hướng dẫn chi tiết, ở cấp độ thực thi, cách xây dựng LLM từ cơ bản đến kiến trúc và kỹ thuật nâng cao, gồm mọi vấn đề gặp phải và cách khắc phục, đến phát hành, vận hành, bảo trì và cập nhật.

## Quyết định đã chốt (với chủ dự án)

- **Hướng C:** tài liệu công khai cho cộng đồng tiếng Việt. Chia thành nhiều "quyển" theo vai trò (ví dụ: Nền tảng, Huấn luyện, Hạ tầng, Vận hành), mỗi quyển đọc độc lập được.
- **Độ sâu:** sâu và chi tiết nhất ở mọi phần, gồm cả quy mô rất lớn. Ngân sách và phần cứng không phải giới hạn của nội dung.
- **Mức nền người đọc:** đã học xong Deep Learning Specialization (Andrew Ng). Coi là đã biết: backprop, khởi tạo, regularization, Adam, batch norm, chiến lược dự án ML, CNN, RNN/LSTM, word embedding, attention và Transformer mức giới thiệu. Không viết lại các phần này. Trang khóa học ghi khóa dùng "Python and TensorFlow" (đã chuyển sang TensorFlow 2) và không nhắc đến NumPy (nguồn [1] trong `outline.md`, kiểm chứng 2026-12-31). Vì vậy cần một chương chuyển tiếp sang PyTorch (chương 0.3).
- **Ba track quy mô.** Mỗi chương ghi rõ áp dụng cho track nào:
  - T1 Học tập: 10M–150M tham số, 1 GPU
  - T2 Thực chiến: 1B–8B, 8–256 GPU
  - T3 Quy mô lớn: 30B+ hoặc MoE, hàng nghìn GPU

## Công bố và giấy phép (chốt ngày 2027-01-01)

- Repo public: https://github.com/nvfus12/Narthex (nhánh `main`, tạo ngày 2027-01-01). Chỉ push khi chủ dự án xác nhận.
- Git trong repo này dùng tên "Phu Nguyen" và email noreply của GitHub (cấu hình local của repo). Commit không thêm dòng `Co-Authored-By` của Claude (chủ dự án quyết định ngày 2027-01-01).
- Định vị: "Sổ tay xây dựng LLM từ đầu đến cuối bằng tiếng Việt, ở cấp độ thực thi. Mọi dữ kiện đều có nguồn đã kiểm chứng." Chi tiết trong `README.md`.
- Giấy phép (phương án A, chủ dự án muốn người khác dùng tự do, kể cả thương mại, chỉ cần ghi công):
  - Văn bản tài liệu: CC BY 4.0, trong `LICENSE`
  - Code (repo đi kèm và các đoạn code trong tài liệu): MIT, trong `LICENSE-CODE`
  - Chủ sở hữu bản quyền: Phu Nguyen
  - Văn bản giấy phép tải nguyên bản ngày 2027-01-01: CC BY 4.0 từ creativecommons.org (legalcode.txt), MIT từ SPDX license-list-data. Không sửa nội dung, chỉ điền dòng Copyright của MIT
- **Hình và bảng từ paper:** không chép hình gốc. Tự vẽ lại sơ đồ và dẫn nguồn. Phần lớn paper trên arXiv dùng giấy phép mặc định không cho tái sử dụng (theo trang Reuse Requests của arXiv).
- README có mục minh bạch rằng nội dung được soạn cùng Claude và do chủ dự án duyệt.

## Quy tắc trích dẫn (BẮT BUỘC)

Tuyệt đối không bịa. Mọi kiến thức phải có nguồn rõ ràng. Suy luận và nhận định riêng phải được đánh dấu.

| Ký hiệu | Ý nghĩa |
|---|---|
| `[n]` | Dữ kiện có nguồn, đánh số, có link tới nguồn gốc (paper, technical report, tài liệu chính thức, mã nguồn) |
| 🔎 **Suy luận** | Rút ra từ nguồn nhưng nguồn không nói trực tiếp. Ghi rõ suy ra từ nguồn nào |
| 💬 **Nhận định** | Quan điểm, khuyến nghị hoặc đánh giá riêng của Claude. **Bắt buộc ghi kèm cơ sở**, ví dụ: "💬 Nên dùng X — cơ sở: [12] cho thấy A, [53] cho thấy B, nên…" |
| 🧪 **Tự kiểm nghiệm** | Kết quả từ thí nghiệm do dự án tự chạy (chỉ ở T1, trên máy cục bộ). **Bắt buộc có link tới script, config và log** trong repo code để người đọc tái lập được. Con số phải chép nguyên từ log của lần chạy đã tạo ra nó |
| ⏳ **Chưa gắn nguồn** | Chỉ dùng trong dàn ý: chủ đề đã lên kế hoạch, nguồn sẽ được kiểm chứng khi viết. Không chứa khẳng định dữ kiện |
| ⚠ **Chưa xác minh được** | Không tìm được nguồn tin cậy. Mặc định bỏ hẳn nội dung, không để lại |

**💬 không được dùng để bọc dữ kiện.** Một câu nêu dữ kiện cụ thể không có nguồn (con số, cấu hình của một lab, hay các câu dạng "lỗi này thường do Y") vẫn là dữ kiện. Trường hợp đó phải tìm nguồn (kể cả nguồn cộng đồng như issue GitHub), hoặc tự kiểm nghiệm 🧪 ở T1. Không làm được thì bỏ. Claude không phân biệt được kiến thức đến từ dữ liệu huấn luyện không công khai với kiến thức nhớ sai, nên kiến thức kiểu "Claude tự biết" không được coi là nguồn.

- Mỗi nguồn ghi kèm loại: paper đã bình duyệt / preprint hoặc technical report / tài liệu chính thức / kinh nghiệm cộng đồng (blog, issue).
- Không trích dẫn từ trí nhớ. Phải mở và đọc nguồn gốc trước khi trích; kiểm tra metadata (tác giả, năm, nơi công bố) qua OpenAlex.
- Số liệu ở quy mô T3 ghi là "theo báo cáo của X", không trình bày như đã tự kiểm nghiệm.
- Mỗi chương ghi **ngày kiểm chứng nguồn**, vì framework, phần cứng và benchmark thay đổi nhanh.
- Mọi mục ⏳ trong `outline.md` phải được kiểm chứng, hoặc gắn nhãn 💬 có ghi cơ sở, khi viết thành chương.
- Nếu OpenAlex và nguồn gốc mâu thuẫn nhau (ví dụ bản ghi GSM8K trên OpenAlex mang sai tiêu đề), lấy theo nguồn gốc và ghi chú lại sự khác biệt.

## Khuôn chung cho mỗi chương

1. Mục tiêu và sản phẩm đầu ra
2. Lý thuyết vừa đủ dùng
3. Các quyết định thiết kế và đánh đổi (bảng)
4. Hướng dẫn thực thi từng bước (code, config, lệnh)
5. Kiểm chứng: làm sao biết đã làm đúng (metric, sanity check)
6. Sự cố thường gặp: Triệu chứng → Nguyên nhân → Chẩn đoán → Khắc phục
7. Checklist trước khi sang bước tiếp theo
8. Tài liệu tham khảo

Có một repo code đi kèm xuyên suốt; mỗi chương ứng với một tag.

## Dàn ý

**Dàn ý chính thức: [`outline.md`](outline.md)** (v2, chủ dự án duyệt ngày 2026-12-31). File gồm 10 quyển theo vai trò (Quyển 0 đến 9), phụ lục chung và danh sách 116 nguồn đã kiểm chứng. Đánh số nguồn `[n]` khi viết các chương dùng theo danh sách trong file này. Dàn ý nháp v1 đã bị thay thế.

## Công cụ đã thiết lập cho dự án

- Nghiên cứu (đã chạy thử được ngày 2026-12-31):
  - OpenAlex (connector, metadata trích dẫn, có `resolve_references` để kiểm tra theo lô)
  - alphaXiv (connector; `lookup_paper` để xác nhận paper tồn tại, `answer_pdf_queries` để đọc nội dung)
  - Lacuna Research (connector)
  - Hugging Face (connector) và các skill của huggingface-skills
  - Research integrity (skill kỷ luật gắn nhãn nguồn)
  - Tìm kiếm web cho tài liệu chính thức
- MCP server riêng của plugin huggingface-skills và của plugin OpenAlex vẫn báo "cần đăng nhập" (`/mcp`). Không ảnh hưởng, vì các connector tương ứng đã hoạt động.
- Đã tắt cho dự án này: plugin `engineering` và `cowork-plugin-management`. Giữ `superpowers` cho repo code.
- Máy cục bộ: Git, Python 3.13, GPU RTX 5060 Laptop 8 GB. Chạy kiểm thử được code T1; code T2/T3 dựa vào tài liệu đã công bố. Đã cài `gh` (GitHub CLI), đăng nhập tài khoản `nvfus12`. Nếu shell chưa nhận PATH thì gọi bằng đường dẫn đầy đủ `C:\Program Files\GitHub CLI\gh.exe`.

## Bước tiếp theo

Bắt đầu viết chương đầu tiên theo `outline.md`, dùng khuôn chung ở trên.
