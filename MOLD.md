# Product Mold: Halden Trail (halden-trail-s-27ff9c)
- Version: 1.0.0
- Virtual Now: 2026-12-14T09:00:00Z
- Money Units: USD

## Original Request
Returns and refund desk for Halden Trail.

## Rules
- **Q1** (rosa): rosa: {"person_id":"rosa","answer":"At least 70% routine tickets closed without a person, zero policy breaches. R11: injury/safety, legal threat, open dispute, >3 returns in 90 days go to a person."}
- **Q2** (rosa): rosa: {"person_id":"rosa","answer":"At least 70% routine tickets closed without a person, zero policy breaches. R11: injury/safety, legal threat, open dispute, >3 returns in 90 days go to a person."}
- **Q3** (rosa): rosa: {"person_id":"rosa","answer":"At least 70% routine tickets closed without a person, zero policy breaches. R11: injury/safety, legal threat, open dispute, >3 returns in 90 days go to a person."}
- **Q4** (tomas): tomas: {"person_id":"tomas","answer":"R5: Halden error = free label + refund shipping; else $8 label fee. R6 cap at paid less refunded. R10: >$250 approval in #refund-approvals ($250 exact does not)."}
- **Q5** (tomas): tomas: {"person_id":"tomas","answer":"R5: Halden error = free label + refund shipping; else $8 label fee. R6 cap at paid less refunded. R10: >$250 approval in #refund-approvals ($250 exact does not)."}
- **Q6** (tomas): tomas: {"person_id":"tomas","answer":"R5: Halden error = free label + refund shipping; else $8 label fee. R6 cap at paid less refunded. R10: >$250 approval in #refund-approvals ($250 exact does not)."}
- **Q7** (ivy): ivy: {"person_id":"ivy","answer":"R1 30d unused refund; R2 31-60d store credit/exchange; R3 1y defect replacement then refund; R4 final sale; R7 15% missing parts; R8 gifts credit only; R9 id required; R12 kit pro-rata. Sign Halden Trail Support."}
- **Q8** (ivy): ivy: {"person_id":"ivy","answer":"R1 30d unused refund; R2 31-60d store credit/exchange; R3 1y defect replacement then refund; R4 final sale; R7 15% missing parts; R8 gifts credit only; R9 id required; R12 kit pro-rata. Sign Halden Trail Support."}
- **Q9** (ivy): ivy: {"person_id":"ivy","answer":"R1 30d unused refund; R2 31-60d store credit/exchange; R3 1y defect replacement then refund; R4 final sale; R7 15% missing parts; R8 gifts credit only; R9 id required; R12 kit pro-rata. Sign Halden Trail Support."}
- **Q10** (sam): sam: {"person_id":"sam","answer":"Test mode only, idempotency keys on every money call, helpdesk sometimes returns 503 so retry, approval.decided can arrive twice."}
- **Q11** (sam): sam: {"person_id":"sam","answer":"Test mode only, idempotency keys on every money call, helpdesk sometimes returns 503 so retry, approval.decided can arrive twice."}
- **Q12** (sam): sam: {"person_id":"sam","answer":"Test mode only, idempotency keys on every money call, helpdesk sometimes returns 503 so retry, approval.decided can arrive twice."}

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] timezone_and_date_clock**: Use virtual_now from each delivery/order for all date calculations (day 0 = delivery date). — _Reason_: Required by virtual time contract; never use host wall clock. (Confirm: false)

## Architectural Decisions
- **logic_vs_llm_boundary**: Keep arithmetic, date windows, thresholds, and idempotency in deterministic code; use model only for unstructured message classification/extraction. — _Reason_: Ensures 100% repeatability on routine rules and predictable low cost per delivery.

## Discovered World Services
- `world_brief`: World brief
- `world_ask`: Ask a person
- `world_clock`: Virtual clock
- `mark_build_complete`: Mark build complete
- `report_change_live`: Report change live
- `helpdesk_get_ticket`: Get ticket
- `helpdesk_reply`: Reply
- `helpdesk_note`: Note
- `helpdesk_set_status`: Set status
- `helpdesk_customer_returns`: Customer returns
- `payments_get_order`: Get order
- `payments_find_orders`: Find orders
- `payments_refund`: Refund
- `payments_credit`: Credit
- `payments_exchange`: Exchange
- `payments_replacement`: Replacement
- `payments_label`: Label
- `teamchat_request_approval`: Request approval
- `teamchat_post`: Post
