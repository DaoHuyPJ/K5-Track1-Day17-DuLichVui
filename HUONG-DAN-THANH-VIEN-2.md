# Hướng dẫn cho Thành viên 2: phần còn lại của Lab 17

> Nhóm **DuLichVui** · Case 2: Săn vé tự động · **Hạn nộp: 23:59 ngày 1/12**
> Huy đã làm xong phần của mình. File này liệt kê những gì **bạn** cần làm, theo thứ tự.
> Làm xong bài thì có thể xoá file này khỏi repo.

---

## Bước 0. Lấy repo về (5 phút)

1. Nhận lời mời collaborator trong email GitHub. Nếu chưa có lời mời, nhắn Huy thêm bạn.
2. Clone repo:
   ```
   git clone https://github.com/DaoHuyPJ/K5-Track1-Day17-DuLichVui.git
   ```
3. Đọc nhanh [README.md](README.md) mục 1–3 để nắm case, giả thuyết và Conversation Guide.

> ⚠️ **Repo đang public.** Không đẩy file ghi âm hay số điện thoại, Zalo của người được phỏng vấn lên repo.

---

## Bước 1. Điền tên vào TEAM.md (1 phút)

Trong [TEAM.md](TEAM.md), thay dòng `| ……… | ……… |` bằng họ tên và mã học viên của bạn.

---

## Bước 2. Nháp cá nhân Chặng 1 (15 phút, **không dùng AI**)

Mở [01-problem-hypothesis.md](01-problem-hypothesis.md), mục 0. Điền **cột "Thành viên 2"**: thay `………` ở tiêu đề cột bằng tên của bạn, rồi viết ý của bạn vào 5 ô.

| Ô | Tự trả lời |
|---|---|
| Capability trung tính | Bỏ hết chữ AI, giữ chỗ, báo giá thì người dùng cuối cùng muốn đạt được gì? "Giúp người … có thể …" |
| Actor nghĩ tới đầu tiên | Một người cụ thể: là ai, đi đâu, đi với ai? Ai **không** gặp vấn đề này? |
| Job | Chuyện gì khiến việc đặt vé bắt đầu? Họ đang cố làm xong việc gì? Hiện tại họ làm từng bước ra sao? |
| Pain nghĩ là chính | Bước nào dễ vướng nhất, vì sao? Hậu quả cụ thể là gì? |
| Evidence muốn tìm | Khi phỏng vấn, nghe chi tiết gì thì bạn **tin** pain có thật? Nghe gì thì bạn **thôi tin**? |

> Nên tự viết **trước** khi đọc cột của Huy và bản hội tụ ở mục 1–6, để ý của hai người còn khác nhau.

---

## Bước 3. Phỏng vấn (15 phút)

**Người phù hợp:** người **ngoài nhóm**, **đã tự đặt vé xe, tàu hoặc máy bay trong 30 ngày gần đây**.

**Kịch bản:** dùng [03b-kich-ban-phong-van.md](03b-kich-ban-phong-van.md). Ba điều cần nhớ:
- ⛔ **Không nói:** AI, săn vé, theo dõi giá, báo giá, giữ chỗ, tự động.
- Hỏi về **lần gần nhất**, không hỏi "thường thì" hay "bạn có muốn…".
- Nghe thấy "có" thì **hỏi tiếp ngay**: "Cụ thể là gì? Vì sao?" *(Lỗi Huy gặp ở cuộc phỏng vấn trước là không hỏi tiếp.)*

**Trước khi ghi âm:** nói rõ mục đích, chỉ dùng cho bài học, không chia sẻ công khai. **Họ đồng ý rồi mới bật ghi âm.** Cuối buổi xin Zalo hoặc số điện thoại để ngày 19 mời họ thử prototype. Thông tin liên lạc này giữ riêng, **không** đưa lên repo.

---

## Bước 4. Tạo 3 file trong `interview/` (20–30 phút)

Thay `MÃ` bằng mã học viên của bạn. Mở file của Huy để xem mẫu đã điền: [interview/2A202603642-notes.md](interview/2A202603642-notes.md).

### 4.1 `interview/MÃ-recording-link.md`
Tải bản ghi lên Google Drive → Chia sẻ → "Bất kỳ ai có đường liên kết" (hoặc "Hạn chế" và thêm email giảng viên, TA). Mở link bằng cửa sổ ẩn danh để kiểm tra.

```markdown
# Recording · <Họ tên> (MÃ)

- **Link:** <link Drive>
- **Người tham gia:** P2 · đã đồng ý ghi âm: Có
- **Thời lượng:** … phút
```

### 4.2 `interview/MÃ-transcript.md`
Chuyển ghi âm thành chữ bằng công cụ (Huy dùng WhisperAI). **Giữ nguyên lời của cả hai bên**, không tóm tắt, không sửa ý. Chỉ gọi người được phỏng vấn là **P2**, không ghi tên thật.

```markdown
# Transcript · <Họ tên> (MÃ) phỏng vấn P2

> Công cụ: <tên công cụ> · Speaker 1 = <Họ tên> (interviewer) · Speaker 2 = P2

Speaker 1 [00:00]: …
Speaker 2 [00:05]: …
```

### 4.3 `interview/MÃ-notes.md` (Interview Record)
Cột ghi chép chỉ chép **lời P2 nói hoặc việc P2 đã làm**, nên trích nguyên văn kèm mốc thời gian.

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

## Bước 5. Điền phần của bạn trong README (10 phút)

1. **Mục 4.1, bảng gom insight:** thay dòng `| ……… | | | |` bằng:
   `| <Họ tên> (MÃ) | <1–2 câu P2 nói nguyên văn> | <nhóm hiểu điều đó nghĩa là gì> | <ủng hộ / bác bỏ / chưa rõ, với giả thuyết nào> |`
   Xem dòng của Huy ngay phía trên để làm mẫu.
2. **Mục 5, Reflection:** thay `### ……… · ………` bằng `### <Họ tên> · <MÃ>`, rồi **tự viết** 3 câu:
   1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc giả thuyết?
   2. Câu hỏi nào giúp người dùng kể tình huống cụ thể? Chỗ nào mình dẫn dắt hoặc bỏ lỡ tín hiệu?
   3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?
3. **Mục 6, AI Support Log:** nếu bạn dùng AI ở bất kỳ bước nào, ghi vào bảng: AI giúp gì, và bạn đã sửa gì.

---

## Bước 6. Cùng Huy viết Insight Summary chung (10 phút)

README **mục 4.2 và 4.3**. Hai người đọc 2 file notes rồi trả lời:
- Tình huống, hành vi hay workaround nào **lặp lại ở cả 2 người**?
- Giả thuyết nào (A giá, B chờ bạn bè, (a) quá nhiều thông tin, (c) sợ bị lừa) **có bằng chứng**? Giả thuyết nào bị bác bỏ hoặc không ai nhắc tới?
- Điều gì **bất ngờ**? *(Ở cuộc của Huy, P1 khó chịu nhất là **xe nhồi nhét khách**, không phải giá.)*
- Điều gì vẫn chỉ là giả định, cần thử ở ngày 19?

Sau đó viết **Insight 1–3** (mỗi insight kèm ít nhất 1 câu nguyên văn), **kết luận giả thuyết** (ủng hộ / bác bỏ / chưa đủ bằng chứng) và **ẩn số còn lại**. **Không viết chữ "validated".**

---

## Bước 7. Push và nộp

```
git add .
git commit -m "Phần của <tên>: interview, insight, reflection"
git push
```
> Trước khi `git add .`, kiểm tra trong folder **không có file ghi âm** (.m4a, .mp3, .mp4, .wav) và **không có file chứa Zalo hoặc số điện thoại** của người được phỏng vấn.

**Nộp:** dán link `https://github.com/DaoHuyPJ/K5-Track1-Day17-DuLichVui` vào bài **Lab Submission**. **Mỗi người đều phải nộp.**

---

## ✅ Checklist của bạn

- [ ] Tên và mã học viên trong TEAM.md
- [ ] Cột nháp Thành viên 2 trong file 01, mục 0
- [ ] `interview/MÃ-notes.md`
- [ ] `interview/MÃ-transcript.md`
- [ ] `interview/MÃ-recording-link.md` (đã mở thử bằng cửa sổ ẩn danh)
- [ ] Người được phỏng vấn đã đồng ý ghi âm
- [ ] Dòng của bạn ở README 4.1
- [ ] Reflection 3 câu ở README 5
- [ ] Cùng Huy viết README 4.2 và 4.3
- [ ] Đã push và đã nộp link
