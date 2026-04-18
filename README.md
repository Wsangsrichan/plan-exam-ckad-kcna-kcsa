# 📚 Plan Exam — CKAD + KCNA + KCSA

Study plans, notes, และ cheatsheets สำหรับ **Kubernetes certification 3 ใบ** จาก CNCF.

> "Preparation turns anxiety into confidence."

---

## 🎯 Certs covered

| Cert | Full name | Level | Format | Duration | Cost (USD) |
|------|-----------|-------|--------|----------|-----------|
| **KCNA** | Kubernetes and Cloud Native Associate | Entry | 60 MCQ | 90 min | $250 |
| **CKAD** | Certified Kubernetes Application Developer | Mid | Hands-on CLI | 120 min | $445 |
| **KCSA** | Kubernetes and Cloud Native Security Associate | Entry–Mid (security) | 60 MCQ | 90 min | $250 |

_ราคาและ format อ้างอิงจาก Linux Foundation — verify ที่ [cncf.io/training/certification](https://www.cncf.io/training/certification/) ก่อนสมัครสอบจริง_

## 🗺 Recommended path

```
Week 1-4      Week 5-10           Week 11-15
┌──────┐    ┌─────────┐       ┌──────┐
│ KCNA │ →  │  CKAD   │  →    │ KCSA │
└──────┘    └─────────┘       └──────┘
foundation   hands-on            security
(easy)       (core)              (advanced)
```

**เหตุผลที่แนะนำ order นี้**:
1. **KCNA first** — foundation conceptual, MCQ, รู้ว่าสนุกกับ K8s ไหมก่อนลงทุน hands-on
2. **CKAD next** — ใช้เวลาฝึก kubectl เยอะ สร้าง muscle memory
3. **KCSA last** — ต้องรู้ K8s คล่องก่อนจะเข้าใจ security layer

Total: **~15 สัปดาห์** (4 เดือน) @ 1-2 ชั่วโมง/วัน

## 📂 Repo structure

```
.
├── ckad/       # CKAD 6-week study plan + cheatsheet + practice YAMLs
├── kcna/       # KCNA 4-week study plan + 5 domain breakdowns
├── kcsa/       # KCSA 5-week study plan + 6 domain breakdowns
├── shared/     # kubectl essentials, YAML patterns, lab setup
└── templates/  # daily log + pomodoro tracker
```

## 🚀 เริ่มยังไง

1. อ่าน `shared/lab-setup.md` → setup **kind** หรือ **minikube** บนเครื่องตัวเอง
2. อ่าน `kcna/study-plan.md` → เริ่มสัปดาห์ 1
3. ใช้ `templates/daily-log.md` บันทึกทุกวัน (ง่าย ๆ 5 นาที)
4. เมื่อ KCNA ผ่าน → เปิด `ckad/` → `kcsa/`

## 📖 Core resources (shared across 3 certs)

- [Official K8s docs](https://kubernetes.io/docs/) — allowed during CKAD exam
- [KodeKloud](https://kodekloud.com/) — hands-on labs (เสียเงิน แต่คุ้ม)
- [killer.sh](https://killer.sh/) — free simulator (2 sessions with CKAD voucher)
- [CNCF TAG Security](https://github.com/cncf/tag-security) — KCSA reference

## ✅ Exam day tips

- Use `alias k=kubectl` และ `export do="--dry-run=client -o yaml"` ตั้งแต่วินาทีแรก
- Flag คำถามที่ไม่แน่ใจ → กลับมาทำทีหลัง
- Context switching: `kubectl config use-context <name>` — ก่อนทำข้อแต่ละข้อ
- PSI Bridge proctoring — clean desk, single monitor, camera always on

## 📝 License

MIT — ดู [LICENSE](./LICENSE)
