# Hướng dẫn cho Thành viên 2: phần còn lại của Lab 17

> Nhóm **DuLichVui** · Case 2: Săn vé tự động · **Hạn nộp: 23:59 ngày 1/12**
> Huy đã làm xong phần của mình. Đây là những gì **bạn** cần làm, theo thứ tự. Mọi thứ cần dùng đều có sẵn trong repo này.
> **Làm xong thì xoá file này khỏi repo**, vì nó không thuộc cấu trúc nộp bài.

---

## Bước 0. Lấy repo về (5 phút)

1. Nhận lời mời collaborator trong email GitHub. Nếu chưa có lời mời, nhắn Huy thêm bạn.
2. Clone repo:
   ```
   git clone https://github.com/DaoHuyPJ/K5-Track1-Day17-DuLichVui.git
   ```
3. Đọc nhanh [README.md](README.md):
   - **Mục 1–2:** case và giả thuyết của nhóm.
   - **Mục 3:** Conversation Guide, chính là kịch bản phỏng vấn của bạn.

> ⚠️ **Repo đang public.** Không đẩy file ghi âm hay số điện thoại, Zalo của người được phỏng vấn lên repo.

---

## Bước 1. Điền tên vào TEAM.md (1 phút)

Trong [TEAM.md](TEAM.md), thay dòng `| ……… | ……… |` bằng họ tên và mã học viên của bạn.

---

## Bước 2. Phỏng vấn (15 phút)

**Người phù hợp:** người **ngoài nhóm**, **đã tự đặt vé xe, tàu hoặc máy bay trong 30 ngày gần đây**.

**Kịch bản:** dùng **README mục 3**, theo thứ tự:
1. **Lời mở đầu (3.3):** xin phép ghi âm. **Họ đồng ý rồi mới bật ghi âm.**
2. **Recruitment check (3.2):** xác nhận họ đã đặt vé trong 30 ngày. Nếu không thì báo giảng viên để đổi cặp.
3. **Story opener (3.4):** *"Kể mình nghe về lần gần nhất bạn đặt vé cho một chuyến đi…"*
4. **Big 3 Questions (3.5)**, kết hợp **Probe bank (3.6)** để đào sâu.
5. Khi câu chuyện lệch, dùng **3 phản xạ (3.7)**.
6. Cuối buổi xin Zalo hoặc số điện thoại để ngày 19 mời họ thử prototype. **Giữ riêng, không đưa lên repo.**

**Ba điều cần nhớ:**
- ⛔ **Không nói:** AI, săn vé, theo dõi giá, báo giá, giữ chỗ, tự động.
- Hỏi về **lần gần nhất**, không hỏi "thường thì" hay "bạn có muốn…".
- Nghe thấy "có" thì **hỏi tiếp ngay**: "Cụ thể là gì? Vì sao?" Đừng hỏi những câu chỉ cần trả lời có hoặc không.

---

## Bước 3. Tạo 3 file trong `interview/` (20–30 phút)

Thay `MÃ` bằng mã học viên của bạn. Xem file của Huy để làm mẫu: [interview/2A202603642-notes.md](interview/2A202603642-notes.md).

### 3.1 `interview/MÃ-recording-link.md`
Tải bản ghi lên Google Drive → Chia sẻ → "Bất kỳ ai có đường liên kết" (hoặc "Hạn chế" và thêm email giảng viên, TA). Mở link bằng cửa sổ ẩn danh để kiểm tra.

```markdown
# Recording · <Họ tên> (MÃ)

- **Link:** <link Drive>
- **Người tham gia:** P2 · đã đồng ý ghi âm: Có
- **Thời lượng:** … phút
```

### 3.2 `interview/MÃ-transcript.md`
Chuyển ghi âm thành chữ bằng công cụ (Huy dùng WhisperAI). **Giữ nguyên lời của cả hai bên**, không tóm tắt, không sửa ý. Gọi người được phỏng vấn là **P2**, không ghi tên thật.

```markdown
# Transcript · <Họ tên> (MÃ) phỏng vấn P2

> Công cụ: <tên công cụ> · Speaker 1 = <Họ tên> (interviewer) · Speaker 2 = P2

Speaker 1 [00:00]: …
Speaker 2 [00:05]: …
```

### 3.3 `interview/MÃ-notes.md` (Interview Record)
Cột ghi chép chỉ chép **lời P2 nói hoặc việc P2 đã làm**. Nên trích nguyên văn kèm mốc thời gian.

```markdown
# Interview Record · <Họ tên> (MÃ)

**Mã người tham gia:** P2 · **Đúng tiêu chí tuyển:** Có / Không
**Recruitment check:** "…" [mm:ss]
**Đã xin phép ghi âm và được đồng ý:** Có · **Thời lượng:** … phút

| Điều cần giữ lại | Ghi chép |
|---|---|
| **Câu chuyện gần nhất:** user đang ở đâu và cố làm gì? | |
| **User đã thực sự làm gì?** | |
| **Khó khăn và workaround đã dùng** | |
| **Hậu quả hoặc chi phí** | |
| **Điều bất ngờ, trái giả thuyết hoặc một exact quote** | |
```

---

## Bước 4. Điền phần của bạn trong README (10 phút)

1. **Mục 4.1, bảng gom insight:** thay dòng `| ……… | | | |` bằng:
   `| <Họ tên> (MÃ) | <1–2 câu P2 nói nguyên văn> | <nhóm hiểu điều đó nghĩa là gì> | <ủng hộ / bác bỏ / chưa rõ, với giả thuyết nào> |`
   Dòng của Huy ngay phía trên là mẫu.
2. **Mục 5, Reflection:** thay `### ……… · ………` bằng `### <Họ tên> · <MÃ>`, rồi **tự viết** 3 câu trả lời cho 3 câu hỏi có sẵn ở đó.
3. **Mục 6, AI Support Log:** nếu bạn dùng AI ở bất kỳ bước nào, ghi vào bảng: AI giúp gì, và bạn đã sửa gì.

---

## Bước 5. Cùng Huy viết Insight Summary chung (10 phút)

README **mục 4.2 và 4.3**. Hai người đọc 2 file notes rồi trả lời các câu có sẵn ở 4.2. Sau đó viết **Insight 1–3** (mỗi insight kèm ít nhất 1 câu nguyên văn), **kết luận giả thuyết** (ủng hộ / bác bỏ / chưa đủ bằng chứng) và **ẩn số còn lại**. **Không viết chữ "validated".**

---

## Bước 6. Push và nộp

```
git add TEAM.md README.md interview/
git commit -m "Phần của <tên>: interview, insight, reflection"
git push
```
> Lệnh trên chỉ thêm đúng các file bài lab. **Không** dùng `git add .`, để tránh đẩy nhầm file ghi âm hay file khác lên.

**Xoá file hướng dẫn này:**
```
git rm HUONG-DAN-THANH-VIEN-2.md
git commit -m "Xoá file hướng dẫn"
git push
```

**Nộp:** dán link `https://github.com/DaoHuyPJ/K5-Track1-Day17-DuLichVui` vào bài **Lab Submission**. **Mỗi người đều phải nộp.**

---

## ✅ Checklist của bạn

- [ ] Tên và mã học viên trong TEAM.md
- [ ] `interview/MÃ-notes.md`
- [ ] `interview/MÃ-transcript.md`
- [ ] `interview/MÃ-recording-link.md` (đã mở thử bằng cửa sổ ẩn danh)
- [ ] Người được phỏng vấn đã đồng ý ghi âm
- [ ] Dòng của bạn ở README 4.1
- [ ] Reflection 3 câu ở README 5
- [ ] Cùng Huy viết README 4.2 và 4.3
- [ ] Đã push, đã xoá file hướng dẫn, đã nộp link
