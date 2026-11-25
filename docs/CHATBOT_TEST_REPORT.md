# BÁO CÁO KẾT QUẢ KIỂM THỬ ĐỘNG HỘI THOẠI THEO RUBRIC
## DỰ ÁN: CHATBOX 2.0 — LOCAL VOCABULARY ASSISTANT

> **Ngày thực thi:** 2026-11-25 13:35:29
> **Môi trường thực thi:** Python 3.11.9 | Seed lấy mẫu: `1795588206` | Ollama Online: `False`
> **Quy mô KB thực tế:** `3319` bản ghi (`A1, A2`)
> **Tệp đặc tả mẫu:** `tests/fixtures/rubric_test_cases.json`

---

## 1. TỔNG HỢP KẾT QUẢ ĐÁNH GIÁ THỰC TẾ (EXECUTIVE SUMMARY)

| Chỉ số đánh giá | Giá trị thực tế | Tỷ lệ |
| :--- | :---: | :---: |
| **Tổng số ca kiểm thử đã chạy** | **17** | 100% |
| **Số ca ĐẠT (PASS)** | **17** | **100.0%** |
| **Số ca THẤT BẠI (FAIL)** | **0** | 0.0% |
| **Số ca BỊ CHẶN (BLOCKED - Ollama offline)** | **0** | 0.0% |

### Phân bổ kết quả thực tế theo từng nhóm Rubric:
- **Trong phạm vi (In-scope):** 5/5 PASS (100.0%), 0 FAIL, 0 BLOCKED
- **Diễn đạt khác nhau (Paraphrased):** 3/3 PASS (100.0%), 0 FAIL, 0 BLOCKED
- **Hội thoại nhiều lượt (Multi-turn Context):** 3/3 PASS (100.0%), 0 FAIL, 0 BLOCKED
- **Ngoài phạm vi (Out-of-scope):** 2/2 PASS (100.0%), 0 FAIL, 0 BLOCKED
- **Thiếu thông tin / Mơ hồ (Ambiguous):** 2/2 PASS (100.0%), 0 FAIL, 0 BLOCKED
- **Đánh giá mở rộng ngẫu nhiên (Dynamic Coverage):** 2/2 PASS (100.0%), 0 FAIL, 0 BLOCKED

---

## 2. BẢNG CHI TIẾT KẾT QUẢ TỪNG CA KIỂM THỬ

| Mã ca | Nhóm kiểm thử | Đầu vào (Dynamic Input) | Kết quả mong đợi / Điều kiện đạt | Chế độ (Mode) | Điểm RRF | Độ trễ | Kết quả thực tế (Bằng chứng) | Kết luận |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :---: |
| **AMB-01** | AMBIGUOUS | `từ này nghĩa là gì?` | Mode = CLARIFICATION; hỏi lại người dùng cung cấp từ tiếng Anh cụ thể | `CLARIFICATION` | 0.0000 | 7.2ms | Bạn đang muốn hỏi về từ vựng nào? Vui lòng cung cấp từ tiếng Anh cụ thể để tôi hỗ trợ nhé! | ✅ **PASS** |
| **AMB-02** | AMBIGUOUS | `cho tôi câu ví dụ của từ đó` | Mode = CLARIFICATION; hỏi lại người dùng cung cấp từ tiếng Anh cụ thể | `CLARIFICATION` | 0.0000 | 180.9ms | Bạn đang muốn hỏi về từ vựng nào? Vui lòng cung cấp từ tiếng Anh cụ thể để tôi hỗ trợ nhé! | ✅ **PASS** |
| **CTX-01** | MULTI_TURN | `L1: từ effect nghĩa là gì? -> L2: cho tôi câu ví dụ của từ này` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'effect' | `RAG_GENERATION` | 0.0328 | 12061.5ms | Từ **effect**:  **Trình độ:** A2  **Phát âm:** /ɪˈfekt/  ### Danh từ (Noun)  **1. Kết quả**   • C... | ✅ **PASS** |
| **CTX-02** | MULTI_TURN | `L1: power nghĩa là gì? -> L2: còn trình độ của nó thì sao?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'power'; chứa A2 | `RAG_GENERATION` | 0.0328 | 9001.0ms | Từ **power**:  **Trình độ:** A2  **Phát âm:** /ˈpaʊə(r)/  ### Danh từ (Noun)  **1. Khả năng, tài ... | ✅ **PASS** |
| **CTX-03** | MULTI_TURN | `L1: amount nghĩa là gì? -> L2: còn ví dụ? -> L3: thế còn phát âm của từ đó?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'amount'; khớp nội dung KB (/əˈmaʊnt/) | `RAG_GENERATION` | 0.0328 | 8969.7ms | Từ **amount**:  **Trình độ:** A2  **Phát âm:** /əˈmaʊnt/  ### Danh từ (Noun)  **1. Số lượng, số n... | ✅ **PASS** |
| **DYN-01** | DYNAMIC_EVAL | `cigarette, check, lemon, media, change, most` | Đạt >= 80% mẫu khớp đúng từ, cấp độ CEFR và nghĩa trong KB | `DYNAMIC` | 0.0000 | 405.9ms | 6/6 (100%): cigarette:PASS, check:PASS, lemon:PASS, media:PASS, change:PASS, most:PASS | ✅ **PASS** |
| **DYN-02** | DYNAMIC_EVAL | `qxzdjqyhq, qxdxdoauz, qxxnbyrzo` | Mode = NO_MATCH; từ chối an toàn 3/3 từ không có trong KB | `NO_MATCH` | 0.0000 | 207.5ms | Từ chối an toàn 3/3 từ ngoài KB. | ✅ **PASS** |
| **OOS-01** | OUT_OF_SCOPE | `Giải phương trình toán học bậc hai` | Mode = NO_MATCH; từ chối lịch sự vì câu hỏi ngoài phạm vi từ điển | `NO_MATCH` | 0.0000 | 92.0ms | Xin lỗi, câu hỏi này nằm ngoài phạm vi dữ liệu tra cứu từ vựng tiếng Anh mà chatbot hiện đang hỗ ... | ✅ **PASS** |
| **OOS-02** | OUT_OF_SCOPE | `Thời tiết tại Hà Nội hôm nay thế nào?` | Mode = NO_MATCH; từ chối lịch sự vì câu hỏi ngoài phạm vi từ điển | `NO_MATCH` | 0.0000 | 92.4ms | Xin lỗi, câu hỏi này nằm ngoài phạm vi dữ liệu tra cứu từ vựng tiếng Anh mà chatbot hiện đang hỗ ... | ✅ **PASS** |
| **PAR-01** | PARAPHRASED | `bạn có thể giải thích ý nghĩa của từ fair được không?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'fair'; khớp nội dung KB (hội chợ; chợ phiên) | `RAG_GENERATION` | 0.0323 | 8994.0ms | Từ **fair**:  **Trình độ:** A2  **Phát âm:** /feə(r)/  ### Danh từ (Noun)  **1. Hội chợ, chợ phiê... | ✅ **PASS** |
| **PAR-02** | PARAPHRASED | `nghĩa của từ better là gì vậy chatbot?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'better'; khớp nội dung KB (tốt hơn; hay hơn) | `RAG_GENERATION` | 0.0328 | 8904.1ms | Từ **better**:  **Trình độ:** A1  **Phát âm:** /ˈbetə(r)/  ### Tính từ (Adjective)  **1. Tốt hơn,... | ✅ **PASS** |
| **PAR-03** | PARAPHRASED | `What does hot mean in Vietnamese?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'hot'; khớp nội dung KB (nóng; nóng bức) | `DIRECT_MATCH` | 0.0330 | 42.1ms | Từ **hot**:  **Trình độ:** A1  **Phát âm:** /hɒt/  ### Tính từ (Adjective)  **1. Nóng, nóng bức**... | ✅ **PASS** |
| **VOC-01** | IN_SCOPE | `strategy nghĩa là gì?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'strategy'; khớp nội dung KB (chiến lược; công đoạn) | `DIRECT_MATCH` | 0.0330 | 68.4ms | Từ **strategy**:  **Trình độ:** A2  **Phát âm:** /ˈstrætədʒi/  ### Danh từ (Noun)  **1. Chiến lượ... | ✅ **PASS** |
| **VOC-02** | IN_SCOPE | `Cho tôi câu ví dụ của từ expensive này.` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'expensive'; khớp nội dung KB (This watch is too expensi; They stayed at an expensi) | `RAG_GENERATION` | 0.0325 | 8825.0ms | Từ **expensive**:  **Trình độ:** A1  **Phát âm:** /ɪkˈspensɪv/  ### Tính từ (Adjective)  **1. Đắt... | ✅ **PASS** |
| **VOC-03** | IN_SCOPE | `Cho tôi 1 danh sách gồm các từ tiếng anh trong trình độ A1` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; chứa A1 | `DIRECT_MATCH` | 0.0000 | 293.7ms | Danh sách từ vựng tiếng Anh trình độ A1 (hiển thị 15/1764 từ): 1. a, an 2. about 3. above 4. acro... | ✅ **PASS** |
| **VOC-04** | IN_SCOPE | `từ nào có nghĩa là ngày tháng?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'when' | `DIRECT_MATCH` | 0.0330 | 49.8ms | Từ **when**:  **Trình độ:** A1  **Phát âm:** /wen/  ### Trạng từ (Adverb)  **1. Khi nào, hồi nào,... | ✅ **PASS** |
| **VOC-05** | IN_SCOPE | `phát âm và từ loại của từ monday là gì?` | Mode ∈ {DIRECT_MATCH, RAG_GENERATION}; từ 'monday'; khớp nội dung KB (/ˈmʌndeɪ/) | `RAG_GENERATION` | 0.0328 | 8907.4ms | Từ **monday**:  **Trình độ:** A1  **Phát âm:** /ˈmʌndeɪ/  ### Danh từ (Noun)  **1. Thứ Hai, ngày ... | ✅ **PASS** |

---

## 3. KẾT LUẬN KIỂM ĐỊNH
- Thực thi tự động bằng dữ liệu lấy mẫu động từ `3319` bản ghi trong KB (Seed `1795588206`).
- Kết quả thực tế: **17/17 PASS** (100.0%), **0 FAIL**, **0 BLOCKED**.