# KIẾN TRÚC TRUY XUẤT TRI THỨC: LEXICAL MATCHER, BM25, BGE-M3 & CHROMADB

> **Phạm vi tài liệu:** Giải thích chi tiết cơ chế hoạt động của 4 thành phần cốt lõi trong tầng truy xuất của **Chatbox 2.0** (`Lexical`, `BM25`, `BGE-M3`, `ChromaDB`) và cách `HybridRetriever` hợp nhất chúng qua **Reciprocal Rank Fusion (RRF)** cùng các cổng kiểm soát (Domain Gate & Relevance Gate).
>
> **Lưu ý thuật ngữ:** *BM25* (Okapi BM25, đôi khi viết nhầm là *bme25*) là thuật toán xếp hạng từ khóa thưa (sparse lexical retrieval), được cài đặt trong dự án bằng thư viện `rank_bm25` (`BM25Okapi`).

---

## 1. Bức tranh tổng thể: Phễu truy xuất đa tầng (Layered Retrieval Funnel)

Khi `ChatEngine` ([src/chat/engine.py](file:///c:/Code/File/python/chatbox2.0/src/chat/engine.py#L337-L468)) nhận được câu hỏi đã được `TopicTracker` phân giải đại từ (`resolved_query`), hệ thống giữ khóa đọc `IndexAccessCoordinator.read_lock()` và gọi `HybridRetriever.retrieve()` ([src/retriever/hybrid_retriever.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/hybrid_retriever.py#L157-L273)) theo luồng 5 bước:

```mermaid
flowchart TD
    Q["Câu hỏi người dùng (resolved_query)"] --> DG{"0. Domain Gate<br/>(is_in_scope_domain)"}
    DG -- "Ngoài phạm vi (B1/B2/C1/C2 hoặc từ EN không có trong KB)" --> NM1["NO_MATCH"]
    DG -- "Trong phạm vi" --> LM["1. LexicalMatcher.match()"]
    LM -- "score >= 0.95 (Fast-Path)" --> DM1["DIRECT_MATCH<br/>(Trả lời ngay, bỏ qua BM25 & BGE-M3)"]
    LM -- "score < 0.95 hoặc None" --> PAR["2. Chạy song song Sparse + Dense"]
    PAR --> BM["BM25Retriever.search()<br/>(BM25Okapi, top 15)"]
    PAR --> BG["BGEChromaRetriever.search()<br/>(BGE-M3 + ChromaDB cosine, top 15, sim >= 0.45)"]
    BM --> RRF["3. Reciprocal Rank Fusion (RRF, k=60)<br/>score = 1/(60+rank_bm25) + 1/(60+rank_bge)"]
    BG --> RRF
    RRF --> RG{"4. Relevance Gate"}
    RG -- "rrf >= 0.033" --> DM2["DIRECT_MATCH"]
    RG -- "0.012 <= rrf < 0.033" --> RAG["RAG_GENERATION<br/>(Lấy top 3 context -> Qwen2.5:7B)"]
    RG -- "rrf < 0.012" --> NM2["NO_MATCH"]
```

---

## 2. Lexical Matching (`LexicalMatcher`)

* **Tệp nguồn:** [src/retriever/lexical_matcher.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/lexical_matcher.py#L47-L289)
* **Bản chất:** So khớp **tất định dựa trên luật, bảng băm (hash map), biểu thức chính quy (regex) và độ chồng lấp token Jaccard**. Không dùng mô hình học sâu, độ trễ dưới 1 ms.

### 2.1. Cách lập bảng tra cứu (`_rebuild_maps`)
Khi khởi tạo hoặc `reload()`, `LexicalMatcher` xây dựng 4 bảng ánh xạ trong RAM từ danh sách `QARecord`. Nếu có bản ghi trùng khóa, `_source_priority()` ưu tiên theo thứ tự: nguồn URL từ điển `http://`/`https://` (`+100`), nguồn có `cambridge`/`oxford` (`+50`), bản ghi có `sheet` khác `csv_data` (`+10`):
1. `exact_map`: Câu hỏi gốc viết thường (`r.question.strip().lower()`) $\rightarrow$ `QARecord`.
2. `normalized_map`: Câu hỏi đã bỏ dấu tiếng Việt và dấu câu (`r.normalized_question` qua `normalize_vietnamese_text` ở [src/data/loader.py](file:///c:/Code/File/python/chatbox2.0/src/data/loader.py#L32-L40)) $\rightarrow$ `QARecord`.
3. `vocab_en_map`: Từ vựng tiếng Anh $\rightarrow$ `QARecord` (trích từ mẫu `"{word} nghĩa là gì"` ở sheet `"danhsachtutienganhA1-B2"` / `"DICTIONARY_ENTRIES"` và từ trường `r.word`).
4. `vie_meaning_map`: Cụm nghĩa tiếng Việt trích từ các dòng giải nghĩa trong `r.answer` (tách theo dấu `,` hoặc `;`, loại bỏ phần trong ngoặc đơn và số thứ tự) $\rightarrow$ `QARecord`, phục vụ tra cứu ngược **Việt $\rightarrow$ Anh**.

### 2.2. Thác ưu tiên so khớp (`match`)
Khi người dùng gửi câu hỏi, `match(query)` kiểm tra lần lượt từ chặt đến lỏng:
1. **`EXACT` (`score = 1.0`):** Khớp chính xác 100% chữ thường trong `exact_map`.
2. **`NORMALIZED_EXACT` (`score = 0.98`):** Khớp sau khi bỏ dấu tiếng Việt & dấu câu trong `normalized_map`.
3. **`CORE_NORMALIZED_EXACT` (`score = 0.96`):** Dùng `clean_conversational_fillers()` bóc bỏ từ đệm hội thoại (*"cho mình hỏi"*, *"bạn ơi"*, *"nhé"*, *"ạ"*, *"vậy"*...) rồi chuẩn hóa không dấu để tra `normalized_map`.
4. **Tra cứu Việt $\rightarrow$ Anh (`0.98` / `0.96`):** Khớp 7 mẫu regex dịch Việt $\rightarrow$ Anh (`VIE_TO_ENG_PATTERN`, bỏ qua nếu cụm trích được nằm trong `vocab_en_map` để tránh nhầm tra từ tiếng Anh) hoặc khớp trực tiếp trong `vie_meaning_map` (`VIE_TO_ENG_EXACT`, `VIE_TO_ENG_CORE_EXACT`).
5. **`VOCAB_PATTERN` (`score = 0.95`):** Khớp 7 mẫu regex hỏi nghĩa tiếng Việt/tiếng Anh (như `"nghĩa của từ X"`, `"X có nghĩa là gì"`, `"what does X mean"`, `"meaning of X"`) với `vocab_en_map`.
6. **`EXAMPLE_PATTERN` (`score = 0.95`) & `LEVEL_PATTERN` (`score = 0.95`):** Bắt mẫu hỏi ví dụ (`"ví dụ của từ X"`) và danh sách theo trình độ (`"trình độ a1/a2/b1/b2"`).
7. **`TOKEN_JACCARD` (`score >= 0.70`):** Loại bỏ `VIETNAMESE_STOPWORDS` rồi tính hệ số Jaccard $\frac{|Q \cap D|}{|Q \cup D|}$ trên từng bản ghi (bắt buộc từ `r.word` phải xuất hiện trong câu hỏi nếu bản ghi gắn với từ vựng cụ thể).

> [!NOTE]
> Trong [HybridRetriever.retrieve()](file:///c:/Code/File/python/chatbox2.0/src/retriever/hybrid_retriever.py#L188-L200), chỉ những kết quả `LexicalMatcher` có **`score >= 0.95`** mới kích hoạt **Fast-Path `DIRECT_MATCH`** (bỏ qua luôn BM25 và BGE-M3). Các kết quả `TOKEN_JACCARD` có điểm trong khoảng `0.70 – 0.94` không đi đường tắt mà vẫn chạy xuống BM25 + BGE-M3.

---

## 3. BM25 (`BM25Retriever`)

* **Tệp nguồn:** [src/retriever/bm25_retriever.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/bm25_retriever.py#L1-L106)
* **Thư viện:** `rank_bm25.BM25Okapi` (chỉ mục thưa trên RAM, xây dựng tức thì).

### 3.1. Công thức Okapi BM25
BM25 chấm điểm mức độ liên quan giữa tài liệu $D$ và truy vấn $Q$ dựa trên tần suất từ khóa và độ hiếm toàn cục (IDF):

$$\text{BM25}(D, Q) = \sum_{q_i \in Q} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

* **$\text{IDF}(q_i)$:** Từ càng hiếm (như `"abandon"`) có trọng số càng cao; từ xuất hiện quá nhiều bị giảm trọng số.
* **Bão hòa tần suất ($k_1 = 1.5$):** Một từ lặp lại nhiều lần trong cùng 1 tài liệu không làm điểm tăng tuyến tính vô hạn.
* **Chuẩn hóa độ dài ($b = 0.75$):** Tài liệu quá dài so với độ dài trung bình (`avgdl`) sẽ bị giảm điểm nhẹ để công bằng với tài liệu ngắn.

### 3.2. Cách hoạt động trong Chatbox 2.0
* **Văn bản lập chỉ mục (`_build_index`):** Mỗi `QARecord` được ghép thành chuỗi:
  `f"{r.word} {r.question} {r.answer[:200]}"`
* **Tokenization song hành có dấu & không dấu (`tokenize_for_bm25`):**
  Hàm đưa văn bản về chữ thường, xóa dấu câu (`[^\w\s]`), đồng thời tạo bản bỏ dấu tiếng Việt (`normalize_vietnamese_text`), rồi **nối cả hai bản** (`f"{low_clean} {norm_clean}"`) trước khi tách theo khoảng trắng. Nhờ vậy, người dùng gõ không dấu vẫn khớp được tài liệu có dấu, còn gõ đúng dấu sẽ khớp cả hai dạng token và đạt điểm cao hơn.
* **Lọc từ đệm (`BM25_STOPWORDS`):** Khi `search(query, top_k=15)`, các từ đệm rập khuôn (cả có dấu và không dấu như `"từ"`, `"tu"`, `"này"`, `"nay"`, `"nghĩa"`, `"nghia"`, `"tiếng"`, `"tieng"`...) bị loại bỏ trước khi gọi `bm25.get_scores(search_tokens)` (chỉ giữ lại nếu sau khi lọc không còn token nào).
* **Đầu ra:** Sắp xếp giảm dần, chỉ giữ bản ghi có `score > 0.0`, trả về tối đa `BM25_TOP_K = 15` ứng viên kèm thứ hạng 1-indexed.

---

## 4. BGE-M3 (`BGEChromaRetriever` & `EmbeddingModelManager`)

* **Tệp nguồn:** [src/retriever/bge_chroma.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/bge_chroma.py#L113-L274), [src/resource/manager.py](file:///c:/Code/File/python/chatbox2.0/src/resource/manager.py#L147-L265), [config/settings.py](file:///c:/Code/File/python/chatbox2.0/config/settings.py#L74-L122)
* **Mô hình:** `BAAI/bge-m3`, vector dày **1024 chiều** (`BGE_EMBEDDING_DIM = 1024`), chạy **100% offline** (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`, `local_files_only=True`).

### 4.1. Cơ chế mã hóa ngữ nghĩa
* **BGE-M3 là gì:** Mô hình Transformer đa ngữ (hỗ trợ hơn 100 ngôn ngữ, bao gồm tiếng Anh và tiếng Việt). Về mặt kiến trúc gốc, BGE-M3 hỗ trợ 3 đầu ra (dense, sparse, multi-vector ColBERT). Trong **Chatbox 2.0**, mô hình được nạp qua `sentence_transformers.SentenceTransformer` để lấy **Dense Embedding 1024 chiều** chuẩn hóa L2 (`normalize_embeddings=True`), còn phần khớp từ khóa thưa được giao riêng cho `BM25Okapi` và `LexicalMatcher`.
* **Nội dung được nhúng thành vector:**
  `f"Câu hỏi: {r.question}. Từ vựng: {r.word}. {r.answer[:250]}"`
* **Giá trị mang lại:** Chiếu cả câu hỏi tiếng Việt và giải nghĩa tiếng Anh vào cùng không gian 1024 chiều, giúp tìm đúng từ ngay cả khi câu hỏi diễn đạt vòng vo, đồng nghĩa hoặc hỏi nghĩa Việt $\rightarrow$ Anh mà không trùng từ khóa.

### 4.2. Quản lý thiết bị & chống tràn VRAM
* **Singleton `EmbeddingModelManager`:** Đảm bảo toàn tiến trình chỉ giữ 1 bản sao BGE-M3 trong bộ nhớ, bảo vệ bởi `RLock` và `track_inference()`.
* **Tách thiết bị Chat vs. Indexing:**
  * Khi **truy vấn chat (`search`)**: Mặc định chạy trên **`cpu`** (`EMBEDDING_CHAT_DEVICE = "cpu"`) để nhường toàn bộ VRAM GPU cho LLM `qwen2.5:7b` qua Ollama.
  * Khi **nạp dữ liệu lớn (`_encode_texts_safe`)**: Có thể chạy trên **GPU CUDA** (`INDEXING_GPU_BATCH_SIZE = 64`) hoặc CPU (`INDEXING_CPU_BATCH_SIZE = 32`). Nếu gặp `CUDA OutOfMemoryError`, hệ thống tự giải phóng cache, giảm dần `batch_size` một nửa đến mức `<= 8`, rồi tự động chuyển về CPU (`batch_size = 16`).

---

## 5. ChromaDB (`BGEChromaRetriever`)

* **Tệp nguồn:** [src/retriever/bge_chroma.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/bge_chroma.py#L26-L533)
* **Lưu trữ:** Cơ sở dữ liệu vector nhúng (embedded persistent) lưu trên ổ đĩa tại `chroma_db/` (`settings.CHROMA_DIR`), truy cập qua singleton `chromadb.PersistentClient` (`get_shared_chroma_client`).

### 5.1. Cấu trúc lưu trữ & chỉ mục HNSW
* **Collection:** `"english_vocab_master"` (`settings.CHROMA_COLLECTION_NAME`), cấu hình **`metadata={"hnsw:space": "cosine"}`** — sử dụng đồ thị HNSW (Hierarchical Navigable Small World) để tìm láng giềng gần nhất xấp xỉ theo **khoảng cách cosine**.
* **Mỗi phần tử trong collection gồm:**
  * `ids`: `r.record_id`
  * `embeddings`: Vector 1024 chiều đã chuẩn hóa L2 từ BGE-M3
  * `documents`: Chuỗi `f"Câu hỏi: {r.question}. Từ vựng: {r.word}. {r.answer[:250]}"`
  * `metadatas`: `{"record_id", "word", "sheet", "source", "level"}`
* **Vòng đời đồng bộ dữ liệu:** Hỗ trợ `build_or_load_collection()`, `add_records()` (kiểm tra trùng ID trước khi thêm), `upsert_records()`, `delete_records()`, `clear_collection()`, và `reload()`. Thuộc tính `@property def collection` tự kiểm tra `count()` và tự kết nối lại nếu handle cũ bị vô hiệu hóa sau khi re-index.

### 5.2. Truy vấn & chuyển đổi điểm tương đồng (`search`)
1. Mã hóa câu truy vấn bằng BGE-M3 trên CPU (`normalize_embeddings=True`).
2. Gọi `collection.query(query_embeddings=[query_vector], n_results=n_results)` với `n_results = min(top_k, len(self.records), self.collection.count())` (`BGE_TOP_K = 15`).
3. ChromaDB trả về **khoảng cách cosine** $d = 1 - \cos(\mathbf{q}, \mathbf{v})$.
4. Hệ thống quy đổi sang điểm tương đồng: `sim_score = max(0.0, 1.0 - float(dist))`.
5. Lọc bỏ mọi kết quả có **`sim_score < 0.45`**, ánh xạ `rec_id` qua `self.rec_map` thành `QARecord` và trả về `(rec, round(sim_score, 4), rank)`.

---

## 6. Hợp nhất RRF & Cổng ngưỡng (`HybridRetriever`)

* **Tệp nguồn:** [src/retriever/hybrid_retriever.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/hybrid_retriever.py#L209-L273), [config/settings.py](file:///c:/Code/File/python/chatbox2.0/config/settings.py#L91-L103)

Vì điểm BM25 (số thực không chặn trên) và độ tương đồng cosine của BGE-M3 (`0.45 – 1.0`) không cùng thang đo, `HybridRetriever` hợp nhất hai danh sách bằng **Reciprocal Rank Fusion (RRF)** dựa hoàn toàn vào **thứ hạng**:

$$\text{RRF}(d) = \frac{1}{k + \text{rank}_{\text{BM25}}(d)} + \frac{1}{k + \text{rank}_{\text{BGE}}(d)}, \quad k = 60$$

*(Nếu tài liệu chỉ xuất hiện ở một trong hai danh sách, chỉ cộng thành phần tương ứng.)*

Sau đó, hệ thống chọn top `FINAL_TOP_K = 3` (hoặc `TOP_K_RETRIEVAL = 3` từ `ChatEngine`) và đi qua **Relevance Gate**:
* `rrf_score >= 0.033` (`DIRECT_MATCH_RRF_THRESHOLD`) $\rightarrow$ `DIRECT_MATCH` (trả về dữ liệu gốc đã định dạng, không qua LLM).
* `0.012 <= rrf_score < 0.033` (`RAG_RRF_THRESHOLD`) $\rightarrow$ `RAG_GENERATION` (gửi top 3 context sang `Qwen2.5:7B` qua LangChain LCEL).
* `rrf_score < 0.012` $\rightarrow$ `NO_MATCH`.

> [!IMPORTANT]
> **Ghi chú kỹ thuật về ngưỡng `DIRECT_MATCH_RRF_THRESHOLD = 0.033`:**
> Với hằng số `RRF_K = 60`, điểm RRF lý thuyết cao nhất khi 1 bản ghi đứng `#1` ở cả BM25 lẫn BGE-M3 là $\frac{1}{61} + \frac{1}{61} = \frac{2}{61} \approx 0.032787 < 0.033$. Do đó, ở cấu hình hiện tại, nhánh `DIRECT_MATCH` trong `HybridRetriever.retrieve()` chỉ được kích hoạt bởi **Fast-Path `LexicalMatcher`** (gán `rrf_score = 0.033`), còn các kết quả RRF thuần (không qua fast-path) có `rrf_score >= 0.012` sẽ đi vào `RAG_GENERATION`.

---

## 7. Tài liệu & Module kế thừa (Legacy)

* [src/retriever/vector_matcher.py](file:///c:/Code/File/python/chatbox2.0/src/retriever/vector_matcher.py): Lớp `VectorMatcher` cũ lưu ma trận vector ra tệp `.npy` (`data/processed/embeddings.npy`) và nhân ma trận trực tiếp bằng `np.dot`. Trong kiến trúc hiện tại, module này đã được thay thế hoàn toàn bởi `BGEChromaRetriever` (BGE-M3 + ChromaDB HNSW).
