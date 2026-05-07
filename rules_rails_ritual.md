# AI Safety — Rules / Rails / Ritual
**Startup:** AI Chatbot / Customer Support
**Version:** 1.0 | Founder-written | Update via this file (no quarterly review)

---

## R1 — RULES (1 trang, founder viết)

> Đọc xong trong 2 phút. Vi phạm → founder talk 1-1. Lần 2 → let go.

### KHÔNG được làm
- **KHÔNG** paste customer conversation logs / PII (tên, email, SĐT, CCCD) vào ChatGPT public, Claude.ai free, Gemini cá nhân
- **KHÔNG** paste source code chatbot hoặc system prompt vào bất kỳ LLM public nào
- **KHÔNG** hardcode API keys (OpenAI, Anthropic, vendor bất kỳ) vào source code hoặc chat
- **KHÔNG** deploy prompt thay đổi lên production mà không có 1 người review
- **KHÔNG** để chatbot trả lời về pricing, refund policy, SLA — chỉ escalate sang human agent

### ĐƯỢC phép dùng (đã setup sẵn)
- **OpenAI Enterprise** (data không dùng để train) — $30/user/tháng — liên hệ founder để cấp account
- **Claude for Work** (Anthropic Teams) — $25/user/tháng — dùng cho drafting, review
- **Cursor + GitHub Copilot** trong IDE — đã cấu hình `.gitignore` đúng
- **Helicone** (log toàn bộ prompt/response) — đã tích hợp sẵn vào stack

### Hậu quả vi phạm
1. Vi phạm lần 1 → Founder talk 1-1 trong 24h. Document vào Notion.
2. Vi phạm lần 2 → Let go. Không exception.

### Update mechanism
- File này là source of truth: `notion.so/[workspace]/ai-safety-rules`
- Founder update khi vendor thay đổi hoặc sau mỗi incident
- Mọi thay đổi → thông báo qua Slack #all trong 24h

---

## R2 — RAILS (Stack $0–500/tháng)

| Mục tiêu | Tool | Cost | Status |
|---|---|---|---|
| Chặn paste data vào public LLM | NextDNS — block `chat.openai.com`, `gemini.google.com` cho non-Enterprise accounts | $20/tháng | Setup tuần 1 |
| LLM nội bộ (data không train) | OpenAI Enterprise hoặc Claude for Work | $25–30/user | Cần mua |
| Chặn API key vào git | `git-secrets` (OSS) + pre-commit hook | $0 | Setup tuần 1 |
| Log toàn bộ LLM calls | Helicone free tier (100K req/tháng) | $0–50/tháng | Tích hợp vào API layer |
| Audit trail nhân viên dùng tool gì | Google Workspace audit log + Notion activity log | $0 (đã có) | Review mỗi Friday |
| Fallback khi AI down | Rule-based fallback chatbot (template cứng) | $0 (code sẵn) | Build trong sprint 1 |
| Block sensitive topics | System prompt guardrails: "If user asks about refund/pricing → escalate to human" | $0 | Trong system prompt |

**Tổng Rails cost: ~$70–150/tháng** (well under $500 budget)

---

## R3 — RITUAL (Hành vi founder & team)

### Ritual hàng tuần

| Ritual | Mô tả | Khi nào | Owner |
|---|---|---|---|
| **Friday 30' Risk Review** | Founder + tech lead review Helicone logs: hallucination nào? Complaint nào? Vendor đổi gì tuần này? | Mỗi thứ Sáu, 4:30 PM | Founder |
| **Customer Friday Call** | Founder gọi 1 customer/tuần, hỏi thẳng: *"Chatbot có trả lời sai điều gì không? Bạn có bao giờ bị chatbot mislead không?"* | Mỗi thứ Sáu, 2 PM | Founder |

**Question founder hỏi customer mỗi tuần:**
> *"Tuần này bạn có lúc nào cảm thấy chatbot trả lời không đúng hoặc khiến bạn làm gì sai không?"*

### Ritual theo sự kiện

| Trigger | Ritual | Thời gian |
|---|---|---|
| Hire mới | Day 1: Founder show file này + kể 15' về Air Canada case. Day 7: Review prompts cùng nhau | Per hire |
| Trước launch feature mới | 2 người review system prompt + test 10 edge cases (pricing? refund? out-of-scope?) | 30 phút, per feature |
| Quarterly | War game: *"AI vừa bịa chính sách, 500K views viral"* — simulate response | Q1/Q2/Q3/Q4 |
| Sau mỗi incident | Post-mortem 1 trang: What happened → Root cause → 3R's update | Trong 48h sau incident |

---

*Last updated: [date] | Owner: Founder | Next review: sau incident hoặc vendor change*
