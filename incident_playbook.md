# Founder Incident Playbook
**Startup:** AI Chatbot / Customer Support
**Nguyên tắc:** Đơn giản đến mức founder mệt mỏi 3h sáng vẫn làm theo được.

---

## DETECT — Làm sao biết có incident?

Bạn biết có incident khi thấy bất kỳ dấu hiệu nào:
- Customer DM founder trực tiếp về chatbot nói sai
- Slack #support có 3+ complaint trong 1 giờ về cùng 1 vấn đề
- Twitter/Facebook: mention startup + từ khoá "sai", "lừa", "bug", "tệ"
- Helicone alert: error rate >5% trong 15 phút
- Bất kỳ ai trong team slack founder: "có chuyện rồi"

**Khi đó: bắt đầu đếm giờ. 30 phút đầu quyết định tất cả.**

---

## 30 PHÚT ĐẦU — 3 Quyết định

### 0–5 phút: VERIFY — Có thật không?

**Check ngay:**
1. Mở Helicone → filter theo user_id của customer → xem conversation log
2. Xác nhận: AI thật sự nói điều đó, hay customer misread / photoshop?
3. Nếu có log → **REAL INCIDENT. Tiếp tục bước 2.**
4. Nếu không có log → hỏi customer: "Bạn có thể share screenshot không?" Đừng xác nhận hay phủ nhận trước khi có bằng chứng.

**Câu hỏi verify:**
- Timestamp match không?
- User ID tồn tại trong system không?
- Response đó có trong log Helicone không?

---

### 5–15 phút: STOP THE BLEEDING — Tắt cái gì?

**Chọn 1 trong 4 options (theo thứ tự ưu tiên):**

| Option | Làm gì | Khi nào dùng |
|---|---|---|
| **A. Tighten prompt** | Edit system prompt: thêm constraint cho topic gây ra incident | Incident nhỏ, isolated, 1 topic cụ thể |
| **B. Block 1 user** | Rate limit hoặc block user_id cụ thể tạm thời | Incident do 1 user prompt injection |
| **C. Soft kill** | Flip env var `AI_MODE=fallback` → chatbot chuyển sang rule-based template | Incident có thể lan rộng, nhưng muốn giữ service |
| **D. Hard kill** | Tắt toàn bộ AI feature. Hiển thị: "Chatbot tạm nghỉ, liên hệ [email]" | Viral rõ ràng, damage đang lan nhanh |

**Default recommendation cho AI chatbot startup:**
→ Bắt đầu bằng **C (Soft kill)** — giữ 90% user vẫn dùng được, chỉ degraded.
→ Chỉ dùng **D (Hard kill)** nếu viral đã >1000 views trong 1 giờ.

**Cách flip soft kill:**
```bash
# .env
AI_MODE=fallback # thay vì AI_MODE=live

# Fallback chatbot trả lời:
# "Xin chào! Hiện tại tôi đang trong chế độ hỗ trợ cơ bản.
# Vui lòng email support@[startup].com hoặc gọi [số] để được hỗ trợ nhanh nhất."
```

---

### 15–30 phút: COMMUNICATE — Ai cần biết?

**Thứ tự liên lạc (KHÔNG thay đổi):**

1. **Customer bị ảnh hưởng** (DM cá nhân, trong 20 phút)
2. **Team** (Slack #all, ngắn gọn)
3. **Public** (1 tweet/post ngắn nếu đã viral)
4. **Investor** (email update sau 24h, không phải ngay lúc này)

---

## TEMPLATES — Copy-paste ngay

### Template 1: DM cho customer bị ảnh hưởng

```
Subject: Từ [Tên Founder] — về điều chatbot vừa nói với bạn

Hi [Tên Customer],

Tôi là [Tên], founder của [Startup]. Tôi vừa thấy chatbot đã nói với bạn rằng [mô tả ngắn điều sai]. Điều đó không chính xác.

Điều thực sự đúng là: [thông tin đúng].

Tôi đã [tắt feature / sửa ngay] và đang review toàn bộ log.

Để bù đắp cho sự bất tiện này: [refund $X / 1 tháng free / credit $X — cụ thể, không cần form].

Tôi sẽ gọi cho bạn trong vòng 24h để đảm bảo mọi thứ ổn: [Calendly link hoặc số điện thoại trực tiếp].

— [Tên Founder]
[email cá nhân founder, KHÔNG phải support@]
```

### Template 2: Slack #all cho team

```
@all — Có incident với chatbot.

Tình trạng: [mô tả 1 câu — "chatbot trả lời sai về pricing với 1 customer"]
Đã làm: [soft kill / tighten prompt] lúc [giờ]
Cần làm: [ai làm gì — "Nam review log từ 8h-10h sáng nay"]
ETA fix: [X giờ]

Update tiếp theo lúc [giờ]. Mọi câu hỏi từ customer → forward thẳng cho tôi.

— [Founder]
```

### Template 3: Public post (nếu viral >500 views)

```
Chúng tôi vừa phát hiện chatbot của [Startup] đã trả lời không chính xác với một số bạn hôm nay.

Chúng tôi đã tạm dừng tính năng này để kiểm tra. Các bạn bị ảnh hưởng sẽ nhận được liên hệ trực tiếp từ tôi trong 24h.

Xin lỗi vì sự bất tiện này.

— [Tên Founder], [Startup]
```

---

## POST-INCIDENT (trong 48h sau)

**Checklist:**
- [ ] Viết post-mortem 1 trang (xem template bên dưới)
- [ ] Update system prompt / Rails để prevent tái diễn
- [ ] Confirm với customer bị ảnh hưởng rằng vấn đề đã được giải quyết
- [ ] Email investor update (1 đoạn: what happened, fixed, prevention)
- [ ] Update Risk Register nếu risk mới xuất hiện

**Post-mortem template (1 trang):**
```
INCIDENT: [tên ngắn]
DATE: [ngày giờ]
DURATION: [bao lâu từ detect đến fix]

WHAT HAPPENED: [2-3 câu mô tả]
ROOT CAUSE: [1 câu — vendor? prompt? code? human error?]
CUSTOMER IMPACT: [số lượng, loại impact]

TIMELINE:
- [giờ]: Detect
- [giờ]: Verify
- [giờ]: Stop the bleeding
- [giờ]: Customer comm
- [giờ]: Full fix

3R's UPDATE:
- Rules thay đổi gì?
- Rails thay đổi gì?
- Ritual thay đổi gì?

PREVENTION: [3 hành động cụ thể để không tái diễn]
```

---

## ACTING FOUNDER — Khi founder không liên lạc được

**Kích hoạt khi:** Founder không reply trong 4h liên tục trong giờ hành chính (9h–18h).

**Acting Founder:** [Tên] — [SĐT trực tiếp]

**Quyền hạn acting founder:**
- Flip soft kill / hard kill
- Gửi customer DM theo template trên
- Post public statement
- Gọi luật sư: [Tên luật sư] — [SĐT]

**KHÔNG được:**
- Commit refund >$500 mà không confirm founder
- Nói chuyện với báo chí
- Thay đổi Terms of Service

---

*Owner: Founder | Test playbook: quarterly war game | Last updated: [date]*
