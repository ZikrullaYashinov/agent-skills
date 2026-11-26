---
name: token-efficient-workflow
description: Katta yoki ko'p bosqichli dasturiy vazifalarni (redizayn, refaktoring, yangi modul) token tejab, sifatli va bosqichma-bosqich alohida chatlarda bajarish uchun universal metodologiya va skill.
---

# Token-Tejamkor Bosqichma-Bosqich Ishlash Metodologiyasi

Katta vazifalarni bitta uzun chatda bajarish tokenni tez tugatadi va agent kontekstini xiralashtiradi. Ushbu skill **har bir modulni alohida toza chatda**, lekin **yagona reja va qoidalar asosida** bajarish tartibini belgilaydi.

## 1. Nima uchun bu usul ishlaydi?

- **3–5x token tejash**: Har bir yangi chat toza kontekst bilan boshlanadi — eski chat tarixi qayta-qayta yuborilmaydi.
- **Diskdagi "xotira"**: Qoidalar (`SKILL.md`) va progress (`docs/<task>-plan.md`) fayllarda saqlanadi. Yangi chatda agent butun loyihani qaytadan skanerlamaydi.
- **Barqaror sifat**: Har bir chat bitta kichik va aniq modulga fokuslanadi, xatolar kamayadi.

## 2. Qachon qo'llash kerak?

- 3 ta va undan ko'p sahifa/modulni qamrab oluvchi UI/UX redizayn.
- Katta arxitekturaviy refaktoring.
- Bir nechta endpoint va UI sahifadan iborat full-stack feature.

---

## 3. Bosqichma-bosqich ish tartibi

### 0-bosqich (1-chat): Audit + Loyiha Skill + Master Plan
1. **Tez audit**: Tegishli backend (controller/DTO/service) va frontend fayllarni ko'rib chiqing.
2. **Loyiha skill yaratish** (`.agents/skills/<task-name>/SKILL.md`):
   - Dizayn tizimi / kod standartlari / cheklovlar.
   - Build va test tekshiruv buyruqlari.
3. **Master Plan yaratish** (`docs/<task>-plan.md`):
   - Barcha bosqichlar jadvali (`TODO / IN_PROGRESS / DONE`).
   - Har bir bosqich uchun aniq frontend va backend fayllar ro'yxati.
   - *Shu bilan 1-chat yopiladi.*

### 1-bosqich (Yangi chat): Foundation / Umumiy qatlam
- Avval barcha modullarga umumiy bo'lgan qatlamni (Layout, Sidebar, Topbar, CSS tokenlar, umumiy komponentlar) bajaring.
- Bu keyingi bosqichlarda takroriy kod va token sarfini keskin kamaytiradi.

### 2..N-bosqichlar (Har biri alohida yangi chatda): 1 chat = 1 modul
Har bir yangi chatda agent quyidagi qat'iy siklni bajaradi:
1. `docs/<task>-plan.md` ni o'qib, joriy bosqichni `IN_PROGRESS` ga o'zgartiradi.
2. **Faqat** o'sha bosqichga tegishli fayllarni o'qiydi (butun loyihani skanerlamaydi).
3. Kerak bo'lsa backendni tekshiradi/tuzatadi va build/test qiladi.
4. Frontend/modul o'zgarishini kiritadi va lokalizatsiyani (`uz.json` / `en.json`) yangilaydi.
5. `build` va tegishli testlarni 1 marta ishga tushirib tekshiradi.
6. `docs/<task>-plan.md` da bosqichni `DONE` qilib belgilaydi.
7. **Keyingi bosqichga tavsiya (Handoff)**: Yakuniy javob oxirida foydalanuvchiga token tejash uchun yangi chat ochishni tavsiya qilib, `Phase N+1` uchun tayyor copy-paste promptni beradi (yoki oxirgi bosqich bo'lsa, barcha bosqichlar tugaganini bildiradi).

---

## 4. Tayyor shablonlar (Copy-Paste)

### `docs/<task>-plan.md` shabloni

```markdown
# <Vazifa Nomi> — Master Plan

| Phase | Module | Status | Frontend Files | Backend Files |
| :--- | :--- | :--- | :--- | :--- |
| Phase 1 | Foundation / Shell | `TODO` | `Layout.tsx`, `styles.css` | — |
| Phase 2 | <Modul 1> | `TODO` | `Page1.tsx` | `Controller1.kt`, `Service1.kt` |
| Phase 3 | <Modul 2> | `TODO` | `Page2.tsx` | `Controller2.kt`, `Service2.kt` |
```

### Yangi chatni boshlash uchun 1 qatorlik prompt

```text
<task-name> skill bo'yicha Phase <N> (<Module>) bosqichini bajar.
```

### Yakuniy javob (Handoff) shabloni

```text
Phase <N> (<Module>) tayyor va `docs/<task>-plan.md` da `DONE` qilib belgilandi.
Token tejash uchun yangi chat ochib, keyingi bosqichni shu prompt bilan davom ettiring:

`<task-name> skill bo'yicha Phase <N+1> (<Next Module>) bosqichini bajar.`
```

---

## 5. Oltin qoidalar (Token tejash cheklisti)

- Bitta chatni cho'zib yubormang — 1 ta modul bitdimi, yangi chat oching.
- Har bosqich oxirida holatni diskdagi `plan.md` faylida yangilab boring.
- Agentga faqat kerakli fayllarni o'qishni buyuring (butun repo skaneri yo'q).
- Build va testni har bosqich oxirida 1 marta tekshiring.
