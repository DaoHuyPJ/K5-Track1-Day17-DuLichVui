# Lab ngày 17 · Case 2: Săn vé tự động

> Danh sách thành viên: xem [TEAM.md](TEAM.md).
> Kết quả buổi này **chưa phải validation**, vì nhóm mới thực hiện hai cuộc phỏng vấn.

**Các file trong repo**

| File | Nội dung |
|---|---|
| [TEAM.md](TEAM.md) | Tên nhóm, họ tên và mã học viên |
| [interview/](interview/) | Mỗi thành viên có `MãHọcViên-notes.md`, recording (hoặc `-recording-link.md`) và `-transcript.md` |

---

## 1. Case đã chọn

**Case 2: Đặt vé du lịch, Săn vé tự động.**

> Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: 1. Dự đoán khi nào giá có thể giảm. 2. Báo cho người dùng khi giá chạm mức đã đặt. 3. Tự giữ chỗ ở mức giá đó trong 15 phút. 4. Nhả chỗ nếu người dùng không thanh toán trong 15 phút.

---

## 2. Problem Hypothesis Brief

**Capability trung tính:** giúp người đã có ý định đi một chuyến mua được vé ở mức giá họ chấp nhận được, vào lúc họ sẵn sàng quyết định, mà không phải tự bỏ công theo dõi liên tục.

**Chuỗi thay đổi được kỳ vọng:** Solution → user không phải tự canh giá → user biết đúng lúc giá đạt mức mong muốn → user thanh toán kịp trong 15 phút giữ chỗ → Outcome: mua được vé rẻ hơn, đỡ tốn công hơn.
Mắt xích yếu nhất: nếu user phải hỏi người khác thì sẽ không kịp thanh toán trong 15 phút, chỗ bị nhả, và không có outcome nào.

**Actor điều tra trước:** người **tự đặt vé** (ưu tiên vé máy bay) cho một chuyến đi trong 1 tháng gần đây, **gồm cả người lo vé cho một nhóm bạn**, ví dụ nhóm sinh viên đi du lịch xa và chia đều tiền vé.

**JTBD Hypothesis:**
> Khi tôi đã biết mình sẽ đi một chuyến nhưng chưa cần mua ngay, tôi muốn biết lúc nào là lúc mua hợp lý và chốt được vé lúc đó, để đi đúng kế hoạch mà không trả giá đắt hơn cần thiết hay mất công theo dõi.

**Các cách giải thích cạnh tranh cho pain:**

| | Barrier | Nguồn |
|---|---|---|
| **A** | Bất định về giá: không biết giá hiện tại cao hay thấp nên phải canh nhiều lần | Giả định mà solution ngầm đặt ra |
| **B** | Chờ người khác chốt: phải chờ bạn bè xác nhận lịch hoặc tiền, trong lúc đó giá tăng hoặc hết chỗ | Bản hội tụ và nháp của thành viên 1 |
| **(a)** | Quá nhiều thông tin: nhiều app, nhiều nguồn, khó so sánh, mất vài ngày | Nháp của thành viên 1 |
| **(c)** | Sợ bị lừa khi mua từ nguồn ngoài như mối vé hay group | Nháp của thành viên 1 |
| khác | Chưa chắc có đi hay không; dịp cao điểm thì lo hết chỗ hơn lo giá | Bản hội tụ |

**Problem Hypothesis:**
> Chúng tôi tin rằng **người tự đặt vé cho một chuyến đi đã lên kế hoạch trước vài tuần** (kể cả khi đặt cho nhóm bạn) gặp khó khăn trong việc **chọn đúng lúc mua với giá hợp lý** vì **giá thay đổi khó đoán và họ không có mốc tham chiếu**. Vì vậy họ **kiểm tra giá nhiều lần, chần chừ**, và **có lúc trả cao hơn mức cần thiết hoặc lỡ mất mức giá đã thấy**. Cách giải thích cạnh tranh: họ chậm vì **phải chờ người đi cùng chốt (B)**, vì **quá nhiều nguồn để so sánh (a)**, hoặc vì **không tin nguồn vé (c)**.

**Giả thuyết bị bác bỏ hoặc phải sửa nếu:**
- Interviewee mua ngay lần đầu xem giá, chỉ dùng một app, không nhớ đã trả bao nhiêu. Khi đó A yếu.
- Câu chuyện xoay quanh việc chờ bạn bè nhiều hơn chờ giá. Khi đó chuyển sang B.
- Interviewee xem giá nhiều lần chỉ vì chưa chắc có đi. Khi đó barrier là bất định về kế hoạch, không phải về giá.

---

## 3. Conversation Guide

### 3.1 Big 3: ba điều quan trọng nhất cần học

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| 1 ⚠️ *câu "đáng sợ"* | Giữa lúc biết sẽ đi và lúc mua vé có **khoảng chờ thật** không, và trong khoảng đó họ có **theo dõi hoặc so sánh giá** không? | Khoảng cách từ vài ngày trở lên. Mở app hoặc web xem giá ≥3 lần. Dùng nhiều nguồn | Mua ngay lần đầu xem, hoặc ngày đi cố định và đặt sát ngày. Khi đó **toàn bộ tiền đề "chờ giá giảm" của solution đổ**, nhóm phải đổi hướng |
| 2 | Điều gì **thật sự làm chậm** việc chốt vé: giá (A), chờ bạn bè (B), quá nhiều nguồn (a), hay không tin nguồn (c)? | Lý do họ tự nêu khi chưa mua ngay. Ai tìm, ai quyết, ai trả. Nguồn nào đã xem rồi bỏ, và vì sao | Lý do chính không phải giá. Khi đó đổi barrier trong Problem Hypothesis |
| 3 | Họ đã **bỏ công gì** (workaround) và chịu **hậu quả gì cụ thể**? | Nhớ giá đã trả. Từng trả đắt hơn, lỡ chỗ, đổi giờ. Hỏi người quen, theo dõi group, mất nhiều ngày | Không có workaround, không kể được hậu quả, "cũng bình thường". Khi đó pain chỉ là bất tiện nhỏ |

### 3.2 Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **tự đặt vé xe, tàu hoặc máy bay cho một chuyến đi (cho mình hoặc cho cả nhóm)** trong vòng **30 ngày** gần đây.

**Recruitment check** (chỉ để tuyển đúng người, không tính là evidence):
> "Trong khoảng một tháng gần đây bạn có tự đặt vé xe, tàu hay máy bay cho chuyến đi nào không? Đi đâu, đặt khoảng hôm nào?"

Nếu được người khác đặt hộ thì ghi chú lại. Nếu không có chuyến nào thì báo giảng viên để đổi cặp.

### 3.3 Lời mở đầu

> "Mình đang làm bài lab, tìm hiểu cách mọi người lên kế hoạch và đặt vé cho một chuyến đi. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe lại chuyện thật của bạn. Mình xin phép ghi âm để xem lại và chép transcript cho bài học, không chia sẻ công khai. Bạn đồng ý không?"

*(Không nhắc AI, săn vé, theo dõi giá, giữ chỗ. Không nói "xin feedback về tính năng".)*

### 3.4 Story opener

> "Kể mình nghe về **lần gần nhất** bạn đặt vé cho một chuyến đi, từ lúc biết là sẽ đi cho tới lúc có vé trong tay?"

### 3.5 Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Có khoảng chờ và theo dõi giá không | "Bạn biết là sẽ đi từ lúc nào, và tới lúc nào thì mua vé? Trong khoảng đó bạn đã xem vé ở những đâu, khoảng mấy lần?" |
| 2. Điều gì làm chậm việc chốt | "Có lúc nào bạn thấy vé rồi mà chưa mua ngay không? Lúc đó chuyện gì đang xảy ra?" *(hỏi tiếp: "Ai đi cùng, ai quyết, ai trả tiền?", "Có chỗ nào bạn xem rồi bỏ qua không, vì sao?")* |
| 3. Workaround và hậu quả | "Cuối cùng bạn trả bao nhiêu? So với lúc xem lần đầu thì sao? Có chuyện gì không như ý không?" |

### 3.6 Probe bank (chỉ dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"
- *(Riêng case này)* "Lúc gửi vé vào nhóm thì mọi người trả lời sau bao lâu? Trong lúc chờ thì giá hoặc chỗ thế nào?"
- *(Riêng case này)* "Bạn có thể mở app cho mình xem lại lịch sử đặt vé không?"

### 3.7 Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen ("ý hay đấy", "bạn làm app à?") | **Deflect** | "Cảm ơn bạn! Mình quay lại chuyến đi đó nhé, sau khi gửi vé vào nhóm thì sao?" |
| Câu chung chung hoặc lời hứa tương lai ("thường thì mình…", "chắc mình sẽ…") | **Anchor** | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request ("giá mà có app báo giá rẻ") | **Dig** | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý chuyện đó ra sao?" |

### 3.8 Tự rà soát và phân công

| Kiểm tra | ✔ |
|---|---|
| Không câu nào làm lộ solution (AI, săn vé, báo giá, giữ chỗ) | ☐ |
| Không câu nào hỏi ý kiến hoặc dự đoán tương lai | ☐ |
| Story opener đã neo vào "lần gần nhất" | ☐ |
| Ba câu hỏi chính nối với Big 3 | ☐ |
| Có câu có thể làm giả thuyết yếu đi (Big 3 #1: mua ngay, không có khoảng chờ) | ☐ |
| Interviewee đã đáp ứng tiêu chí tuyển | ☐ |
| Mỗi thành viên đã biết mình sẽ phỏng vấn ai | ☐ |

**Phân công:** mỗi thành viên ghép cặp với một học viên ngoài nhóm trong giờ lab, đổi vai, mỗi lượt 15 phút. Mỗi người ghi lại lượt mình làm interviewer vào `interview/MãHọcViên-notes.md`.

---

## 4. Insight Summary

> Cột "nói hoặc làm" ghi nguyên văn điều đã xảy ra. Cột "hiểu" là suy đoán của nhóm.

### 4.1 Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết: ủng hộ / bác bỏ / chưa rõ |
|---|---|---|---|
| Đào Quang Huy (2A202603642) | Lý do chốt vé: "nhà xe phải còn chỗ để cho mình đặt và nó phù hợp với cái giá tiền mà mà mọi người đã ta ghé lúc đầu" [03:13]. Điều không như ý: "Nhà xe nhận quá nhiều khách … trong đi xe thì hơi bị nhồi nhét" [03:34], "Hầu như chuyến xe chuyến xe nào cũng có phát sinh một vài cái vấn đề như vậy" [03:52] | Vào mùa du lịch cao điểm, việc có chỗ chắc chắn là quan trọng. Tình trạng nhồi nhét hay thiếu chỗ có thể là do không giữ được chỗ ngay từ đầu | **A (giá): bác bỏ một phần**, vì nhóm có mức giá định sẵn. **Pain về chỗ: chưa rõ**, vì P1 không kể lần nào bị hết chỗ, còn chuyện nhồi nhét có thể do nhà xe chứ không phải do đặt muộn |
| Vũ Văn Chủ (2A202603873) | P2 nói thời gian từ lúc nghĩ đến chuyến đi đến khi đặt vé là “khoảng 2 ngày” [01:48], và xem vé “Chắc là 2-3 lần” [02:48]. | P2 xem vé nhiều lần và có khoảng chờ; việc đi cùng bạn cũng ảnh hưởng đến quyết định đặt vé. | **A (giá): chưa rõ** nguyên nhân xem lại. **B (chờ người đi cùng): ủng hộ một phần**, vì P2 chưa đặt khi chưa biết bạn có đi cùng được không [03:20]. |

### 4.2 Đối chiếu với giả thuyết

- **Tình huống, hành vi hay workaround nào lặp lại ở cả 2 người?** Chưa đối chiếu: cần kiểm tra transcript P2.
- **Giả thuyết nào có bằng chứng ủng hộ? Cái nào bị bác bỏ hoặc không ai nhắc tới?** (A, B, (a), (c), "chưa chắc có đi")
  Với P1, có khoảng chờ và xem giá nhiều lần, nhưng chưa rõ lý do xem lại có phải để chờ giá giảm (A). P1 gửi lựa chọn cho nhóm thống nhất, nhưng chưa rõ việc chờ nhóm có làm chậm hay gây thiệt hại (B). Việc tìm và so sánh nhiều lựa chọn chưa đủ chứng minh nhiều nguồn là khó khăn (a). P1 chưa nhắc tới lo bị lừa (c) hay chưa chắc có đi; chưa thể kết luận về P2.
- **Điều gì bất ngờ, nằm ngoài giả thuyết ban đầu?** P1 kể chuyến xe bị nhồi nhét [03:34]; đây là vấn đề chất lượng chuyến đi, chưa có bằng chứng liên hệ với việc đặt vé muộn.
- **Điều gì vẫn chỉ là giả định, cần hỏi thêm hoặc thử ở ngày 19?** Chưa rõ tại sao P1 xem giá nhiều lần, việc chờ nhóm kéo dài bao lâu, giá đã trả hoặc thay đổi ra sao; cần kiểm tra thêm transcript P2 trước khi kết luận hoặc thử giả thuyết.

### 4.3 Insight

*Nhận định sơ bộ từ P1; sẽ cập nhật sau khi kiểm tra và đối chiếu P2.*

1. P1 có khoảng chờ trước khi mua và cho biết đã xem giá nhiều lần; động cơ xem lại chưa rõ. — Bằng chứng: "chắc rơi khoảng độ tầm 3 ngày" [00:41]; "tầm 3 đến 4 lần gì đấy" [01:57].
2. Quyết định chọn vé có bước trao đổi với cả nhóm; chưa rõ bước này có gây chậm hay thiệt hại không. — Bằng chứng: "Mình tìm vé sau đó sẽ gửi cho các bạn để thống nhất" [02:15].
3. Điều không như ý P1 kể là tình trạng trên chuyến xe, khác với giả thuyết về giá. — Bằng chứng: "Nhà xe nhận quá nhiều khách chẳng hạn thì có thể dẫn đến là trong đi xe thì hơi bị nhồi nhét" [03:34].

**Giả thuyết của nhóm: chưa đủ bằng chứng.** P1 có chờ và xem giá nhiều lần, nhưng chưa xác định được nguyên nhân, chi phí hay hậu quả liên quan đến giá; cần kiểm tra và đối chiếu dữ liệu P2.

**Ẩn số còn lại:** Lý do P1 xem lại giá, tác động cụ thể của việc chờ nhóm và trải nghiệm của P2; cần kiểm tra thêm việc khó khăn nào thực sự ảnh hưởng tới quyết định mua vé.

---

## 5. Reflection

> Mỗi người tự viết phần của mình.

### Đào Quang Huy · 2A202603642

1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?
   Sau buổi phỏng vấn tôi biết được là giá cả không phải vấn đề quá lớn, chất lượng nhà xe mới là chuyện P1 khó chịu (vì nhồi nhét khách), và tôi cũng suýt nữa hiểu nhầm theo hướng "giữ chỗ".
2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?
   Câu hiệu quả nhất là "Thế có gì không như ý không ạ?" [03:30], vì nhờ câu này mà tôi nghe được câu trả lời: "Nhà xe nhận quá nhiều khách chẳng hạn thì có thể dẫn đến là trong đi xe thì hơi bị nhồi nhét." Tôi đã bỏ lỡ tín hiệu ở [03:03], khi P1 trả lời "Ừ có đấy" (có thay đổi ý định trong lúc chờ) mà tôi không hỏi tiếp.
3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?
   Ở [03:03] tôi sẽ hỏi tiếp: thay đổi gì, vì sao.

### Vũ Văn Chủ · 2A202603873

1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?
Sau buổi phỏng vấn tôi thấy giá cả không phải là tất cả , đôi khi lợi thế của phần mềm cũng là 1 sự tiện lợi nao đó mà phần mềm mang lại . 
2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?
Bạn đã trải qua trường hợp nào như vậy rồi ? Nếu như vậy thì bạn có thể kể thêm đôi chút được không ? 
3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?
Tôi sx hỏi chi tiết về hậu quả của vấn đề đó . 



## 6. AI Support Log

**Công cụ:** Claude (Anthropic) qua Claude Code — Đào Quang Huy; Codex (OpenAI) — Vũ Văn Chủ.
**Nguyên tắc:** Nội dung phỏng vấn dựa trên lời người tham gia. AI hỗ trợ chuẩn bị, chuyển giọng nói thành chữ và sắp xếp ghi chép; thành viên kiểm tra transcript và tự viết Reflection.

| Chặng | AI đã giúp gì | Phần thành viên tự làm | Điểm AI sai hoặc hời hợt, và nhóm đã sửa thế nào |
|---|---|---|---|
| Chọn case | Phân tích ưu nhược điểm của 6 case | Nhóm tự chốt Case 2 | AI gợi ý Case 1. Nhóm không theo |
| 1 · Nháp cá nhân | Chỉ hỏi gợi mở, không đưa đáp án; ghép câu Capability từ ý của thành viên | **Đào Quang Huy:** actor là nhóm sinh viên đi du lịch xa, một người đặt, cả nhóm chia tiền; job là đặt vé mùa cao điểm mà giá vẫn tốt; tự đưa ra barrier (a) quá nhiều thông tin, (b) chờ bạn bè, (c) sợ bị lừa; tự viết lại dấu hiệu bác bỏ. **Vũ Văn Chủ:** chưa có thông tin về nháp cá nhân; ở phần phỏng vấn, tham khảo hội thoại mẫu rồi tự hỏi và ghi âm P2 về trải nghiệm đặt vé thực tế | Câu Capability đầu tiên của thành viên còn kể lại solution. AI chỉ ra lỗi, thành viên tự viết lại. Dòng "bác bỏ" ban đầu là gợi ý của AI, thành viên đã viết lại bằng lời của mình |
| 1 · Bản hội tụ | Soạn chuỗi Solution → Evidence, bảng actor, Pain A/B, Evidence Map | Đối chiếu với nháp cá nhân | Bản của AI tập trung vào người tự đặt vé máy bay và chỉ có A/B. AI **bỏ sót** barrier (a) và (c) mà nháp của thành viên tìm ra. Nhóm đã đưa (a), (c) vào Brief (mục 2) và Big 3 #2 |
| 1 · Parking Lot | Đề xuất 7 hướng, trong đó 5 hướng không dùng AI | Kiểm tra và xác nhận lại các hướng | Chưa ghi nhận điểm đã sửa |
| 2 · Conversation Guide | Soạn câu hỏi, rút gọn thành kịch bản nói; Codex tạo hội thoại mẫu để Vũ Văn Chủ tham khảo | Chọn Big 3; Vũ Văn Chủ học theo hội thoại mẫu và tự thực hiện cuộc phỏng vấn | Bản đầu của AI dài 15 câu và **không theo mẫu Chặng 2** (thiếu Big 3, recruitment check, 3 phản xạ). Đã viết lại theo mẫu ở mục 3. Hội thoại mẫu chỉ dùng để tham khảo; P2 kể trải nghiệm thực tế |
| 3 · Phỏng vấn | Cung cấp file mẫu. Từ transcript của Huy: xếp trích dẫn nguyên văn (kèm mốc thời gian) vào các ô Interview Record, gợi ý nháp bảng đối chiếu Big 3. Với P2, Codex dùng faster-whisper tạo bản chép ban đầu và hỗ trợ soạn notes | Các thành viên tự phỏng vấn và ghi âm; Huy kiểm tra bảng đối chiếu, Practice Note; Vũ Văn Chủ chỉnh sửa transcript P2 | AI không sửa lời P1; lỗi nhận dạng giữ nguyên trong transcript. Bản chép tự động P2 có lỗi nhận dạng, cần đối chiếu với bản ghi |
| 4 · Insight, Reflection | Hỗ trợ sắp xếp ghi chép và đối chiếu insight từ transcript | Reflection **100% mỗi người tự viết** | Không dùng hội thoại mẫu làm lời trích của người tham gia; dựa vào bản ghi và transcript |
