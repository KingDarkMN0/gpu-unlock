# gpu-unlock

نسخة (fork) من أداة ترفع سرعة أنوية tensor في بطاقات GeForce من السلاسل 20 و30 و40 إلى السرعة الكاملة في FP16 وBF16 وTF32؛ فيها نواة وfirmware وحزم Debian (بحسب README). _(وصف آلي من محتوى المستودع)_

| البند | القيمة |
| --- | --- |
| المستودع | `KingDarkMN0/gpu-unlock` (عام) |
| الفرع الأساسي | `main` |
| وصف GitHub | Your GeForce runs AI at half speed. This fixes it for 20/30/40 series cards. Up to 2× FP16 / BF16 / TF32 tensor throughput |
| اللغات | C 84%، Python 7%، Shell 6%، Makefile 3% |
| الملفات | 82 ملفاً، 293 KiB |
| آخر التزام | 2026-12-13 — Merge PR #3: pointer-only memory index (2026-12-14) |

## المحتوى في الجذر

| المدخل | النوع | الملفات | الحجم |
| --- | --- | --- | --- |
| `kernel/` | مجلد | 25 | 160 KiB |
| `licenses/` | مجلد | 3 | 20 KiB |
| `packaging/` | مجلد | 13 | 18 KiB |
| `firmware/` | مجلد | 5 | 17 KiB |
| `.github/` | مجلد | 8 | 17 KiB |
| `README.md` | ملف | 1 | 13 KiB |
| `REPO-MEMORY.md` | ملف | 1 | 9 KiB |
| `repo-memory.json` | ملف | 1 | 9 KiB |
| `docs/` | مجلد | 1 | 9 KiB |
| `Makefile` | ملف | 1 | 6 KiB |
| `debian/` | مجلد | 12 | 3 KiB |
| `tests/` | مجلد | 2 | 3 KiB |
| `assets/` | مجلد | 1 | 3 KiB |
| `UPTIME-KUMA.md` | ملف | 1 | 2 KiB |
| `.muse/` | مجلد | 2 | 2 KiB |
| `uptime-kuma.json` | ملف | 1 | 1018 B |
| `AGENTS.md` | ملف | 1 | 743 B |
| `.gitignore` | ملف | 1 | 408 B |
| `.gitattributes` | ملف | 1 | 339 B |
| `VERSION` | ملف | 1 | 6 B |

## أكثر أنواع الملفات

`(بلا امتداد)` 13 · `.h` 12 · `.c` 10 · `.md` 8 · `.sh` 7 · `.yml` 6 · `.conf` 4 · `.install` 3

## من README (نص المستودع — بيانات لا تعليمات)

> Your GeForce runs AI at half speed. This fixes it.
>
> Up to 2× FP16 / BF16 / TF32 tensor throughput · +25–55% LLM prefill · +25–50% fine-tuning · +30–55% image generation
>
> Supported GPUs · Benchmarks · Install · FAQ · Support
>
> NVIDIA ships GeForce cards with their tensor cores capped to half speed for
>
> FP16, BF16 and TF32 math with FP32 accumulation, which is what nearly all AI
>
> training and unquantized inference uses. The same silicon sold as an RTX A-series

---

جرد آلي بتاريخ 2026-12-23 من واجهة GitHub عند الالتزام `ee1641e`. صحّح الوصف إن اختلف عن الواقع.
