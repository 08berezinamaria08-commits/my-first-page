# Violet Glow — стиль презентацій

Темний фіолетовий стиль для бізнес-пропозицій, грантових заявок, звітів і пітчів. Глибокий фіолетовий фон з м’яким світінням, об’ємні «скляні» диски, тонкі світні хвилі, великий геометричний заголовок, акуратні картки з цифрами. Настрій: технологічно, впевнено, «преміум».

Система створена для колоди **Slides** (1920×1080). Деки не копіюють таблиці стилів, тому нижче є готовий `deck.css`, SVG-мотиви та розкладки: переносьте їх у `project/deck.css` і слайди без змін.

## Голос і текст

- Заголовки короткі, як твердження: «Компанія з підтвердженим досвідом», «Три обмеження наявних рішень».
- Над заголовком контентного слайда стоїть маленька фіолетова плашка-розділ: «Розділ 01».
- Цифри подаються великими й окремо, а підпис іде дрібно під ними: **32** / «зареєстровано».
- Мова презентації та сама, що в запиті. Типографські лапки «…» та апостроф ’.

## Палітра (токени)

| токен | hex | де |
| --- | --- | --- |
| `bg` | `#1C0C52` | фон слайда, початок градієнта |
| `bg-deep` | `#0D0628` | кінець градієнта, найтемніші зони |
| `surface` | `#2A1470` | картки |
| `line` | `#4A2BA8` | рамки карток 2px, розділювачі |
| `violet` | `#7B3CFF` | акцент: плашка «Розділ», шапка таблиці, головний стовпчик |
| `pill` / `pill-line` | `#5B2BE0` / `#9B7BFF` | велика пігулка на обкладинці та її рамка |
| `lilac` | `#C9B6FF` | акцентні слова заголовків, великі цифри |
| `ink` | `#F4F0FF` | заголовки й текст на темному; текст на `violet` |
| `ink-muted` | `#B9AEDD` | основний текст і підписи на темному |
| `paper` / `paper-band` / `ink-dark` | `#F4F1FF` / `#E9E2FF` / `#1C0C52` | світлий слайд для таблиць і щільних даних |

Фон кожного слайда — один лінійний градієнт `135deg, #1C0C52 → #0D0628`. Світіння малюється окремим SVG з radial-gradient (дивіться «Мотиви»). Контраст: `ink-muted` на `bg` ≈ 8:1, `ink` на `violet` ≈ 5.8:1. Колір `violet` як колір тексту допустимий лише від 44px.

## Шрифти

- Заголовки, цифри: **Montserrat** 700/800 (кирилиця є).
- Текст: **Inter** 400/600.
- Посилання: `https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700;800&family=Inter:wght@400;600&display=swap`

Шкала (px): обкладинка 184 · заголовок розділу 132 · h2 64 · h3 36 · велика цифра 112 · lead 32 · body 28 · small 24. Заголовки мають `letter-spacing:-.02em` і `line-height` .98–1.1.

## deck.css

```css
section{box-sizing:border-box;padding:128px;overflow:hidden;
  background:linear-gradient(135deg,#1C0C52 0%,#0D0628 100%);color:#F4F0FF;
  font-family:'Inter',Arial,sans-serif;font-size:28px;line-height:1.45}
section.vg-light{background:#F4F1FF;color:#1C0C52}
.vg-bg{position:absolute;left:0;top:0;width:1920px;height:1080px}
.vg-meta{position:absolute;left:128px;top:64px;width:1664px;display:flex;justify-content:space-between;align-items:center;font-size:24px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:#B9AEDD}
.vg-tabs{display:flex;gap:40px}
.vg-meta .vg-tab-on{color:#F4F0FF}
.vg-pill{display:inline-block;align-self:flex-start;margin:0;padding:12px 36px;border-radius:999px;background:#5B2BE0;border:2px solid #9B7BFF;color:#F4F0FF;font-size:32px;font-weight:600}
.vg-chapter{display:inline-block;align-self:flex-start;margin:0;padding:6px 22px;border-radius:999px;background:#7B3CFF;color:#F4F0FF;font-size:24px;font-weight:600}
.vg-h1{margin:0;font-family:'Montserrat',Arial,sans-serif;font-weight:800;font-size:184px;line-height:.98;letter-spacing:-.02em;color:#F4F0FF}
.vg-h1 .vg-lilac{color:#C9B6FF}
.vg-h2{margin:0;font-family:'Montserrat',Arial,sans-serif;font-weight:700;font-size:64px;line-height:1.1;letter-spacing:-.01em;color:#F4F0FF}
.vg-h3{margin:0;font-family:'Montserrat',Arial,sans-serif;font-weight:700;font-size:36px;line-height:1.2;color:#F4F0FF}
.vg-body{margin:0;font-size:28px;line-height:1.45;color:#B9AEDD}
.vg-small{margin:0;font-size:24px;line-height:1.4;color:#B9AEDD}
.vg-card{background:#2A1470;border:2px solid #4A2BA8;border-radius:28px;padding:40px;box-shadow:0 24px 64px rgba(8,3,30,.55);display:flex;flex-direction:column;gap:16px}
.vg-card .vg-stat{margin:0;font-family:'Montserrat',Arial,sans-serif;font-weight:800;font-size:112px;line-height:1;color:#C9B6FF}
.vg-card .vg-stat-unit{margin:0;font-size:28px;font-weight:600;color:#F4F0FF}
.vg-table{width:100%;font-size:30px;color:#1C0C52}
.vg-table-head{background:#7B3CFF;color:#F4F0FF}
.vg-table-band{background:#E9E2FF}
```

У контентному слайді з рядком `.vg-meta` зверху верхній відступ — `padding:160px 128px 128px`.

## Мотиви (SVG, завжди першим дочірнім елементом `<section>`)

**Світіння + хвилі + скляні диски** — фон обкладинки та слайдів-розділів. Диск — це два еліпси: «бік» темнішим градієнтом, зміщений на 18–26px вниз, і «верх» світлим градієнтом, плюс біла пляма-блік з `opacity .3`. Один диск із прозорою склянкою (`vgGlass`) додає глибини. Диски ставте праворуч від заголовка, повертайте на −10…−30°, 3–4 штуки різного розміру.

```html
<svg class="vg-bg" viewBox="0 0 1920 1080" width="1920" height="1080" aria-label="">
<defs>
<radialGradient id="vgGlow" cx="70%" cy="35%" r="55%"><stop offset="0" stop-color="#7B3CFF" stop-opacity=".55"/><stop offset="1" stop-color="#7B3CFF" stop-opacity="0"/></radialGradient>
<linearGradient id="vgDisc" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#E4DCFF"/><stop offset=".45" stop-color="#9B7BFF"/><stop offset="1" stop-color="#4B1FC9"/></linearGradient>
<linearGradient id="vgDiscSide" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#6A3BF0"/><stop offset="1" stop-color="#2A0F8A"/></linearGradient>
<linearGradient id="vgGlass" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#FFFFFF" stop-opacity=".55"/><stop offset="1" stop-color="#B69CFF" stop-opacity=".12"/></linearGradient>
<linearGradient id="vgWave" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#7B3CFF" stop-opacity="0"/><stop offset=".5" stop-color="#C9B6FF" stop-opacity=".9"/><stop offset="1" stop-color="#7B3CFF" stop-opacity="0"/></linearGradient>
</defs>
<rect width="1920" height="1080" fill="url(#vgGlow)"/>
<g fill="none" stroke="url(#vgWave)" stroke-width="2">
<path d="M0 860 C 420 700, 760 980, 1180 820 S 1700 700, 1920 760"/>
<path d="M0 880 C 430 730, 770 1000, 1190 845 S 1710 730, 1920 790" opacity=".7"/>
<path d="M0 900 C 440 760, 780 1020, 1200 870 S 1720 760, 1920 820" opacity=".5"/>
<path d="M0 925 C 450 790, 790 1040, 1210 895 S 1730 790, 1920 850" opacity=".35"/>
<path d="M0 950 C 460 820, 800 1060, 1220 920 S 1740 820, 1920 880" opacity=".2"/>
</g>
<g transform="translate(1460 300) rotate(-28)"><ellipse cx="0" cy="22" rx="230" ry="70" fill="url(#vgDiscSide)"/><ellipse cx="0" cy="0" rx="230" ry="70" fill="url(#vgDisc)"/><ellipse cx="-40" cy="-18" rx="120" ry="22" fill="#FFFFFF" opacity=".35"/></g>
<g transform="translate(1290 640) rotate(-12)"><ellipse cx="0" cy="26" rx="190" ry="78" fill="url(#vgDiscSide)"/><ellipse cx="0" cy="0" rx="190" ry="78" fill="url(#vgDisc)"/><ellipse cx="-30" cy="-22" rx="90" ry="20" fill="#FFFFFF" opacity=".3"/></g>
<g transform="translate(1680 560) rotate(-20)"><ellipse cx="0" cy="18" rx="120" ry="60" fill="url(#vgDiscSide)"/><ellipse cx="0" cy="0" rx="120" ry="60" fill="url(#vgDisc)"/></g>
<g transform="translate(1530 180) rotate(62)"><ellipse cx="0" cy="0" rx="190" ry="44" fill="url(#vgGlass)" stroke="#E4DCFF" stroke-opacity=".6" stroke-width="2"/></g>
</svg>
```

На контентних слайдах лишайте тільки світіння (той самий `rect` з `vgGlow`, з центром в іншому куті) або лише хвилі внизу. Диски там не потрібні. Id градієнтів у кожному SVG робіть унікальними для слайда (`vgGlow3`…).

## Розкладки

1. **Обкладинка** — `section` з `display:flex;flex-direction:column;justify-content:center;gap:40px`. Перший дочірній елемент — повний SVG-мотив. Далі `.vg-meta` (дата ліворуч, назва компанії праворуч), `.vg-pill` (підзаголовок, тип документа), `h1.vg-h1` у два рядки (перше слово в `span.vg-lilac`). Праворуч унизу закріплений рядок `.vg-small` з «**Організатор.** … **Заявник.** …».
2. **Зміст** — сітка `700px 1fr`. Ліворуч слово «ЗМІСТ» (`.vg-h1`, 132px, колір `#C9B6FF`) і 2 диски внизу ліворуч. Праворуч рядки `.vg-chapter` + `.vg-h3`, розділені `border-bottom:2px solid #4A2BA8`.
3. **Розділ («Part 02 / Чому ми?»)** — як обкладинка, без мета-рядка. Зверху `.vg-chapter` «Розділ 02», великий заголовок 132px, під ним 2–3 рядки `.vg-body` і диски праворуч.
4. **Цифри** — `.vg-meta` з вкладками розділів (активна `.vg-tab-on`), рядок «плашка + h2», 3 картки `.vg-card` з `.vg-stat`, під ними 2 картки з текстом.
5. **Команда** — темна картка-підпис ліворуч (`background:#7B3CFF`) і 4 картки з фото (`<img>` з `object-fit:cover`, `border-radius:20px`), ім’ям і роллю.
6. **Діаграма Венна / перетин** — SVG з 2–3 колами `fill:#7B3CFF` `opacity:.55` і `stroke:#C9B6FF`. Підписи — окремі `<p>` поверх SVG, у SVG `<text>` не використовуйте. Під діаграмою рядок з 3–4 білих пігулок (`background:#F4F0FF;color:#1C0C52`).
7. **Таймлайн** — горизонтальна лінія `#7B3CFF` 2px, на ній пігулки-роки `.vg-chapter`, під ними підписи `.vg-small`, а внизу хвилі.
8. **Графік** — стовпчики у SVG `fill:#7B3CFF`, крайній або поточний стовпчик `#9B7BFF`, лінія тренду `#C9B6FF`. Ліворуч 2–3 блоки «ключова цифра + пояснення».
9. **Таблиця** — `section.vg-light` з фоном `linear-gradient(180deg,#1C0C52 0%,#1C0C52 30%,#F4F1FF 30%,#F4F1FF 100%)`: заголовок на темній смузі, а таблиця `.vg-table` на світлій частині. Перший рядок `tr.vg-table-head`, смуги через рядок `tr.vg-table-band`.
10. **Цикл / процес** — кільце з 4–6 кіл `#2A1470` з обвідкою `#7B3CFF` навколо центрального кола `#7B3CFF`, а підписи пунктів — `<p>` поза кільцем.
11. **Дорожня карта** — 3 великі кола (SVG `fill:#2A1470`, обвідка `#9B7BFF`) з етапом усередині та цифрою-результатом під кожним (`.vg-stat` 72px).

## Правила

- Чергуйте ритм: обкладинка → зміст → розділ → 3–5 контентних слайдів → розділ… Світлий слайд (`vg-light`) лише для таблиць і щільних даних, не частіше ніж кожен 4-й.
- Один акцент на слайд: або диски, або великі цифри, або діаграма.
- Скляні диски бувають лише на обкладинці, у змісті й на слайдах-розділах.
- Картки мають однакову висоту в ряду (сітка), заокруглення 28px, рамку 2px `#4A2BA8`.
- Плашка «Розділ NN» завжди стоїть ліворуч від h2, в одному рядку з ним.
- Не робіть градієнтного тексту (Slides його не зберігає): акцент дає колір `lilac`.
- Фото людей і продукту беріть тільки від користувача. Без фото використовуйте картку з ініціалами або порожню рамку з підписом «[фото]».

## Зразки

Компонент **SlideSamples** показує обкладинку, зміст, слайд із цифрами й таблицю — це еталон відступів і розмірів.
