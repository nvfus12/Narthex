# Narthex

**Sổ tay xây dựng LLM từ đầu đến cuối bằng tiếng Việt, ở cấp độ thực thi. Mọi dữ kiện đều có nguồn đã kiểm chứng.**

Narthex hướng dẫn cách xây dựng một mô hình ngôn ngữ lớn (LLM) qua toàn bộ vòng đời:
- tokenizer, kiến trúc, dữ liệu
- huấn luyện phân tán, pretraining, đánh giá
- post-training, inference và serving
- vận hành, bảo trì, cập nhật, pháp lý

Mỗi chương gồm lý thuyết vừa đủ dùng, các quyết định thiết kế, hướng dẫn từng bước, cách kiểm chứng kết quả và danh sách sự cố kèm cách khắc phục.

> **Trạng thái:** dàn ý đã duyệt ([`outline.md`](outline.md)); các chương đang được viết.

## Dành cho ai

Người đã học xong [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) (hoặc có mức nền tương đương). Tài liệu chia thành 10 quyển theo vai trò. Chỉ Quyển 0 là bắt buộc; mỗi quyển còn lại đọc độc lập được.

| Quyển | Chủ đề | Dành cho |
|---|---|---|
| 0 | Cổng vào | Tất cả |
| 1 | Nền tảng mô hình | ML / research engineer |
| 2 | Dữ liệu | Data engineer |
| 3 | Hạ tầng và huấn luyện phân tán | Infra engineer |
| 4 | Pretraining thực chiến | Training lead |
| 5 | Đánh giá | Eval engineer |
| 6 | Post-training và alignment | Research engineer |
| 7 | Inference, serving và phát hành | Serving engineer |
| 8 | Vận hành, bảo trì và cập nhật | MLOps / SRE |
| 9 | Pháp lý, quản trị và tổ chức | Tech lead / quản lý |

Mỗi chương ghi rõ áp dụng cho track quy mô nào:
- **T1:** 10M–150M tham số, 1 GPU
- **T2:** 1B–8B tham số, 8–256 GPU
- **T3:** 30B+ hoặc MoE, hàng nghìn GPU

## Cam kết về nguồn

Tài liệu không bịa. Mỗi câu thuộc một trong các loại sau:

| Ký hiệu | Ý nghĩa |
|---|---|
| `[n]` | Dữ kiện có nguồn, đã mở và đọc nguồn gốc; metadata kiểm qua OpenAlex |
| 🔎 Suy luận | Rút ra từ nguồn nhưng nguồn không nói trực tiếp; có ghi suy ra từ đâu |
| 💬 Nhận định | Ý kiến hoặc khuyến nghị, luôn kèm cơ sở |
| 🧪 Tự kiểm nghiệm | Kết quả dự án tự chạy (chỉ ở T1), có link tới script, config và log |

Nội dung không xác minh được thì bị bỏ. Số liệu quy mô lớn được ghi là "theo báo cáo của X". Mỗi chương ghi ngày kiểm chứng nguồn.

## Narthex không phải là

- Khóa học nền tảng về deep learning.
- Hướng dẫn dùng API của một nhà cung cấp mô hình.
- Nơi tiết lộ thông tin nội bộ của các lab. Phần quy mô lớn chỉ dựa trên những gì các lab đã tự công bố.

## Về việc AI tham gia soạn thảo

Nội dung được soạn cùng Claude (Anthropic) và được chủ dự án duyệt. Quy tắc trích dẫn ở trên được đặt ra chính vì lý do này: Claude không được dùng "kiến thức tự biết" làm nguồn. Mọi dữ kiện phải truy được về tài liệu công khai.

## Giấy phép

| Phần | Giấy phép | File |
|---|---|---|
| Văn bản tài liệu (mọi file `.md`, sơ đồ tự vẽ) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [`LICENSE`](LICENSE) |
| Code (repo code đi kèm **và** các đoạn code nằm trong tài liệu) | [MIT](https://opensource.org/license/mit) | [`LICENSE-CODE`](LICENSE-CODE) |

Bản quyền © 2027 Phu Nguyen. Bạn được dùng, sửa, phân phối lại, kể cả cho mục đích thương mại. Điều kiện duy nhất là **ghi công**. Ví dụ:

> Dựa trên *Narthex* (link tới repo), giấy phép CC BY 4.0.

Các đoạn trích, số liệu và hình từ paper hay tài liệu của bên thứ ba **không** thuộc các giấy phép trên mà thuộc giấy phép của tác giả gốc. Vì vậy Narthex tự vẽ lại sơ đồ và dẫn nguồn, không chép hình gốc.
