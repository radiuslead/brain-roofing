# Brain: Roofing — AI Skills for Roofing Contractors

**The AI brain your roofing operation needs. Storm season ready.**

8 skills built specifically for residential roofing contractors —
from the first storm lead to the final Google review. Every skill
knows roofing: insurance claims, adjuster dynamics, objection patterns,
contract language, and the urgency that drives this business.

---

## Install

```bash
# Add the marketplace (one time)
/plugin marketplace add agentbrains/brain-roofing

# Install all 8 skills
/plugin install brain-roofing

# Or install a single skill
/plugin install storm-lead-intake@brain-roofing
```

---

## What's Inside

| Skill | What it does |
|-------|-------------|
| `storm-lead-intake` | Inbound inquiry → scored lead record (🔴 HOT / 🟡 WARM / 🟢 NURTURE) with next action |
| `estimate-appointment-booker` | Book inspections → SMS/email confirmation, reminders, reschedule, no-show messages |
| `insurance-claim-assistant` | Guide homeowners through claims → pre-adjuster coaching, scope review, supplement checklist, denial response |
| `objection-handler` | Any objection → root cause + word-for-word response script + follow-up move |
| `follow-up-sequence` | Lead went cold → multi-touch sequences for post-inspection, post-estimate, re-engagement, storm triggers |
| `contract-drafter` | Job details → complete roofing contract (insurance, cash, financed) + change orders |
| `review-requester` | Job complete → review ask, referral sequence, neighbor door knock script, review responses |
| `job-recap-writer` | Job data → completion record, weekly production report, certificate of completion |

---

## Example: Storm Lead Intake

```
"Guy called about hail damage, lives at 4521 Maple Dr Houston TX 77084,
has State Farm, name is Robert Torres, 713-555-0192"
```

Claude outputs a full intake record with:
- Complete contact and property info
- Damage and insurance status
- 🔴 HOT score with reason (storm + insurance + Texas ZIP)
- Recommended action: "Call back within 2 hours — high competition in storm zone"

---

## Example: Objection Handler

```
"Homeowner says the other company quoted $2,000 less"
```

Claude outputs:
- Root concern (price comparison without quality context)
- Word-for-word response covering license, warranty, materials, permits
- Follow-up move (offer spec sheet side-by-side comparison)

---

## Example: Insurance Claim Assistant

```
"Insurance sent a scope — missing drip edge and O&P"
```

Claude outputs:
- Full scope review checklist with those items flagged
- Language to submit the supplement
- Estimated supplement value impact

---

## Who This Is For

- Residential roofing contractors (1–20 crews)
- Storm chasers and seasonal operators
- Sales reps who need scripts, not guesswork
- Office staff managing leads and appointments
- Owner-operators doing everything themselves

---

## Pricing & Access

| Option | Price | What you get |
|--------|-------|-------------|
| Brain pack (self-install) | $497 one-time | All 8 skills, GitHub access, install yourself |
| DFY Setup | $1,500 one-time | We install + configure for your operation, 30-day support |
| Subscription | $99/month | Hosted + updated monthly, 3 seats |

**Get access → [partnerships@radiuslead.com](mailto:partnerships@radiuslead.com)**

---

## Requirements

- [Claude Code](https://code.claude.com) — $20/month (Claude Pro)
- Windows or Mac
- No coding experience required

---

## Built by AgentBrains

**GitHub:** [agentbrains](https://github.com/agentbrains)
**Contact:** partnerships@radiuslead.com
**Updates:** Monthly — rate benchmarks, compliance rules, and seasonal triggers refreshed

---

## License

MIT — use freely, attribution appreciated.
