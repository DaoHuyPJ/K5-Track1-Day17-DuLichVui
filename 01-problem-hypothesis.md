# Chặng 1 — Problem Hypothesis · Case 2: Săn vé tự động

> Mọi nội dung trong file này là **hypothesis**, chưa phải fact về user.
> Đây là bản hội tụ, soạn sau 15 phút mỗi người tự suy luận không dùng AI. Xem mục 6 (AI Support Log) trong [README.md](README.md).

## 0. Nháp cá nhân (15 phút đầu, không dùng AI)

> Mỗi người tự đi chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence, ghi ngắn gọn ý của mình. **Không sửa phần này sau khi đã xem bản hội tụ.**

| | Thành viên 1: Đào Quang Huy (2A202603642) | Thành viên 2: ……… |
|---|---|---|
| Capability trung tính | Giúp người muốn đi du lịch đặt được vé với giá hợp lý, vừa túi tiền, mà không bị mất chuyến đi trong lúc vẫn đang sắp xếp lịch trình | |
| Actor nghĩ tới đầu tiên | Sinh viên ít tiền, đi du lịch xa với nhóm bạn cũng là sinh viên. Một người đứng ra đặt vé, cả nhóm chia đều tiền. Không gặp vấn đề: người giàu hoặc đi cùng đại gia đình (có thể bao trọn chuyến đi) | |
| Job | Đầu mùa hè, nhóm bạn thân rủ nhau đi biển đảo trong khoảng 2 tuần nữa. Người đặt vé cố đặt được vé vào mùa cao điểm mà giá vẫn tốt. Cách làm hiện tại: hỏi ý kiến mọi người, tìm vé trên các sàn đặt vé hoặc qua mối vé, gửi lại vào nhóm để mọi người tham khảo. Nếu cả nhóm thấy hợp lịch và hợp tiền thì chốt | |
| Pain nghĩ là chính | Vướng nhất ở bước tìm vé, vì hai lý do: (a) có quá nhiều thông tin; (b) phụ thuộc vào việc bạn bè có đồng ý với lựa chọn đó không. Hậu quả: có thể không đi được, hoặc đi được nhưng giá cao hơn dự định | |
| Evidence muốn tìm | Tin (a): mở nhiều app so sánh giá, mất vài ngày tìm vé, có nguồn vé ngoài nhưng sợ bị lừa. Tin (b): cả nhóm sốt ruột cùng tìm mọi nguồn mình biết để kiếm nguồn tốt. Nghi ngờ hoặc bác bỏ: chỉ cần một app là đặt được ngay, mua ngay trong ngày không băn khoăn, không nhớ đã trả bao nhiêu tiền | |

### So sánh các nhánh
- Điểm cả nhóm giống nhau: ………
- Điểm khác nhau, giữ lại làm cách giải thích cạnh tranh: ………
- Ý của thành viên được đưa vào bản hội tụ bên dưới: ………

---

## 1. Solution: gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case 2. Đặt vé du lịch: Săn vé tự động

**Solution directive (nguyên văn):**
> Trong app đặt vé, người dùng chọn một chặng muốn đi, khoảng ngày có thể đi và mức giá mong muốn. AI theo dõi giá vé của chặng đó để: 1. Dự đoán khi nào giá có thể giảm. 2. Báo cho người dùng khi giá chạm mức đã đặt. 3. Tự giữ chỗ ở mức giá đó trong 15 phút. 4. Nhả chỗ nếu người dùng không thanh toán trong 15 phút.

**Phần đang mô tả giao diện, tên feature hoặc công nghệ:** "AI theo dõi", "dự đoán khi nào giá giảm", "báo khi giá chạm mức", "tự giữ chỗ 15 phút", "nhả chỗ".

**Capability trung tính:**
> Giúp người đã có ý định đi một chuyến **mua được vé ở mức giá họ chấp nhận được, vào lúc họ sẵn sàng quyết định**, mà không phải tự bỏ công theo dõi liên tục.

**Cách triển khai hiện tại có phải cách duy nhất không?** Không. Xem [02-solution-parking-lot.md](02-solution-parking-lot.md).

---

## 2. Change: chuỗi thay đổi được kỳ vọng

**Solution → User không phải tự canh giá → User biết đúng lúc giá đạt mức mong muốn → User chốt mua kịp trong lúc chỗ được giữ → Outcome: mua được vé rẻ hơn và đỡ tốn công hơn**

**Các thay đổi được kỳ vọng:**
1. **Hiểu biết:** user biết được giá hiện tại đã "đủ tốt" hay chưa, thay vì đoán.
2. **Hành vi:** user ngừng mở app kiểm tra nhiều lần. Họ đặt mức giá mong muốn rồi chờ thông báo. Khi được báo, họ thanh toán trong vòng 15 phút.
3. **Kết quả:** giá trung bình user trả thấp hơn, ít lần bị lỡ giá hoặc hết chỗ, ít thời gian canh giá hơn.

**Output và outcome:**
- Output do team tạo ra: dự đoán giá, thông báo, chỗ được giữ.
- Outcome team chỉ có thể tác động: user thanh toán kịp, tiết kiệm được tiền, thấy yên tâm.

**Nếu user không thay đổi hành vi thì sao?** Các trường hợp như vẫn tự kiểm tra giá, đặt mức giá không thực tế, hay không thanh toán kịp 15 phút vì phải hỏi người khác. Khi đó chỗ giữ bị nhả và **không tạo ra outcome nào**. Đây là mắt xích yếu nhất.

---

## 3. Actor: các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| **Người tự đặt vé máy bay cho chuyến đi cá nhân hoặc nhóm nhỏ, ngày đi khá linh hoạt** | Tìm vé, so sánh giá, cân nhắc lúc nào nên mua | Tốn thời gian kiểm tra giá, mua phải giá cao, tiếc khi thấy giá giảm sau khi đã mua | Tiết kiệm tiền và công sức |
| **Người "lo vé" cho cả nhóm hoặc gia đình** | Tìm vé, gửi lựa chọn cho mọi người, chờ phản hồi, thu tiền | Lỡ giá hoặc hết chỗ trong lúc chờ nhóm trả lời, phải ứng tiền trước | Giữ được lựa chọn trong lúc nhóm thống nhất |
| **Người đi cùng hoặc người được đặt hộ** (bạn bè, bố mẹ) | Cho ý kiến về ngày giờ, chuyển tiền lại | Trả lời chậm làm cả nhóm lỡ vé | Gián tiếp: có vé hợp lý |
| **Sinh viên về quê dịp lễ, Tết** (xe, tàu) | Canh ngày mở bán, đặt sớm | Pain có thể là **hết vé**, không phải giá | Có chỗ đi đúng ngày |
| **Hãng vận chuyển hoặc app đặt vé** | Bán vé, quản lý chỗ | Chỗ bị giữ rồi nhả gây thất thoát, khách bỏ app khi thấy giá cao | Tăng tỷ lệ chuyển đổi |
| **Người đi công tác, công ty trả tiền** *(nhóm đối chứng)* | Đặt theo lịch công việc | Có thể **không có pain về giá** | Ít |

**Người nhận feature có chắc là người sở hữu pain chính không?** Chưa chắc. Trong chuyến đi nhóm, người cài đặt theo dõi giá là người lo vé. Nhưng nguyên nhân khiến lỡ vé có thể là **những người khác trả lời chậm**.

**Actor nhóm chọn để điều tra trước:** Người **tự đặt vé** (ưu tiên vé máy bay) cho một chuyến đi cá nhân hoặc nhóm nhỏ trong 1 tháng gần đây, **gồm cả trường hợp họ là người lo vé cho nhóm**.

**Vì sao chọn nhánh này:**
- Đây là actor mà solution ngầm nhắm tới, nên kiểm tra họ trước sẽ chạm vào giả định rủi ro nhất.
- Họ khớp tiêu chí tuyển người phỏng vấn, và tìm được ngay trong lớp.
- Gộp thêm vai "người lo vé cho nhóm" giúp nhóm vẫn giữ được Pain B mà không phải chọn actor thứ hai quá sớm.
- Nhóm sinh viên đi xe, tàu dịp Tết bị **park lại**. Pain của họ nhiều khả năng là chỗ chứ không phải giá, và giá xe, tàu ở VN thường cố định.

---

## 4. Situation & Job

**Tình huống bắt đầu:** Đã có lý do đi một chuyến cụ thể (về quê, đi chơi với bạn, sự kiện), biết khoảng thời gian đi nhưng chưa chốt ngày giờ.
→ **User muốn:** có vé cho chuyến đó với mức giá thấy hợp lý, đúng khung giờ chấp nhận được.
→ **Hiện tại họ làm:** mở một hoặc vài app, website để xem giá, có thể quay lại xem nhiều lần, hỏi bạn hoặc người đi cùng, chụp màn hình gửi nhóm chat, rồi mua.
→ **Điểm bắt đầu vướng:** không biết giá hiện tại đã nên mua chưa, hoặc phải chờ người khác chốt trong lúc giá và chỗ có thể thay đổi.

**Mô tả Situation & Job:**
> Khi **đã biết mình sẽ đi một chuyến trong vài tuần tới nhưng chưa chốt ngày giờ**, người đặt vé đang cố **có được vé với giá và giờ chấp nhận được** bằng cách **xem giá trên một hoặc vài app nhiều lần, hỏi ý người đi cùng, rồi quyết định mua**.

**JTBD Hypothesis:**
> Khi tôi đã biết mình sẽ đi một chuyến nhưng chưa cần mua ngay, tôi muốn **biết lúc nào là lúc mua hợp lý và chốt được vé lúc đó**, để có thể **đi đúng kế hoạch mà không trả giá đắt hơn cần thiết hay mất công theo dõi**.

*(Kiểm tra: bỏ hẳn AI và feature ra khỏi bối cảnh thì job này vẫn tồn tại.)*

---

## 5. Pain: hai cách giải thích cạnh tranh

**Pain Hypothesis A: bất định về giá**
> Khi **đã có kế hoạch đi trong vài tuần tới, ngày đi khá linh hoạt**, người tự đặt vé máy bay gặp khó khăn trong việc **chọn đúng lúc mua với giá hợp lý** vì **giá thay đổi khó đoán và họ không có mốc để biết giá hiện tại là cao hay thấp**. Hậu quả là họ **kiểm tra giá nhiều lần, chần chừ, và đôi khi mua phải giá cao hơn hoặc tiếc vì giá giảm sau khi đã mua**.

**Pain Hypothesis B: cách giải thích cạnh tranh, nằm ở khâu chốt quyết định với người khác**
> Khi **đặt vé cho chuyến đi có người khác cùng đi hoặc phải hỏi ý người khác**, người lo vé gặp khó khăn trong việc **chốt mua đúng lúc thấy lựa chọn tốt** vì **phải chờ người khác xác nhận ngày giờ hoặc chuyển tiền**. Hậu quả là **giá tăng hoặc hết chỗ trong lúc chờ**, phải tìm lại từ đầu, chịu giá cao hơn, hoặc ứng tiền trước cho cả nhóm.

**Các cách giải thích khác cho cùng hành vi "xem giá nhiều lần"** (ghi lại để không bỏ sót):
- Họ xem nhiều lần vì **chưa chắc có đi hay không**, chứ không phải vì canh giá.
- Họ thấy việc xem giá **vui, không phiền**, nên không thật sự là pain.
- Với xe hoặc tàu, pain là **hết chỗ dịp cao điểm**, không liên quan tới giá.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:**
- A là giả định nền tảng mà toàn bộ solution dựa vào: chờ giá giảm thì có ích.
- Nếu A sai, các phần dự đoán giá và báo khi giá chạm mức mất giá trị.
- Phỏng vấn về lần đặt vé gần nhất sẽ tự nhiên lộ ra B, nếu B có thật. Nhóm vẫn cài sẵn câu hỏi đào sâu cho B và không loại B.

---

## 6. Evidence: xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Interviewee kể được lần đặt vé gần nhất với trình tự rõ: biết sẽ đi từ khi nào, mua lúc nào, khoảng cách giữa hai mốc từ vài ngày trở lên | Ngày đi cố định và mua ngay. Hoặc đặt sát ngày. Hoặc người khác (công ty, bố mẹ) đặt hộ |
| **Pain có ý nghĩa** | Nhớ chính xác giá đã trả. Kể lại cảm xúc tiếc hoặc lo khi thấy giá đổi. Từng hoãn mua để chờ giá. Chênh lệch giá đáng kể so với ngân sách | Không nhớ đã trả bao nhiêu. Nói "giá nào cũng được". Mua ngay lần đầu xem giá |
| **Workaround tồn tại** | Mở app kiểm tra ≥3 lần. Dùng nhiều app để so sánh. Bật thông báo giá. Theo dõi page hoặc group săn vé, chờ đợt sale. Chụp màn hình gửi nhóm chat | Không có hành động gì đặc biệt ngoài tìm vé rồi mua |
| **Consequence tồn tại** | Từng trả đắt hơn vì chờ. Lỡ chỗ. Phải đổi giờ hoặc ngày. Mất nhiều thời gian (đếm được số lần hoặc số ngày) | Không kể được hậu quả cụ thể nào. "Cũng bình thường" |
| **Pattern có lặp** | Kể được hơn một chuyến có cùng diễn biến. Đặt vé vài lần mỗi năm | Lần này là ngoại lệ. Hiếm khi đi xa |

**Điều gì cho thấy pain không đủ quan trọng:** họ chưa từng chủ động làm gì để xử lý (không thông báo giá, không so sánh giá, không chờ sale), và mô tả việc mua vé là "nhanh thôi".

**Dấu hiệu cho thấy nên chuyển sang B:** câu chuyện xoay quanh việc *chờ người khác* nhiều hơn chuyện *chờ giá*.

---

## Chốt Problem Hypothesis

**Problem Hypothesis nhóm mang sang Chặng 2:**
> Chúng tôi tin rằng **người tự đặt vé máy bay cho một chuyến đi đã lên kế hoạch trước vài tuần, ngày đi khá linh hoạt**, gặp khó khăn trong việc **chọn đúng lúc mua với giá hợp lý** vì **giá thay đổi khó đoán và họ không có mốc tham chiếu**. Vì vậy họ **phải kiểm tra giá nhiều lần, chần chừ**, và **có lúc trả cao hơn mức cần thiết hoặc lỡ mức giá đã thấy**. Lý do lỡ giá có thể là **phải chờ người đi cùng chốt** (giả thuyết B, vẫn đang theo dõi song song).

**Điều gì phải đúng để giả thuyết đứng vững:**
1. Có khoảng thời gian thật giữa lúc "biết sẽ đi" và lúc "mua vé", và trong khoảng đó user có theo dõi giá.
2. User nhận ra và quan tâm tới sự biến động giá, kể được chênh lệch hoặc cảm xúc cụ thể.
3. User đã bỏ công sức thật để xử lý (workaround), chứ không chỉ nói "muốn rẻ".

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Đa số interviewee mua ngay lần đầu xem giá, hoặc ngày đi cố định. Khi đó **bác bỏ A**.
- Câu chuyện chủ yếu là chờ người khác, hoặc hết chỗ. Khi đó **chuyển sang B**, hoặc sang pain về chỗ.
- Interviewee kiểm tra giá nhiều lần nhưng vì chưa chắc có đi. Khi đó **sửa barrier**: chuyển từ bất định giá sang bất định kế hoạch.
- Không ai nhớ đã trả bao nhiêu hay có hậu quả gì. Khi đó **pain không đủ mạnh**.

---

### ✅ Checkpoint 1
- [ ] Đi đủ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence
- [ ] Có hai cách giải thích cạnh tranh (A: bất định giá, B: chờ người khác chốt)
- [ ] Nói rõ điều gì làm giả thuyết được chọn sai
- [ ] Parking Lot có ≥5 hướng, trong đó có hướng không dùng AI
