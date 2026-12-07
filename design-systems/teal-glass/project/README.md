# Teal Glass — стиль презентацій

Майже чорний фон, бірюзові скляні лінзи, тонкий широкий заголовок у парі з жирним, напівпрозорі «скляні» картки з тонкою рамкою. Заголовки контентних слайдів центровані й бірюзові. Підходить для технологічних продуктів, R&D, стартап-пітчів і звітів про дані. Настрій: стримано, точно, «хай-тек».

Система створена для колоди **Slides** (1920×1080). Деки не копіюють таблиці стилів, тому нижче є готовий `deck.css`, SVG-мотиви та розкладки: переносьте їх у `project/deck.css` і слайди без змін.

## Голос і текст

- Обкладинка складається з двох регістрів: тонкий бірюзовий верх («НОВИЙ ПРОДУКТ») і жирний білий низ із крапкою наприкінці («ПРОПОЗИЦІЯ.»). Великі літери тільки на обкладинці.
- Заголовки контентних слайдів пишуться звичайним регістром, по центру, з короткою сірою підводкою під ними.
- Нумерація має вигляд чипів «01», «02», «03» на суцільному бірюзовому.
- Мова презентації та сама, що в запиті. Типографські лапки «…» та апостроф ’.

## Палітра (токени)

| токен | hex | де |
| --- | --- | --- |
| `bg` → `bg-deep` | `#0B1B26` → `#050B12` | фон слайда: градієнт 160° (до 60%) |
| `surface` → `surface-low` | `#132A36` → `#0C1A24` | картка: вертикальний градієнт |
| `line` | `#1E3A4A` | рамки карток 2px, осі, сітка |
| `teal` | `#19D3DA` | тонкі заголовки, h2, цифри, точки, головний стовпчик |
| `teal-soft` | `#7FE7EA` | текст пігулки, блики, верх градієнта стовпчика |
| `teal-deep` | `#0E6E78` | низ градієнта стовпчика, другорядні серії |
| `teal-wash` | `#0E3A40` | фон пігулки, обвідка точок таймлайну |
| `on-teal` | `#04161A` | текст на суцільному `teal` |
| `ink` / `ink-body` / `ink-muted` | `#EAF6F7` / `#B4C7CC` / `#8FA7AE` | жирні заголовки / основний текст / підписи |

Контраст на `bg-deep`: `teal` ≈ 10:1, `ink-body` ≈ 11:1, `ink-muted` ≈ 7:1.

## Шрифти

- Заголовки, цифри: **Unbounded** 200 (тонкий), 300, 500, 600 (кирилиця є). Шрифт широкий, тому рахуйте ≈0.8 × кегль на літеру: рядок «НОВИЙ ПРОДУКТ» на 132px займає ≈1400px.
- Текст: **Inter** 400/600.
- Посилання: `https://fonts.googleapis.com/css2?family=Unbounded:wght@200;300;500;600&family=Inter:wght@400;600&display=swap`

Шкала (px): обкладинка 132 · h2 56 · h3 32 · цифра 88 · body 28 · small 24.

## deck.css

```css
section{box-sizing:border-box;padding:128px;overflow:hidden;
  background:linear-gradient(160deg,#0B1B26 0%,#050B12 60%);color:#EAF6F7;
  font-family:'Inter',Arial,sans-serif;font-size:28px;line-height:1.45}
.tg-bg{position:absolute;left:0;top:0;width:1920px;height:1080px}
.tg-thin{margin:0;font-family:'Unbounded',Arial,sans-serif;font-weight:200;font-size:132px;line-height:1.04;letter-spacing:-.01em;color:#19D3DA}
.tg-bold{margin:0;font-family:'Unbounded',Arial,sans-serif;font-weight:600;font-size:132px;line-height:1.04;letter-spacing:-.02em;color:#EAF6F7}
.tg-h2{margin:0;font-family:'Unbounded',Arial,sans-serif;font-weight:500;font-size:56px;line-height:1.15;color:#19D3DA;text-align:center}
.tg-h3{margin:0;font-family:'Unbounded',Arial,sans-serif;font-weight:500;font-size:32px;line-height:1.25;color:#EAF6F7}
.tg-sub{margin:0;font-size:28px;color:#8FA7AE;text-align:center}
.tg-body{margin:0;font-size:28px;line-height:1.45;color:#B4C7CC}
.tg-small{margin:0;font-size:24px;line-height:1.4;color:#8FA7AE}
.tg-pill{display:inline-block;align-self:flex-start;margin:0;padding:14px 40px;border-radius:999px;background:#0E3A40;border:2px solid #19D3DA;color:#7FE7EA;font-size:30px}
.tg-chip{display:inline-block;align-self:flex-start;margin:0;padding:6px 20px;border-radius:8px;background:#19D3DA;color:#04161A;font-size:24px;font-weight:600}
.tg-card{background:linear-gradient(180deg,#132A36 0%,#0C1A24 100%);border:2px solid #1E3A4A;border-radius:20px;padding:40px;display:flex;flex-direction:column;gap:16px}
.tg-card .tg-num{margin:0;font-family:'Unbounded',Arial,sans-serif;font-weight:300;font-size:88px;line-height:1;color:#19D3DA}
```

## Мотиви (SVG, першим дочірнім елементом `<section>`)

**Скляні лінзи** — 3–5 еліпсів-кілець з градієнтною обвідкою 22px і напівпрозорою заливкою, що стоять у ряд із кроком 200px і повернуті на −35°, плюс 1–2 білі блики. Розміщуються праворуч і виходять за край слайда.

```html
<svg class="tg-bg" viewBox="0 0 1920 1080" width="1920" height="1080" aria-label="">
<defs>
<radialGradient id="tgGlow" cx="78%" cy="55%" r="50%"><stop offset="0" stop-color="#19D3DA" stop-opacity=".28"/><stop offset="1" stop-color="#19D3DA" stop-opacity="0"/></radialGradient>
<linearGradient id="tgRing" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#B9FBFF"/><stop offset=".4" stop-color="#19D3DA"/><stop offset="1" stop-color="#0A4F57"/></linearGradient>
<radialGradient id="tgLens" cx="35%" cy="30%" r="75%"><stop offset="0" stop-color="#7FE7EA" stop-opacity=".55"/><stop offset=".6" stop-color="#0E6E78" stop-opacity=".25"/><stop offset="1" stop-color="#05232A" stop-opacity=".1"/></radialGradient>
</defs>
<rect width="1920" height="1080" fill="url(#tgGlow)"/>
<g transform="translate(1500 560) rotate(-35)">
<ellipse cx="-260" cy="0" rx="170" ry="300" fill="url(#tgLens)" stroke="url(#tgRing)" stroke-width="22"/>
<ellipse cx="-60" cy="0" rx="170" ry="300" fill="url(#tgLens)" stroke="url(#tgRing)" stroke-width="22"/>
<ellipse cx="140" cy="0" rx="170" ry="300" fill="url(#tgLens)" stroke="url(#tgRing)" stroke-width="22"/>
<ellipse cx="340" cy="0" rx="170" ry="300" fill="url(#tgLens)" stroke="url(#tgRing)" stroke-width="22"/>
<ellipse cx="-300" cy="-150" rx="40" ry="110" fill="#E9FEFF" opacity=".35"/>
<ellipse cx="100" cy="-150" rx="40" ry="110" fill="#E9FEFF" opacity=".3"/>
</g>
</svg>
```

**Скляна «зірка»** для слайда-розділу — 3 перехрещені заокруглені прямокутники (`rx=40`, 120×760) з тими ж `tgLens`/`tgRing`, повернуті на 0°, 60° і 120°.

На контентних слайдах лишайте лише слабке світіння (`tgGlow` з `stop-opacity .15`) або нічого.

## Розкладки

1. **Обкладинка** — колонка по центру вертикалі: назва компанії вгорі ліворуч (`.tg-small`, жирна, `#EAF6F7`, розрядка .1em), `.tg-thin` у 1–2 рядки, `.tg-bold`, `.tg-pill`. Знизу ліворуч закріплений рядок «**Організатор** … **Заявник** … **Дата** …». Праворуч лінзи.
2. **Зміст** — заголовок «Зміст» (`.tg-thin` 96px) ліворуч угорі, а внизу 4 колонки: «Part 1» дрібно `teal`, назва розділу `.tg-h3`, 2–3 пункти `.tg-small`.
3. **Розділ** — ліворуч «Розділ 2» (`.tg-small`, `teal`), питання-заголовок `.tg-bold` 88px у 2 рядки і короткий `.tg-sub` (ліворуч); праворуч скляна «зірка».
4. **Цифри** — центрований `.tg-h2` + `.tg-sub`, ряд із 3 `.tg-card` (по центру: підпис, `.tg-num`, одиниця), під ним 2 картки з `.tg-chip`.
5. **Команда** — 4 картки з круглим фото (`border-radius:50%`, обвідка 4px `#19D3DA`), ім’ям `.tg-h3` і роллю.
6. **Таймлайн** — горизонтальна лінія 2px (градієнт `#19D3DA → #0E6E78`), точки `x-shape ellipse` 48px (`#19D3DA`, рамка 8px `#0E3A40`), рік `.tg-h3` бірюзовим і підпис. Внизу картка-підсумок з цифрою.
7. **Графік** — SVG-стовпчики з градієнтом `#7FE7EA → #0E6E78`, останній стовпчик суцільний `#19D3DA`. Праворуч 3 картки «чип + причина».
8. **Таблиця** — `table` з `font-size:26px;color:#B4C7CC`. Шапка `tr` з `background:#0E3A40` і текстом `#7FE7EA`, рядки через один `#0C1A24`.
9. **Венн / порівняння** — 3 кола SVG `fill:#0E6E78 opacity .5`, обвідка `#19D3DA`. Перетин підписаний `<p>` поверх. Праворуч картки A/B/C з чипами.
10. **Процес** — центральне коло (`teal`-обвідка 4px) і 4–6 карток навколо, з’єднаних `x-connector` кольору `#1E3A4A`.
11. **Дорожня карта** — 3 шеврони-етапи (`x-shape arrow-right`, `#132A36`, з пігулками-роками) і під ними 3 кола з результатом.

## Правила

- Один бірюзовий акцент на блок: якщо h2 бірюзовий, цифри в картках теж бірюзові, а решта тексту сіра.
- Суцільний `teal` займає не більше ~10% площі: це чипи, точки й один головний стовпчик.
- Лінзи бувають тільки на обкладинці й слайдах-розділах.
- Заголовки контентних слайдів стоять по центру вгорі, на тому самому місці на кожному слайді.
- Без градієнтного тексту й без неонового світіння тексту (`text-shadow`).
- Фото тільки від користувача. Без фото використовуйте коло `#132A36` з ініціалами `teal`.

## Зразки

Компонент **SlideSamples** показує обкладинку, слайд із цифрами, таймлайн і графік.
