# Risk Register v1 — Manual Draft
**Startup:** AI Chatbot / Customer Support
**Burn rate:** $15K/tháng | **1 tháng runway = $15K**
**Formula:** If [cause] → Then [event] → Leading to [tháng runway mất]

---

## RISK 1 — Chatbot Hallucinated Policy (Customer-facing)
*Type: Customer-facing AI risk — "Air Canada pattern"*

**If** chatbot bịa hoặc hiểu sai policy (pricing, refund, SLA, feature availability) khi trả lời customer,
**Then** 5–20 customer thực hiện hành động dựa trên thông tin sai (yêu cầu refund, escalate, kiện),
**Leading to** legal fee $5K + refund $3K + 2 tuần founder xử lý = **~0.5 tháng runway**

Nếu viral (50+ customer): legal fee $20K + MRR churn 30% = **~2 tháng runway**

| | Score |
|---|---|
| Likelihood | **4/5** — LLM hallucination là tính chất cố hữu, xảy ra thường xuyên |
| Impact | **4/5** — 2 tháng runway nếu viral |
| **Score** | **16 — KILL ZONE** |

**Mitigation:**
1. System prompt cứng: "Với mọi câu hỏi về pricing, refund, SLA — trả lời: 'Để đảm bảo thông tin chính xác, tôi sẽ kết nối bạn với team hỗ trợ.' KHÔNG tự trả lời."
2. Thêm disclaimer cuối mỗi response: "Thông tin này mang tính tham khảo. Vui lòng xác nhận với team trước khi thực hiện."
3. Weekly Helicone log review: flag mọi response có keyword pricing/refund/cancel/policy

---

## RISK 2 — OpenAI API Change (Vendor risk)
*Type: Vendor risk — "Replika pattern"*

**If** OpenAI thay đổi ToS (cấm use case cụ thể), tăng giá đột ngột >50%, hoặc rate limit tăng mạnh vào peak hours,
**Then** chatbot bị downtime hoặc buộc phải rebuild prompt/architecture trong 2–4 tuần,
**Leading to** dev cost 2 tuần ($4K) + customer churn 20% trong downtime = **~0.5–1 tháng runway**

Nếu cần rebuild hoàn toàn (đổi vendor): 4–8 tuần, churn 40% = **~3 tháng runway**

| | Score |
|---|---|
| Likelihood | **3/5** — OpenAI đã thay đổi pricing/ToS nhiều lần (2022–2024) |
| Impact | **4/5** — 3 tháng runway nếu phải rebuild |
| **Score** | **12 — Watch** |

**Mitigation:**
1. Đọc kỹ OpenAI ToS + subscribe OpenAI changelog. Calendar reminder mỗi tháng.
2. Build abstraction layer: `llm_client.py` — swap provider bằng 1 config change, không phải rewrite
3. Test Anthropic Claude API parallel ngay bây giờ — có sẵn Plan B trong 1 tuần nếu cần switch

---

## RISK 3 — Founder Bandwidth Collapse (Founder-bandwidth risk)

**If** founder ốm/unavailable 3+ ngày, hoặc founder bị overwhelmed bởi fundraising trong critical sprint,
**Then** critical bug trong chatbot production không được fix, customer complaint không có response, vendor issue không escalate kịp,
**Leading to** 15–25% customer churn trong 1 tuần + trust damage = **~1 tháng runway**

| | Score |
|---|---|
| Likelihood | **3/5** — Xảy ra với mọi seed-stage founder, đặc biệt khi dual-role |
| Impact | **3/5** — 1 tháng runway |
| **Score** | **9 — Mitigate** |

**Mitigation:**
1. Chỉ định 1 "acting founder" (tech lead hoặc co-founder) — có quyền: tắt AI feature, gửi customer comm, gọi luật sư. Document rõ trong Notion.
2. Runbook 1 trang: "Nếu founder không liên lạc được trong 4h trong giờ hành chính → acting founder activate."
3. Incident playbook (xem file incident_playbook.md) phải đơn giản đến mức bất kỳ ai trong team cũng làm được.

---

## 2×2 Risk Matrix

```
HIGH IMPACT (>2 tháng)
 |
 RISK1 | (KILL ZONE)
 [16] |
 | RISK2
 | [12]
--------|---------------------------
 | RISK3
 | [9]
 |
LOW IMPACT (<1 tháng)
 LOW LIKELIHOOD HIGH LIKELIHOOD
```

**KILL ZONE (Score ≥ 15):** RISK 1 — Hallucinated Policy → Mitigate ngay tuần này
**Watch (Score 10–14):** RISK 2 — OpenAI Vendor Change → Plan B trong 2 tuần
**Mitigate (Score <10):** RISK 3 — Founder Bandwidth → Runbook trong tuần này

---

*v1 — Manual draft. Xem risk_register_v2.md cho AI-augmented version (10+ risks)*
