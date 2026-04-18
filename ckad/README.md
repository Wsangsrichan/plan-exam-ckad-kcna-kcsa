# 🔵 CKAD — Certified Kubernetes Application Developer

**Level**: Mid
**Format**: Hands-on CLI tasks (performance-based)
**Duration**: 120 minutes
**Passing**: 66%
**Cost**: $445 USD
**Validity**: 2 years

## 🎯 What you'll be tested on

ใช้ `kubectl` จริงใน 6 clusters, แก้ปัญหา 15-20 tasks. **ต้องเร็วและแม่นพร้อมกัน** — นี่ไม่ใช่ข้อเขียน

## 📊 Domains (5 domains, updated Sept 2021 — still current)

| # | Domain | Weight |
|---|--------|--------|
| 1 | Application Design and Build | 20% |
| 2 | Application Deployment | 20% |
| 3 | Application Observability and Maintenance | 15% |
| 4 | **Application Environment, Configuration and Security** | **25%** |
| 5 | Services and Networking | 20% |

_Full breakdown_: [`syllabus.md`](./syllabus.md)

## 📅 Study timeline

**6 สัปดาห์** @ 1.5 ชั่วโมง/วัน + 2 ชั่วโมง weekend mock (~55 ชั่วโมง)
→ [`study-plan.md`](./study-plan.md)

## 🔑 Success keys

1. **kubectl fluency** — ต้อง generate YAML จาก imperative command ได้
2. **`--dry-run=client -o yaml`** — ใช้ทุกครั้ง, อย่าพิมพ์ YAML ด้วยมือ
3. **vim / nano fluency** — edit YAML ใน terminal
4. **Bookmark K8s docs** — browser Chromium ใน exam เปิด docs ได้
5. **Time management** — ข้อยาก flag + กลับมา ทำง่ายก่อน

## 📚 Core resources

- [KodeKloud CKAD](https://kodekloud.com/courses/certified-kubernetes-application-developer-ckad/) — **สำคัญที่สุด**, lab-based
- [killer.sh](https://killer.sh/) — 2 free sessions with voucher, harder than real exam
- [CKAD Exercises GitHub (dgkanatsios)](https://github.com/dgkanatsios/CKAD-exercises) — **ทำให้ครบ**
- [K8s docs — Tasks](https://kubernetes.io/docs/tasks/) — bookmark ก่อนเข้าสอบ

## ⚡ Exam day setup (วินาทีแรก)

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period=0"
# Vim: ~/.vimrc
# set expandtab shiftwidth=2 tabstop=2
```

## ✅ Readiness checklist

- [ ] ทำ `dgkanatsios/CKAD-exercises` ผ่านทุกข้อ ไม่ต้องเปิด solution
- [ ] killer.sh session ทำได้ > 70% (hard — real exam จะง่ายกว่า)
- [ ] Mock test 120 นาทีจริง ๆ แบบไม่พัก
- [ ] Generate Pod/Deployment/Service YAML ด้วย imperative ได้ไม่หลัก 30 วินาที
- [ ] อ่าน [`cheatsheet.md`](./cheatsheet.md) ครบ
