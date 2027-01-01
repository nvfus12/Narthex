# Dàn ý bộ tài liệu: Xây dựng LLM từ nền tảng đến vận hành

> **Trạng thái:** v2, chủ dự án duyệt ngày 2026-12-31.
> **Ngày kiểm chứng nguồn:** 2026-12-31.
> **Thay cho:** dàn ý nháp v1 trong `CLAUDE.md`.

## Cách đọc dàn ý này

### Ký hiệu trích dẫn
Theo quy tắc trong `CLAUDE.md`:

| Ký hiệu | Ý nghĩa |
|---|---|
| `[n]` | Dữ kiện có nguồn, xem danh sách nguồn ở cuối file |
| 🔎 **Suy luận** | Rút ra từ nguồn, nhưng nguồn không nói trực tiếp |
| 💬 **Nhận định** | Quyết định thiết kế hoặc ý kiến riêng của Claude. Khi viết thành chương, mỗi nhận định phải ghi kèm cơ sở |
| 🧪 **Tự kiểm nghiệm** | Kết quả thí nghiệm T1 do dự án tự chạy, có link tới script, config và log trong repo code. Dàn ý này chưa có mục nào loại này |
| ⏳ | Chủ đề đã lên kế hoạch, **chưa gắn nguồn**. Dòng có ký hiệu này chỉ nêu tên chủ đề, không chứa khẳng định dữ kiện. Nguồn sẽ được kiểm chứng khi viết chương |

### Ký hiệu track
💬 Ranh giới các track là quyết định thiết kế, không phải chuẩn ngành.

- **[T1]** Học tập: 10M–150M tham số, 1 GPU
- **[T2]** Thực chiến: 1B–8B tham số, 8–256 GPU
- **[T3]** Quy mô lớn: 30B+ hoặc MoE, hàng nghìn GPU

### Cách kiểm chứng nguồn
- Mọi paper trong danh sách nguồn đã được tra trên alphaXiv và đối chiếu metadata (tác giả, năm, nơi công bố) qua OpenAlex.
- Với các dữ kiện cụ thể (con số, thành phần kiến trúc), Claude đã mở và đọc trực tiếp các trang liên quan của paper.

---

## Cấu trúc tổng thể

💬 **Lý do chia quyển:** mỗi quyển ứng với một vai trò trong đội xây dựng LLM. Để mỗi quyển đọc độc lập được:
- Chương đầu mỗi quyển tóm tắt những kiến thức mượn từ quyển khác.
- Ghi rõ quyển nào là tiên quyết.
- Mọi quyển chỉ bắt buộc đọc trước **Quyển 0**.

| Quyển | Tên | Vai trò chính | Tiên quyết |
|---|---|---|---|
| 0 | Cổng vào | Tất cả | Deep Learning Specialization |
| 1 | Nền tảng mô hình | ML / research engineer | 0 |
| 2 | Dữ liệu | Data engineer | 0 |
| 3 | Hạ tầng và huấn luyện phân tán | Infra / systems engineer | 0 (nên đọc 1.2) |
| 4 | Pretraining thực chiến | Training lead | 0, 1 (3 nếu ở T2/T3) |
| 5 | Đánh giá | Eval engineer | 0 |
| 6 | Post-training và alignment | Research engineer | 0, 1.2 |
| 7 | Inference, serving và phát hành | Serving / platform engineer | 0, 1.2 |
| 8 | Vận hành, bảo trì và cập nhật | MLOps / SRE | 0, 7.1 |
| 9 | Pháp lý, quản trị và tổ chức | Tech lead / quản lý | 0 |
| — | Phụ lục chung | Tra cứu | — |

---

## Quyển 0 — Cổng vào

**Mục tiêu:** đưa người đã học xong Deep Learning Specialization đến điểm xuất phát chung của mọi quyển.

### 0.1 Bản đồ vòng đời một LLM [T1–T3]
- Các giai đoạn: dữ liệu → pretraining → mid-training/annealing → post-training → đánh giá → phát hành → serving → vận hành → cập nhật.
- Ví dụ đối chiếu: Llama 3 mô tả quy trình pretraining gồm ba giai đoạn (pretraining ban đầu, pretraining ngữ cảnh dài, annealing), sau đó là post-training gồm SFT, rejection sampling và DPO [12].

### 0.2 Từ Deep Learning Specialization đến LLM: cầu nối kiến thức [T1]
**Khóa học đã có gì** [1]:
- 5 khóa, Course 5 "Sequence Models" có tuần 3 về attention và tuần 4 "Transformer Network".
- Bài tập làm bằng "Python and TensorFlow", đã chuyển sang TensorFlow 2.
- Phần FAQ của trang khóa học có nhắc đến việc dùng tokenizer và transformers của Hugging Face.

**Khoảng trống cần lấp:**
- 💬 Theo nhận định của Claude: decoder-only, quy mô, tokenizer hiện đại, huấn luyện phân tán, post-training.
- Bảng đối chiếu khái niệm: những gì đã học → dạng của chúng trong LLM hiện đại.

### 0.3 Chuyển tiếp sang PyTorch [T1]
**Vì sao cần:** nhiều công cụ LLM chủ chốt xây trên PyTorch hoặc yêu cầu PyTorch.
- Hugging Face Transformers định nghĩa mỗi mô hình "in PyTorch" [2].
- TorchTitan là giải pháp "PyTorch native" cho pretraining [5].
- Megatron-LM [3] và DeepSpeed [4] yêu cầu cài PyTorch.
- 🔎 Suy luận từ [2]–[5]: người theo bộ tài liệu này cần thành thạo PyTorch.

**Nội dung chương** ⏳ (nguồn: tài liệu chính thức PyTorch):
- Tensor, autograd, `nn.Module`, optimizer, `DataLoader`
- Mixed precision, `torch.compile`, cơ bản về `torch.distributed`
- Bảng ánh xạ TensorFlow/Keras → PyTorch

**Bài tập:** viết lại một bài tập của Course 5 bằng PyTorch.

### 0.4 Ước tính compute, bộ nhớ và tính khả thi [T1–T3]
- Quan hệ compute, số tham số và số token theo scaling laws [34][35].
- Ví dụ thực tế: Llama 3 405B dùng 3,8 × 10²⁵ FLOPs và huấn luyện trên 15,6T token [12].
- Quyết định nên tự build, fine-tune hay dùng API. 💬 Đây là khung quyết định của Claude.

### 0.5 Môi trường làm việc [T1–T3] ⏳
- Driver, CUDA, container, quản lý môi trường Python
- Cluster (Slurm, Kubernetes)
- Theo dõi thí nghiệm
- Tính tái lập (seed, determinism)
- Repo code đi kèm bộ tài liệu, với mỗi chương ứng với một tag

---

## Quyển 1 — Nền tảng mô hình

**Đối tượng:** ML / research engineer.
**Sản phẩm cuối quyển:** một mô hình T1 tự viết, huấn luyện và sinh văn bản được.

### 1.1 Tokenization [T1–T3]
**Thuật toán:**
- BPE [7]
- Unigram và subword regularization [9]
- SentencePiece [8][11]
- tiktoken, là tokenizer BPE của OpenAI [10]

**Kích thước vocab và các lựa chọn thiết kế:**
- Llama 3 dùng 128K token: 100K lấy từ tiktoken, cộng 28K token cho ngôn ngữ không phải tiếng Anh. Tỉ lệ nén tiếng Anh tăng từ 3,17 lên 3,94 ký tự/token [12].
- PaLM dùng vocab SentencePiece 256K: tách chữ số, giữ nguyên khoảng trắng, các ký tự ngoài vocab được tách thành byte UTF-8 [19].

**Tiếng Việt** ⏳:
- Chuẩn hóa Unicode (NFC/NFD)
- Dấu thanh
- Đo fertility (số token trên mỗi từ)
- Thực hành: tự train tokenizer cho tiếng Việt

### 1.2 Transformer decoder từng dòng code [T1]
- Từ kiến trúc gốc [6] đến bản decoder-only.
- Embedding, causal mask, multi-head attention, MLP, residual, chuẩn hóa, output head.
- Weight tying: PaLM chia sẻ ma trận embedding đầu vào và đầu ra [19].

### 1.3 Vòng huấn luyện đầu tiên [T1]
- AdamW [62]
- Lịch learning rate: cosine, WSD [63]
- Gradient clipping, mixed precision [59], checkpoint
- Sampling khi sinh văn bản ⏳

### 1.4 Debug mô hình nhỏ [T1] ⏳
- Overfit thử một batch
- Kiểm tra loss lúc khởi tạo
- Kiểm tra gradient
- Trực quan hóa attention

### 1.5 Các thành phần kiến trúc hiện đại [T1–T3]
| Thành phần | Nguồn gốc | Ví dụ dùng trong mô hình lớn |
|---|---|---|
| RMSNorm | [13] | Gemma 2 dùng cả pre-norm và post-norm bằng RMSNorm [20] |
| SwiGLU, GeGLU | [14] | PaLM dùng SwiGLU [19]; Llama 3 dùng SwiGLU [12]; Gemma 2 dùng GeGLU [20] |
| RoPE | [15] | PaLM [19]; Llama 3 với θ = 500.000 [12] |
| MQA, GQA | [17], [16] | PaLM dùng MQA [19]; Llama 3 dùng GQA với 8 KV head [12]; Gemma 2 dùng GQA [20] |
| Bỏ bias | — | PaLM ghi nhận việc này tăng độ ổn định khi huấn luyện mô hình lớn [19] |
| QK-norm | [18] | ViT-22B dùng để chặn logit attention tăng mất kiểm soát, nguyên nhân gây phân kỳ ở quy mô khoảng 8B [18] |
| Logit soft-capping | [20] | Gemma 2: soft_cap bằng 50 ở attention và 30 ở lớp cuối [20] |
| z-loss | [19] | PaLM: 10⁻⁴·log²Z, giúp tăng độ ổn định [19] |

🔎 Suy luận từ [12][19][20]: các thành phần này xuất hiện lặp lại ở nhiều mô hình lớn công khai. Không có nguồn nào ở đây tuyên bố chúng là "chuẩn".

### 1.6 Attention hiệu quả và KV cache [T1–T3]
- FlashAttention [21]
- MLA [22]: nén KV cache thành một vector ẩn. DeepSeek-V2 báo cáo giảm 93,3% KV cache so với DeepSeek 67B
- Sliding window xen kẽ global attention, như ở Gemma 2 [20]
- Cách tính kích thước KV cache ⏳

### 1.7 Vị trí và ngữ cảnh dài [T2–T3]
- Position Interpolation [23], YaRN [24], ALiBi [25], attention sink [26]
- Thực tế từ Llama 3 [12]:
  - Kéo dài ngữ cảnh từ 8K lên 128K qua 6 giai đoạn, dùng khoảng 800B token.
  - Dùng mask chặn attention giữa các tài liệu khác nhau trong cùng một chuỗi.

### 1.8 Mixture of Experts [T2–T3]
- Switch Transformer [27], Mixtral [28]
- DeepSeekMoE [29]: chia expert thành mN expert nhỏ hơn và kích hoạt mK cái; tách riêng các shared expert để học kiến thức chung
- Cân bằng tải không dùng aux loss [30]
- DeepSeek-V3 [37]: 671B tham số tổng, 37B tham số kích hoạt cho mỗi token, dùng chiến lược cân bằng tải không aux loss
- Lựa chọn của Llama 3: dùng dense thay vì MoE "để tối đa hóa độ ổn định huấn luyện" [12]

### 1.9 Kiến trúc thay thế và kiến trúc lai [T2–T3]
- SSM: Mamba [31]
- Lai Transformer với Mamba: Jamba [32]
- Khi nào nên chọn: 💬

### 1.10 Multi-token prediction [T2–T3]
- [33]; DeepSeek-V3 đặt multi-token prediction làm mục tiêu huấn luyện [37]

### 1.11 Scaling laws và chọn kích thước mô hình [T1–T3]
- Kaplan [34], Chinchilla [35]
- μP và chuyển siêu tham số giữa các quy mô [36]; MiniCPM áp dụng μP [63]
- Huấn luyện vượt mức compute-optimal để rẻ hơn lúc inference: Llama 3 cố ý train các mô hình nhỏ lâu hơn mức compute-optimal [12]; Gemma 2 dùng distillation với lượng token gấp hơn 50 lần mức compute-optimal [20]

### 1.12 (Mở rộng) Đa phương thức [T2–T3]
- Cách tiếp cận ghép mô-đun của Llama 3: encoder ảnh và giọng nói, nối vào LLM qua adapter [12]

---

## Quyển 2 — Dữ liệu

**Đối tượng:** data engineer.
**Sản phẩm cuối quyển:** pipeline biến dữ liệu thô từ web thành các shard token sạch.

### 2.1 Chương mở đầu: kiến thức mượn từ quyển khác
- Tokenizer, tóm tắt từ 1.1
- Data mixture ảnh hưởng ra sao đến mô hình

### 2.2 Chiến lược dữ liệu và nguồn [T1–T3]
**Các kho dữ liệu mở để tham khảo:**
- C4 [40], RefinedWeb [46], Dolma [47], FineWeb [38]

**Ví dụ tỉ lệ dữ liệu:**
- Llama 3 [12]: khoảng 50% kiến thức chung, 25% toán và suy luận, 17% code, 8% đa ngôn ngữ.
- PaLM [19]: khoảng 50% hội thoại mạng xã hội, 27% trang web đã lọc.

### 2.3 Thu thập và trích xuất [T2–T3]
- Common Crawl [48]
- Trích văn bản từ HTML: trafilatura [49]
- Xử lý quy mô lớn: datatrove [50]; CCNet [43]

### 2.4 Lọc chất lượng [T1–T3]
- Luật heuristic: Gopher [39], C4 [40]
- Nhận diện ngôn ngữ và lọc theo perplexity [43]
- Classifier chất lượng: FineWeb-Edu [38]; Llama 3 dùng classifier đa ngôn ngữ dựa trên Llama 2 [12]

### 2.5 Khử trùng lặp [T1–T3]
- Exact, near-duplicate, suffix array [41]
- MinHash được dùng ở MiniCPM [63]; thuật toán gốc ⏳

### 2.6 PII, nội dung độc hại, bản quyền, opt-out [T2–T3]
- Llama 3 loại các domain chứa nhiều PII hoặc nội dung người lớn [12]
- Gemma 2 khử nhiễm dữ liệu khỏi tập đánh giá [20]
- Quy định opt-out ⏳

### 2.7 Data mixture và annealing [T2–T3]
- DoReMi [42]
- Llama 3: dùng scaling law trên mô hình nhỏ để chọn mixture; dùng annealing để đánh giá giá trị của một tập dữ liệu nhỏ [12]
- MiniCPM trộn dữ liệu SFT vào giai đoạn decay [63]

### 2.8 Dữ liệu tổng hợp [T1–T3]
- Dữ liệu kiểu sách giáo khoa [44]
- Rủi ro model collapse [45]

### 2.9 Dữ liệu tiếng Việt ⏳
- Nguồn dữ liệu, chất lượng, khử trùng lặp, tỉ lệ khi trộn

### 2.10 Đóng gói dữ liệu [T1–T3]
- Tokenize offline, chia shard
- Packing chuỗi kèm document mask [12]
- Pipeline xác định: PaLM đảm bảo nội dung mỗi batch chỉ phụ thuộc vào số step [19]
- Resume chính xác ⏳

### Sự cố tiêu biểu của quyển ⏳
- Dataloader nghẽn
- Dữ liệu bị lặp khi resume
- Shard hỏng
- Lệch tỉ lệ ngôn ngữ
- Benchmark lọt vào dữ liệu train

---

## Quyển 3 — Hạ tầng và huấn luyện phân tán

**Đối tượng:** infra / systems engineer.
**Sản phẩm cuối quyển:** cấu hình song song hóa và hệ thống chịu lỗi cho một run T2/T3.

### 3.1 Chương mở đầu
- Tóm tắt Transformer từ 1.2, nhìn từ góc độ khối lượng tính toán

### 3.2 Phần cứng và MFU [T2–T3]
- GPU, NVLink, InfiniBand/RoCE, storage
- Ví dụ Llama 3 405B [12]:
  - Tối đa 16K GPU H100
  - Mạng RoCE topo Clos 3 tầng
  - Storage 240 PB
- MFU: PaLM đạt 46,2% [19]

### 3.3 Bộ nhớ và độ chính xác số [T1–T3]
- Phân rã bộ nhớ khi huấn luyện ⏳
- Activation checkpointing [58]; selective recomputation [54]
- Mixed precision [59], FP8 [60]

### 3.4 Song song hóa [T2–T3]
- Data parallel; ZeRO [51]; FSDP [57]
- Tensor parallel [52]
- Pipeline parallel: GPipe [56]; lịch pipeline interleaved tăng throughput hơn 10% [53]
- Ghép TP, PP và DP để huấn luyện mô hình 1T tham số trên 3072 GPU, đạt 52% đỉnh lý thuyết mỗi GPU [53]
- Sequence parallel và selective recomputation [54]: giảm 5 lần bộ nhớ activation, đạt MFU 54,2% khi huấn luyện mô hình 530B trên 2240 GPU A100
- Context parallel và Ring Attention [55]
- Expert parallel ⏳
- Cách chọn tổ hợp song song: 💬 kèm số liệu thực tế từ [12][53]

### 3.5 Framework [T2–T3]
- Megatron-LM [3][52][53], DeepSpeed [4][51], TorchTitan [5]
- So sánh: 💬

### 3.6 Giao tiếp và tối ưu hiệu năng [T2–T3]
- NCCL [61]
- Profiling, overlap giao tiếp với tính toán, `torch.compile` ⏳

### 3.7 Chịu lỗi và độ tin cậy [T2–T3]
**Số liệu từ Llama 3 trong một giai đoạn 54 ngày** [12]:
- 466 lần gián đoạn, trong đó 419 lần ngoài kế hoạch
- Khoảng 78% gián đoạn ngoài kế hoạch có nguyên nhân phần cứng đã xác nhận hoặc nghi ngờ
- Lỗi GPU chiếm 58,7%
- Có cả trường hợp silent data corruption
- Vẫn đạt hơn 90% thời gian huấn luyện hiệu quả

**Các kỹ thuật:**
- Checkpoint
- Phát hiện node chậm (straggler)
- NCCL flight recorder [12]

**Hiện tượng vận hành Llama 3 ghi nhận** [12]:
- Throughput dao động 1–2% theo giờ trong ngày do nhiệt độ
- Công suất toàn trung tâm dữ liệu dao động hàng chục megawatt

### Sự cố tiêu biểu của quyển
- NCCL timeout hoặc treo, và stall do lỗi NVLink [12]
- OOM ⏳
- MFU thấp ⏳
- Checkpoint làm nghẽn storage [12]

---

## Quyển 4 — Pretraining thực chiến

**Đối tượng:** training lead.
**Sản phẩm cuối quyển:** quy trình lập kế hoạch, giám sát và cứu một run pretraining.

### 4.1 Chương mở đầu
- Tóm tắt các Quyển 1–3 cần cho người điều hành run

### 4.2 Lập kế hoạch run [T1–T3]
**Chạy thử ở quy mô nhỏ trước khi scale:**
- Thí nghiệm "wind tunnel" của MiniCPM [63]
- Dùng mô hình nhỏ để dự đoán bất ổn định của mô hình lớn [65]

**Chọn siêu tham số:**
- Llama 3 405B [12]: peak LR 8 × 10⁻⁵, warmup 8.000 step; batch size tăng dần từ 4M lên 8M rồi 16M token
- PaLM [19]: batch size tăng dần

### 4.3 Lịch learning rate [T1–T3]
- Cosine và WSD
- MiniCPM [63]: giai đoạn decay chiếm khoảng 10% số token là đủ trong thí nghiệm của họ; WSD giúp tiếp tục huấn luyện mà không phải định trước tổng số step

### 4.4 Giám sát run [T1–T3] ⏳
- Loss, grad norm, tỉ lệ update so với weight, thống kê activation, throughput

### 4.5 Ổn định huấn luyện [T1–T3]
**PaLM 540B** [19]:
- Loss spike khoảng 20 lần trong quá trình huấn luyện
- Cách xử lý: quay lại checkpoint khoảng 100 step trước spike, bỏ qua khoảng 200–500 batch
- PaLM cho rằng spike đến từ tổ hợp giữa batch dữ liệu và trạng thái tham số cụ thể, không phải chỉ do "dữ liệu xấu"

**Logit attention tăng quá mức và QK-norm** [18][65]

**Bối cảnh tham khảo:**
- Llama 3 ghi nhận ít loss spike và không cần can thiệp để sửa phân kỳ [12]
- DeepSeek-V3 báo cáo không gặp loss spike không hồi phục được và không phải rollback lần nào; toàn bộ quá trình huấn luyện dùng 2,788M giờ GPU H800 [37]

**OLMo và OLMo 2** [64][66] ⏳: cần trích chi tiết khi viết chương.

### 4.6 Mid-training, annealing và kéo dài ngữ cảnh [T2–T3]
- Llama 3 [12]: annealing tăng điểm GSM8K và MATH của mô hình 8B thêm 24,0% và 6,4% (trên tập validation), nhưng gần như không tác động đến 405B
- Llama 3 kéo dài ngữ cảnh lên 128K [12]

### 4.7 Nhật ký run và ra quyết định giữa chừng 💬
- Template nhật ký run, xem Phụ lục F

---

## Quyển 5 — Đánh giá

**Đối tượng:** eval engineer.
**Sản phẩm cuối quyển:** bộ eval có thể tái lập, kèm cổng chặn phát hành.

### 5.1 Chiến lược eval theo giai đoạn [T1–T3] 💬
- Pretraining, post-training, tập held-out nội bộ
- Dự đoán điểm benchmark từ scaling law, theo cách của Llama 3 [12]

### 5.2 Benchmark [T1–T3]
- Kiến thức: MMLU [67]
- Toán: GSM8K [68], MATH [69]
- Code: HumanEval [70], SWE-bench [71]
- Ngữ cảnh dài: RULER [72]
- **Tiếng Việt:** VMLU [76]

### 5.3 Harness và tính tái lập [T1–T3]
- lm-evaluation-harness [73][74]
- Độ nhạy với format prompt: độ lệch chuẩn của điểm MMLU thay đổi theo format, ví dụ Mistral 7B có độ lệch 6,9 điểm [20]

### 5.4 LLM-as-judge và đánh giá bởi người [T2–T3]
- MT-Bench và Chatbot Arena [75]
- Elo trên Chatbot Arena [20]

### 5.5 Contamination [T1–T3]
- Gemma 2 khử nhiễm dữ liệu [20]
- PaLM có phân tích overlap [19]
- Phương pháp phát hiện ⏳

### 5.6 Eval an toàn và năng lực nguy hiểm [T2–T3]
- Ví dụ của Gemma 2 [20]: kiến thức CBRN, offensive cyber thử trên các CTF

---

## Quyển 6 — Post-training và alignment

**Đối tượng:** research engineer.
**Sản phẩm cuối quyển:** pipeline từ mô hình base đến mô hình chat có alignment.

### 6.1 Chương mở đầu
- Tóm tắt kiến trúc (1.2) và eval (5.1)

### 6.2 Chat template và SFT [T1–T3]
- Ví dụ token điều khiển của Gemma 2 [20]
- Loss masking ⏳
- Thực hành với TRL [93]

### 6.3 RLHF [T2–T3]
- InstructGPT [77], PPO [78]

### 6.4 Preference optimization trực tiếp [T1–T3]
- DPO [79], IPO [83], KTO [80], ORPO [82], SimPO [81]
- Lựa chọn của Llama 3: dùng SFT, rejection sampling và DPO thay vì các thuật toán RL phức tạp hơn, vì RL "kém ổn định hơn" [12]

### 6.5 RL với phần thưởng kiểm chứng được và mô hình suy luận [T2–T3]
- GRPO [84], DeepSeek-R1 [85], RLVR trong Tulu 3 [86]

### 6.6 Tool use và agent [T2–T3]
- Toolformer [92]; Llama 3 tích hợp tool use [12]

### 6.7 Alignment và an toàn [T2–T3]
- Constitutional AI [87]
- Red-teaming ⏳

### 6.8 PEFT [T1–T2]
- LoRA [88], QLoRA [89]

### 6.9 Distillation và model merging [T1–T3]
- Distillation gốc [90]; Gemma 2 ứng dụng distillation [20]
- TIES-Merging [91]

### Sự cố tiêu biểu của quyển ⏳
- Reward hacking
- Từ chối quá mức
- Sycophancy
- Quên kiến thức
- Lệch template

---

## Quyển 7 — Inference, serving và phát hành

**Đối tượng:** serving / platform engineer.
**Sản phẩm cuối quyển:** endpoint production có SLO và quy trình phát hành.

### 7.1 Cơ chế inference [T1–T3]
- Prefill và decode
- Iteration-level scheduling, tức continuous batching, từ Orca [100]
- PagedAttention [101]: quản lý KV cache theo cơ chế phân trang, lấy ý tưởng từ bộ nhớ ảo của hệ điều hành. vLLM được xây trên PagedAttention và báo cáo throughput tăng 2–4 lần so với FasterTransformer và Orca ở cùng mức latency

### 7.2 Tăng tốc [T2–T3]
- Speculative decoding [102], EAGLE [103]
- Tách prefill và decode: DistServe [105]

### 7.3 Inference engine [T1–T3]
- vLLM [101][106], SGLang [104], TensorRT-LLM [107], llama.cpp [99]
- So sánh: 💬

### 7.4 Quantization [T1–T3]
- LLM.int8() [97], GPTQ [94], AWQ [95], SmoothQuant [96]
- Đo mức suy giảm chất lượng ⏳

### 7.5 Định dạng và chuyển đổi [T1–T3]
- safetensors [98], GGUF [99]

### 7.6 Hệ thống API và capacity planning [T2–T3] ⏳
- Streaming, auth, rate limit, autoscaling
- TTFT, TPOT, chi phí cho mỗi 1M token

### 7.7 Quy trình phát hành [T1–T3]
- Model card [110], datasheet [111]
- Ví dụ: PaLM có kèm model card và datasheet [19]
- Shadow, canary, A/B ⏳

### 7.8 Guardrail lúc chạy [T2–T3]
- Llama Guard 3 của Llama 3 lọc input và output [12]
- Indirect prompt injection [109]

---

## Quyển 8 — Vận hành, bảo trì và cập nhật

**Đối tượng:** MLOps / SRE.
**Sản phẩm cuối quyển:** runbook vận hành và quy trình cập nhật mô hình.

### 8.1 Chương mở đầu
- Tóm tắt serving từ 7.1

### 8.2 Observability [T2–T3] ⏳
- Metrics, tracing
- Log prompt có bảo vệ quyền riêng tư
- Giám sát chất lượng online

### 8.3 SLO, on-call và incident [T2–T3] 💬
- Template postmortem, xem Phụ lục F

### 8.4 Bảo mật [T2–T3]
- Trích xuất dữ liệu huấn luyện [108]
- Prompt injection [109]
- Bảo vệ weights ⏳

### 8.5 Registry, lineage và CI/CD cho mô hình [T2–T3] 💬
- Bộ regression eval làm cổng chặn phát hành

### 8.6 Continual pretraining và cập nhật kiến thức [T2–T3]
- [112]: kết hợp warm-up lại LR, decay lại LR và replay dữ liệu cũ cho kết quả ngang với huấn luyện lại từ đầu, kiểm chứng ở quy mô 405M và 10B tham số
- Llama 3 thêm dữ liệu web mới ở giai đoạn sau của pretraining để cập nhật mốc kiến thức [12]

### 8.7 RAG như phương án thay cho retrain [T1–T3]
- [113]

### 8.8 Chuyển phiên bản và ngừng phiên bản cũ 💬

---

## Quyển 9 — Pháp lý, quản trị và tổ chức

**Đối tượng:** tech lead / quản lý.

### 9.1 License dữ liệu và mô hình [T1–T3]
- PaLM loại code có license copyleft khỏi dữ liệu [19]
- Llama 3 phát hành theo Llama 3 Community License [12]
- License của các kho dữ liệu mở ⏳

### 9.2 EU AI Act [T2–T3]
- Regulation (EU) 2024/1689 [114]
- Theo kết quả tìm kiếm (chưa đọc trực tiếp văn bản gốc) [115]:
  - Nghĩa vụ cho nhà cung cấp mô hình AI đa dụng (GPAI) áp dụng từ 2/8/2025
  - Có đề xuất sửa đổi "Digital Omnibus" chưa xác nhận đã thông qua
- **Bắt buộc đọc bản hợp nhất trên EUR-Lex khi viết chương.**

### 9.3 Luật Trí tuệ nhân tạo của Việt Nam [T1–T3]
- Theo báo chí (chưa đọc văn bản luật gốc) [116]:
  - Quốc hội thông qua ngày 10/12/2025
  - Có hiệu lực từ 1/3/2026
- **Bắt buộc dùng văn bản luật chính thức khi viết chương.**

### 9.4 Tài liệu hóa và minh bạch [T1–T3]
- Model card [110], datasheet [111]

### 9.5 Tổ chức đội ngũ và ra quyết định 💬
- ADR
- Vai trò trong đội, ánh xạ với các quyển 1–8

---

## Phụ lục chung
- **A.** Tra cứu sự cố theo triệu chứng, tổng hợp từ mục "Sự cố" của mọi quyển, theo dạng: Triệu chứng → Nguyên nhân → Chẩn đoán → Khắc phục, kèm nguồn.
- **B.** Công thức tính nhanh: FLOPs, bộ nhớ, KV cache, throughput, chi phí. ⏳ Mỗi công thức phải dẫn nguồn.
- **C.** Config mẫu cho T1, T2, T3. Config T1 sẽ chạy thử trên máy cục bộ; config T2/T3 lấy theo cấu hình đã công bố.
- **D.** Thuật ngữ Việt–Anh.
- **E.** Danh sách paper cốt lõi, chính là danh sách nguồn dưới đây, sắp theo quyển.
- **F.** Template: run log, model card, postmortem, ADR, runbook.

---

## Danh sách nguồn

**Loại nguồn:**
- 📄 Đã bình duyệt (theo OpenAlex)
- 📝 Preprint hoặc technical report
- 📘 Tài liệu chính thức
- 💻 Mã nguồn hoặc README
- 📰 Báo chí
- ⚖ Văn bản pháp lý

Năm và nơi công bố lấy theo OpenAlex. Riêng [12], OpenAlex ghi nơi công bố là "HAL", nên được xếp là technical report.

### Nền tảng và công cụ
1. DeepLearning.AI — *Deep Learning Specialization* (trang khóa học). 📘 https://www.deeplearning.ai/courses/deep-learning-specialization/
2. Hugging Face — *transformers* README. 💻 https://github.com/huggingface/transformers
3. NVIDIA — *Megatron-LM* README. 💻 https://github.com/NVIDIA/Megatron-LM
4. Microsoft — *DeepSpeed* README. 💻 https://github.com/deepspeedai/DeepSpeed
5. Liang et al. (2025). *TorchTitan: One-stop PyTorch native solution for production ready LLM pre-training*. ICLR. 📄 https://arxiv.org/abs/2410.06511

### Kiến trúc và mô hình
6. Vaswani et al. (2017). *Attention Is All You Need*. NeurIPS. 📄 https://arxiv.org/abs/1706.03762
7. Sennrich, Haddow, Birch (2016). *Neural Machine Translation of Rare Words with Subword Units*. ACL. 📄 https://arxiv.org/abs/1508.07909
8. Kudo, Richardson (2018). *SentencePiece*. EMNLP (System Demonstrations). 📄 https://arxiv.org/abs/1808.06226
9. Kudo (2018). *Subword Regularization*. ACL. 📄 https://arxiv.org/abs/1804.10959
10. OpenAI — *tiktoken*. 💻 https://github.com/openai/tiktoken
11. Google — *sentencepiece*. 💻 https://github.com/google/sentencepiece
12. Grattafiori et al. / Llama Team (2024). *The Llama 3 Herd of Models*. 📝 https://arxiv.org/abs/2407.21783
13. Zhang, Sennrich (2019). *Root Mean Square Layer Normalization*. NeurIPS. 📄 https://arxiv.org/abs/1910.07467
14. Shazeer (2020). *GLU Variants Improve Transformer*. 📝 https://arxiv.org/abs/2002.05202
15. Su et al. (2023). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. Neurocomputing. 📄 https://arxiv.org/abs/2104.09864
16. Ainslie et al. (2023). *GQA*. EMNLP. 📄 https://arxiv.org/abs/2305.13245
17. Shazeer (2019). *Fast Transformer Decoding: One Write-Head is All You Need*. 📝 https://arxiv.org/abs/1911.02150
18. Dehghani et al. (2023). *Scaling Vision Transformers to 22 Billion Parameters*. ICML. 📄 https://arxiv.org/abs/2302.05442
19. Chowdhery et al. (2022). *PaLM: Scaling Language Modeling with Pathways*. 📝 https://arxiv.org/abs/2204.02311
20. Gemma Team (2024). *Gemma 2: Improving Open Language Models at a Practical Size*. 📝 https://arxiv.org/abs/2408.00118
21. Dao et al. (2022). *FlashAttention*. NeurIPS. 📄 https://arxiv.org/abs/2205.14135
22. DeepSeek-AI (2024). *DeepSeek-V2*. 📝 https://arxiv.org/abs/2405.04434
23. Chen et al. (2023). *Extending Context Window of LLMs via Positional Interpolation*. 📝 https://arxiv.org/abs/2306.15595
24. Peng et al. (2024). *YaRN*. ICLR. 📄 https://arxiv.org/abs/2309.00071
25. Press, Smith, Lewis (2022). *Train Short, Test Long (ALiBi)*. ICLR. 📄 https://arxiv.org/abs/2108.12409
26. Xiao et al. (2024). *Efficient Streaming Language Models with Attention Sinks*. ICLR. 📄 https://arxiv.org/abs/2309.17453
27. Fedus, Zoph, Shazeer (2021). *Switch Transformers*. 📝 https://arxiv.org/abs/2101.03961
28. Jiang et al. (2024). *Mixtral of Experts*. 📝 https://arxiv.org/abs/2401.04088
29. Dai et al. (2024). *DeepSeekMoE*. ACL. 📄 https://arxiv.org/abs/2401.06066
30. Wang et al. (2024). *Auxiliary-Loss-Free Load Balancing Strategy for MoE*. 📝 https://arxiv.org/abs/2408.15664
31. Gu, Dao (2023). *Mamba*. 📝 https://arxiv.org/abs/2312.00752
32. Lieber et al. (2024). *Jamba*. 📝 https://arxiv.org/abs/2403.19887
33. Gloeckle et al. (2024). *Better & Faster LLMs via Multi-token Prediction*. ICML. 📄 https://arxiv.org/abs/2404.19737
34. Kaplan et al. (2020). *Scaling Laws for Neural Language Models*. 📝 https://arxiv.org/abs/2001.08361
35. Hoffmann et al. (2022). *Training Compute-Optimal Large Language Models*. NeurIPS. 📄 https://arxiv.org/abs/2203.15556
36. Yang et al. (2021). *Tensor Programs V*. NeurIPS. 📄 https://arxiv.org/abs/2203.03466
37. DeepSeek-AI (2024). *DeepSeek-V3 Technical Report*. 📝 https://arxiv.org/abs/2412.19437

### Dữ liệu
38. Penedo et al. (2024). *The FineWeb Datasets*. NeurIPS (Datasets & Benchmarks). 📄 https://arxiv.org/abs/2406.17557
39. Rae et al. (2021). *Scaling Language Models: Methods, Analysis & Insights from Training Gopher*. 📝 https://arxiv.org/abs/2112.11446
40. Raffel et al. (2020). *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (T5/C4)*. JMLR. 📄 https://arxiv.org/abs/1910.10683
41. Lee et al. (2021). *Deduplicating Training Data Makes Language Models Better*. 📝 (theo OpenAlex) https://arxiv.org/abs/2107.06499
42. Xie et al. (2023). *DoReMi*. NeurIPS. 📄 https://arxiv.org/abs/2305.10429
43. Wenzek et al. (2019). *CCNet*. 📝 https://arxiv.org/abs/1911.00359
44. Gunasekar et al. (2023). *Textbooks Are All You Need*. 📝 https://arxiv.org/abs/2306.11644
45. Shumailov et al. (2024). *AI models collapse when trained on recursively generated data*. Nature. 📄 Bản arXiv có tên *The Curse of Recursion*: https://arxiv.org/abs/2305.17493
46. Penedo et al. (2023). *The RefinedWeb Dataset for Falcon LLM*. NeurIPS (Datasets & Benchmarks). 📄 https://arxiv.org/abs/2306.01116
47. Soldaini et al. (2024). *Dolma*. ACL. 📄 https://arxiv.org/abs/2402.00159
48. Common Crawl. 📘 https://commoncrawl.org/
49. *trafilatura*. 💻 https://github.com/adbar/trafilatura
50. Hugging Face — *datatrove*. 💻 https://github.com/huggingface/datatrove

### Hạ tầng và huấn luyện
51. Rajbhandari et al. (2020). *ZeRO*. SC20. 📄 https://arxiv.org/abs/1910.02054
52. Shoeybi et al. (2019). *Megatron-LM*. 📝 https://arxiv.org/abs/1909.08053
53. Narayanan et al. (2021). *Efficient Large-Scale LM Training on GPU Clusters Using Megatron-LM*. SC21. 📄 https://arxiv.org/abs/2104.04473
54. Korthikanti et al. (2022). *Reducing Activation Recomputation in Large Transformer Models*. 📝 https://arxiv.org/abs/2205.05198
55. Liu, Zaharia, Abbeel (2024). *Ring Attention*. ICLR. 📄 https://arxiv.org/abs/2310.01889
56. Huang et al. (2019). *GPipe*. NeurIPS. 📄 https://arxiv.org/abs/1811.06965
57. Zhao et al. (2023). *PyTorch FSDP*. PVLDB. 📄 https://arxiv.org/abs/2304.11277
58. Chen et al. (2016). *Training Deep Nets with Sublinear Memory Cost*. 📝 https://arxiv.org/abs/1604.06174
59. Micikevicius et al. (2017). *Mixed Precision Training*. 📝 (theo OpenAlex) https://arxiv.org/abs/1710.03740
60. Micikevicius et al. (2022). *FP8 Formats for Deep Learning*. 📝 https://arxiv.org/abs/2209.05433
61. NVIDIA — *NCCL*. 💻 https://github.com/NVIDIA/nccl
62. Loshchilov, Hutter (2017). *Decoupled Weight Decay Regularization (AdamW)*. 📝 (theo OpenAlex) https://arxiv.org/abs/1711.05101
63. Hu et al. (2024). *MiniCPM*. COLM. 📄 https://arxiv.org/abs/2404.06395
64. Team OLMo (2025). *2 OLMo 2 Furious*. 📝 https://arxiv.org/abs/2501.00656
65. Wortsman et al. (2024). *Small-scale proxies for large-scale Transformer training instabilities*. ICLR. 📄 https://arxiv.org/abs/2309.14322
66. Groeneveld et al. (2024). *OLMo: Accelerating the Science of Language Models*. ACL. 📄 https://arxiv.org/abs/2402.00838

### Đánh giá
67. Hendrycks et al. (2020). *Measuring Massive Multitask Language Understanding*. 📝 (theo OpenAlex) https://arxiv.org/abs/2009.03300
68. Cobbe et al. (2021). *Training Verifiers to Solve Math Word Problems (GSM8K)*. 📝 https://arxiv.org/abs/2110.14168
    > ⚠ Bản ghi trên OpenAlex của paper này mang **sai tiêu đề**. Tiêu đề đúng đã được kiểm chứng trên alphaXiv và arXiv.
69. Hendrycks et al. (2021). *Measuring Mathematical Problem Solving With the MATH Dataset*. 📝 https://arxiv.org/abs/2103.03874
70. Chen et al. (2021). *Evaluating Large Language Models Trained on Code*. 📝 https://arxiv.org/abs/2107.03374
71. Jimenez et al. (2024). *SWE-bench*. ICLR. 📄 https://arxiv.org/abs/2310.06770
72. Hsieh et al. (2024). *RULER*. COLM. 📄 https://arxiv.org/abs/2404.06654
73. Biderman et al. (2024). *Lessons from the Trenches on Reproducible Evaluation of Language Models*. 📝 https://arxiv.org/abs/2405.14782
74. EleutherAI — *lm-evaluation-harness*. 💻 https://github.com/EleutherAI/lm-evaluation-harness
75. Zheng et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. NeurIPS (Datasets & Benchmarks). 📄 https://arxiv.org/abs/2306.05685
76. Bui et al. (2025). *VMLU Benchmarks: A comprehensive benchmark toolkit for Vietnamese LLMs*. ACL. 📄 https://doi.org/10.18653/v1/2025.acl-long.563

### Post-training
77. Ouyang et al. (2022). *Training Language Models to Follow Instructions with Human Feedback*. NeurIPS. 📄 https://arxiv.org/abs/2203.02155
78. Schulman et al. (2017). *Proximal Policy Optimization Algorithms*. 📝 https://arxiv.org/abs/1707.06347
79. Rafailov et al. (2023). *Direct Preference Optimization*. NeurIPS. 📄 https://arxiv.org/abs/2305.18290
80. Ethayarajh et al. (2024). *KTO*. ICML. 📄 https://arxiv.org/abs/2402.01306
81. Meng, Xia, Chen (2024). *SimPO*. NeurIPS. 📄 https://arxiv.org/abs/2405.14734
82. Hong, Lee, Thorne (2024). *ORPO*. EMNLP. 📄 https://arxiv.org/abs/2403.07691
83. Azar et al. (2024). *A General Theoretical Paradigm to Understand Learning from Human Preferences (IPO)*. AISTATS. 📄 https://arxiv.org/abs/2310.12036
84. Shao et al. (2024). *DeepSeekMath (GRPO)*. 📝 https://arxiv.org/abs/2402.03300
85. Guo et al. (2025). *DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning*. Nature. 📄 https://arxiv.org/abs/2501.12948
86. Lambert et al. (2025). *Tulu 3*. COLM. 📄 https://arxiv.org/abs/2411.15124
87. Bai et al. (2022). *Constitutional AI: Harmlessness from AI Feedback*. 📝 https://arxiv.org/abs/2212.08073
88. Hu et al. (2022). *LoRA*. ICLR. 📄 https://arxiv.org/abs/2106.09685
89. Dettmers et al. (2023). *QLoRA*. NeurIPS. 📄 https://arxiv.org/abs/2305.14314
90. Hinton, Vinyals, Dean (2015). *Distilling the Knowledge in a Neural Network*. 📝 https://arxiv.org/abs/1503.02531
91. Yadav et al. (2023). *TIES-Merging*. NeurIPS. 📄 https://arxiv.org/abs/2306.01708
92. Schick et al. (2023). *Toolformer*. NeurIPS. 📄 https://arxiv.org/abs/2302.04761
93. Hugging Face — *TRL*. 💻 https://github.com/huggingface/trl

### Inference và serving
94. Frantar et al. (2023). *GPTQ*. ICLR. 📄 https://arxiv.org/abs/2210.17323
95. Lin et al. (2023). *AWQ*. 📝 (theo OpenAlex) https://arxiv.org/abs/2306.00978
96. Xiao et al. (2023). *SmoothQuant*. ICML. 📄 https://arxiv.org/abs/2211.10438
97. Dettmers et al. (2022). *LLM.int8()*. NeurIPS. 📄 https://arxiv.org/abs/2208.07339
98. *safetensors*. 💻 https://github.com/huggingface/safetensors
99. *llama.cpp*, có công cụ chuyển đổi sang định dạng GGUF. 💻 https://github.com/ggml-org/llama.cpp
100. Yu et al. (2022). *Orca: A Distributed Serving System for Transformer-Based Generative Models*. OSDI. 📄 https://www.usenix.org/conference/osdi22/presentation/yu
     > OpenAlex không có bản ghi của paper này. Nguồn được xác nhận qua trang hội nghị USENIX.
101. Kwon et al. (2023). *Efficient Memory Management for LLM Serving with PagedAttention*. SOSP. 📄 https://arxiv.org/abs/2309.06180
102. Leviathan, Kalman, Matias (2023). *Fast Inference from Transformers via Speculative Decoding*. ICML. 📄 https://arxiv.org/abs/2211.17192
103. Li et al. (2024). *EAGLE*. ICML. 📄 https://arxiv.org/abs/2401.15077
104. Zheng et al. (2024). *SGLang*. NeurIPS. 📄 https://arxiv.org/abs/2312.07104
105. Zhong et al. (2024). *DistServe*. 📝 https://arxiv.org/abs/2401.09670
106. *vLLM*. 💻 https://github.com/vllm-project/vllm
107. NVIDIA — *TensorRT-LLM*. 💻 https://github.com/NVIDIA/TensorRT-LLM

### Vận hành, bảo mật và tài liệu hóa
108. Carlini et al. (2020). *Extracting Training Data from Large Language Models*. 📝 (theo OpenAlex) https://arxiv.org/abs/2012.07805
109. Greshake et al. (2023). *Not What You've Signed Up For: Indirect Prompt Injection*. AISec. 📄 https://arxiv.org/abs/2302.12173
110. Mitchell et al. (2019). *Model Cards for Model Reporting*. FAccT. 📄 https://arxiv.org/abs/1810.03993
111. Gebru et al. (2021). *Datasheets for Datasets*. Communications of the ACM. 📄 https://arxiv.org/abs/1803.09010
112. Ibrahim et al. (2024). *Simple and Scalable Strategies to Continually Pre-train LLMs*. TMLR. 📄 https://arxiv.org/abs/2403.08763
113. Lewis et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. 📄 https://arxiv.org/abs/2005.11401

### Pháp lý
114. Regulation (EU) 2024/1689 (AI Act). ⚖ https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
     > Chưa đọc trực tiếp.
115. European Commission — AI Act Service Desk, FAQ. 📘 https://ai-act-service-desk.ec.europa.eu/en/faq
     > Thông tin lấy qua kết quả tìm kiếm, chưa mở trang trực tiếp.
116. Báo Chính phủ — *First-ever Law on Artificial Intelligence approved*. 📰 https://en.baochinhphu.vn/first-ever-law-on-artificial-intelligence-approved-111251211093619398.htm ; VnExpress International. 📰 https://e.vnexpress.net/news/tech/vietnam-innovation/national-assembly-passes-first-ever-law-on-artificial-intelligence-4993094.html
     > Thông tin lấy qua kết quả tìm kiếm, chưa mở trang trực tiếp.
