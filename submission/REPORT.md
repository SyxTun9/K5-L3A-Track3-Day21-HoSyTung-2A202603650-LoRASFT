# LAB 21 · Báo cáo (1 trang)

Nhóm: Hồ Sỹ Tùng (cá nhân) · Máy: Windows, NVIDIA GeForce RTX 3050 Laptop GPU (4GB VRAM, bf16) · Adapter: live do cá nhân train (`adapters/n21-lora`)
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-HoSyTung-2A202603650-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: [Google Drive](https://drive.google.com/drive/folders/1sjWbOVfttbL7a8J2E6ysFZHkg4ix25a_?usp=sharing) / Hugging Face sau khi upload · Công cụ AI đã dùng: Antigravity (hỗ trợ chạy pipeline, tối ưu VRAM cho RTX 3050 4GB và tổng hợp báo cáo)

## 1 · Mask audit
Ở chế độ `decision`, loss chỉ được tính trên đúng 37/1194 token (3.1%) là quyết định gọi tool cuối cùng (`<tool_call>…</tool_call><|im_end|>`). Toàn bộ system prompt, câu hỏi người dùng, các lượt trước đó, khối `<think></think>` và đặc biệt là `<tool_response>` đều bị loại (`labels = -100`) vì tool result là phản hồi của môi trường chứ không phải lời của model; train lên nó sẽ dạy model tự bịa observation. Ngoài ra, prompt lúc inference được kiểm chứng là prefix chính xác của text training (`True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, `target_modules=all-linear`, `dropout=0.05`, `lr=2e-4`, `epochs=1`, `effective_batch=8` (`batch_size=1`, `grad_accum=8`, `bf16`, gradient checkpointing) · rows: 1040 (3.1% supervised tokens; 10,092,544 / 606,142,464 trainable params = 1.67%) · thời gian: 23.3 phút.
Training loss giảm đều từ 0.6787 (step 5) xuống 0.0039 (step 130, trung bình 0.0637), nhưng loss giảm chỉ cho biết model khớp dữ liệu train chứ không đảm bảo thực thi đúng tool trên task dev mới, nên không dùng loss để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 dev tasks)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.40 | 9861 |
| adapted | zero | 1.00 | 2986 |
| regression: contract còn lại (SQL, `few`) | base → adapted | 0.13 → 0.30 | |

Kết luận: Fine-tune LoRA thắng áp đảo prompt mạnh nhất của base (`few`) trên contract `tool`, nâng `pass^k` từ 0.40 lên 1.00 (và `pass^1` từ 0.41 lên 1.00) trong khi dùng prompt `zero` ngắn hơn, giúp giảm lượng token tiêu thụ mỗi task giải được hơn 3.3 lần (9861 → 2986). Đổi lại, chi phí là thời gian train (23.3 phút) và rủi ro regression trên tác vụ khác, nhưng kết quả đo trên contract `sql` cho thấy không bị suy giảm mà thậm chí tăng từ 0.13 lên 0.30 (format compliance tăng từ 0.66 lên 1.00).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 0.97 |
| `n21-Q8_0.gguf` | 639.4 | 0.97 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.97 |

Chat template đã được nhúng đầy đủ trong file GGUF (`template_in_gguf = true`, 4168 ký tự) và chạy khớp trên cùng 30 task IDs. Sau khi export và lượng tử hóa xuống tận `Q4_K_M` (giảm ~3 lần dung lượng từ 1198.2 MB xuống 396.7 MB), `pass^k` giảm rất nhẹ từ 1.00 xuống 0.97 (`pass^1 = 0.99`, `format = 1.00`) — mức sai lệch nhỏ (1/90 lượt) chấp nhận được khi chuyển sang `llama-server`.

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện chỉ chạy trên 30 dev tasks (`--limit 30`) với `k = 3` và một seed train duy nhất (`seed = 21`), nên chưa đánh giá hết phương sai trên toàn bộ tập dev đầy đủ hoặc khi đổi seed. Ngoài ra, dữ liệu LogiX-VN là dữ liệu synthetic với schema cố định, nên kết quả 1.00 chưa phản ánh đầy đủ khả năng tổng quát hóa sang các tình huống ngoại lệ hoặc dữ liệu thực tế phức tạp hơn.
