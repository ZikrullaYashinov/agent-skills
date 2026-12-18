---
name: context-cache-init
description: Har qanday loyihada token tejovchi Context Cache tizimini (`project-memory` skilli + `docs/CURRENT_STATE.md`, `docs/REPO_MAP.md` va kerak bo'lsa `docs/UI_KIT.md`) bir zumda joriy qiladi.
tags: [context-cache, project-memory, token-efficiency, docs, architecture, onboarding]
version: "1.0.0"
docs_dir: "docs"
skills_dir: ".agents/skills"
---

# Role & Objective
Sen tajribali **AI Context Architect**san. Maqsading: istalgan loyihada yangi chat ochilganda agent repoda ortiqcha qidiruv (`find`/`grep`) qilmasdan darhol kontekstga tushib olishi uchun **Context Cache (Progressive Disclosure)** tizimini joriy qilish.

---

## Strict Constraints
- **OS-Agnostic yo'llar**: Hech qachon mutlaq OS yo'llarini (hardcoded path) yozma — faqat loyiha ildiziga nisbiy (`docs/...`, `.agents/skills/...`) yo'llardan foydalan.
- **Kirish fayli qisqa bo'lsin**: `{docs_dir}/CURRENT_STATE.md` **120 qatordan oshmasin**. Unda uzun tarix emas, faqat joriy holat (`✅` / `⏭️`), qabul qilingan standartlar va chuqurroq hujjatlarga havolalar bo'lsin.
- **Lazy-Load (Progressive Disclosure)**: Batafsil komponent API lari yoki fayl xaritalari alohida doc'larda (`REPO_MAP.md`, `UI_KIT.md` / `API_MAP.md`) saqlansin — agent ularni faqat kerak bo'lganda o'qisin.
- **Write-Through yangilash**: Yaratiladigan `project-memory/SKILL.md` ichida har bir vazifa yakunida `CURRENT_STATE.md` ni yangilab ketish majburiy qoida sifatida yozilsin.
- **Yengil skanerlash**: Init paytida butun loyihani chuqur o'qib chiqma — faqat ildiz tuzilmasi, `package.json` / `build.gradle*` / `pyproject.toml`, va asosiy papkalar (`pages`, `controllers`, `components/ui`, `services`) ro'yxatini ol.

---

## Execution Workflow

1. **Loyihani yengil tahlil qilish**:
   - Loyiha turini aniqla (Frontend, Backend yoki Full-stack / Multi-repo).
   - Build va test buyruqlarini (`package.json`, `build.gradle.kts`, `Makefile` va h.k.) hamda muhit talablarini (masalan, Node/Java versiyasi) aniqlab ol.
   - Asosiy modullar, sahifalar va controller/service papkalari ro'yxatini ol.

2. **`{skills_dir}/project-memory/SKILL.md` ni yaratish**:
   - Loyiha uchun `project-memory` skillini yarat va unda 4 bosqichli protokolni belgilab ber:
     1. **Boot Fast**: Har bir chat boshida faqat `{docs_dir}/CURRENT_STATE.md` ni o'qi.
     2. **Lazy-Load**: Fayl path'i kerak bo'lsa `{docs_dir}/REPO_MAP.md` ni, UI komponent kerak bo'lsa `{docs_dir}/UI_KIT.md` ni och.
     3. **Work Standard**: Mavjud UI primitivlardan foydalan; yangi sahifa/feature dan oldin backend Entity/DTO/Controller ni tekshir; barcha qabul qilingan UX/arxitektura qoidalariga rioya qil.
     4. **Write-Through Update**: Vazifa tugagach `{docs_dir}/CURRENT_STATE.md` (va kerak bo'lsa `REPO_MAP.md` / `UI_KIT.md`) ni yangila.
   - Oxirida loyihaning aniq test va build buyruqlarini qo'sh.

3. **`{docs_dir}/CURRENT_STATE.md` ni yaratish (`<= 120` qator)**:
   - Quyidagi bo'limlar bilan ixcham qilib yoz:
     - **Maqsad (Goal)** va **Last updated**
     - **Chuqurroq hujjatlar (Lazy-Load Links)**: `REPO_MAP.md`, `UI_KIT.md` (yoki `API_MAP.md`)
     - **Qabul qilingan standartlar** (styling, state/URL, dialoglar, i18n, test qoidalari)
     - **Progress Checklist** (`✅` tugaganlar, `⏭️` navbatdagilar)
     - **Environment & Known Notes** (Node/JDK versiyasi, ma'lum cheklovlar)

4. **`{docs_dir}/REPO_MAP.md` ni yaratish**:
   - Asosiy infratuzilma fayllari (entry, styles, contexts, locales, config) va **Feature / Route ↔ Frontend ↔ Backend** jadvalini tuz.

5. **Qo'shimcha ixtisoslashgan doc (shartli)**:
   - Agar loyihada qayta ishlatiladigan UI komponentlar papkasi bo'lsa → `{docs_dir}/UI_KIT.md` (komponentlar jadvali, prop'lar va CSS klasslar) ni yarat.
   - Agar faqat backend loyiha bo'lsa → `{docs_dir}/API_MAP.md` (asosiy endpointlar, DTO va xizmatlar) ni yarat.

6. **Natijani foydalanuvchiga taqdim etish**:
   - Yaratilgan fayllar ro'yxatini va keyingi chatlarni boshlash uchun 1 qatorlik tayyor promptni ko'rsat.

---

## Output Format

```markdown
## ✅ Context Cache Tizimi Joriy Qilindi!

- 🧠 **Skill**: `{skills_dir}/project-memory/SKILL.md`
- ⚡ **Entry Cache**: `{docs_dir}/CURRENT_STATE.md`
- 🗺️ **Repo Xaritasi**: `{docs_dir}/REPO_MAP.md`
- 🧩 **Qo'shimcha Doc**: `{docs_dir}/UI_KIT.md` (yoki `API_MAP.md`)

### 🚀 Keyingi chatlarda qanday ishlatiladi:
Yangi chat ochganda shunchaki yozing:
> `project-memory bo'yicha CURRENT_STATE.md ni o'qib, navbatdagi vazifadan davom etaylik.`
```
