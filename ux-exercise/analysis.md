### Phần 1 — Khám phá

- **Marketing hứa:** "Trợ lý ảo thông minh", "Giải đáp nhanh 24/7", "Hỗ trợ mua vé và hành lý".
- **Thực tế dùng:** Giao diện chatbot cơ bản. AI phản ứng nhanh với từ khóa đơn giản (hành lý), nhưng lúng túng với ý định hành động (đặt vé ngay) và câu hỏi đa thực thể (đàn + chó). UI không đổi khi AI sai, chỉ đổi khi chuyển sang người thật.

---

### Phần 2 — Phân tích 4 paths

| Path                     | Phân tích thực tế trên NEO                                                                                                          |
| :----------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| **1. Khi AI đúng**       | **Thấy:** Thông tin số kg hành lý cụ thể. **Confirm:** Có nút Like/Dislike hoặc "Rất hài lòng" ở cuối.                              |
| **2. Khi AI không chắc** | **Xử lý:** Hiện "Wall of text" gồm nhiều link và các trường hợp (Web/App/Đại lý) để user tự lọc.                                    |
| **3. Khi AI sai**        | **Nhận biết:** Trả lời "Cách đặt vé" thay vì "Đặt vé ngay". **Sửa:** User phải gõ lại hoặc gõ "Bạn trả lời sai rồi" (mất 2-3 bước). |
| **4. Khi user mất tin**  | **Fallback:** Rất tốt. Gõ "muốn gặp người thật" là hệ thống chuyển ngay sang nhân viên hỗ trợ.                                      |

- **Tốt nhất:** **Path 4**. Luồng fallback sang con người cực kỳ nhạy, giúp cứu vãn trải nghiệm khách hàng ngay lập tức.
- **Yếu nhất:** **Path 2 & 3**. AI chưa có cơ chế "Clarification" (hỏi lại để làm rõ ý) mà thường nhả text dài gây nhiễu.
- **Gap:** Marketing hứa "Trợ lý ảo" (Augmentation/Action), thực tế vẫn là "Bot trả lời FAQ" (Information).

---

### Phần 3 — Sketch "Làm tốt hơn" (Cải tiến Path 2/3)

**Vấn đề:** Lỗi "Wall of text" khi hỏi về đổi vé/mang nhiều hành lý đặc biệt.

- **As-is (Bên trái):**
  - Màn hình chat hiện một đoạn văn dài 10-15 dòng.
  - User phải cuộn màn hình để đọc, dễ bỏ sót link quan trọng.
  - _Chỗ gãy:_ Quá tải thông tin (Information Overload).
- **To-be (Bên phải):**
  - **Thêm:** UI dạng **Carousel Cards** (Thẻ trượt).
  - **Đổi:** Thay vì text dài, hiện 3 thẻ: `[Vé mua tại Website]` | `[Vé mua tại Đại lý]` | `[Vé mua tại App]`.
  - **Bổ sung:** Nút "Xác nhận thực thể" khi hỏi câu khó: _"Bạn muốn hỏi về Đàn tranh hay Thú cưng?"_.
