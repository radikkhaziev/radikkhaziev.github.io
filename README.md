# EndurAI — pitch для AI-форума

Один HTML-файл. Tailwind CDN + Inter + JetBrains Mono. Никаких бандлеров, npm, шагов сборки.

Тема — как Радик построил себе персонального AI-агента на Claude + MCP + Skills, чтобы
каждый день принимать правильные тренировочные решения и прогрессировать к Ironman 70.3.
Доклад 20-30 минут, аудитория — внутренний AI-форум компании, микст сеньорности.

```
pitch/
├── index.html      # презентация на английском (default) — 15 секций + 2 интермедии, long-scroll
├── index-ru.html   # та же презентация на русском
├── assets/         # пустая, под morning.gif и chat.gif (заглушки на месте)
├── logos/          # SVG брендов для секции «экосистема» (Garmin/Huawei; остальные — wordmark-текстом)
└── README.md       # вы здесь
```

В навигации обоих файлов есть RU/EN-переключатель: `index.html` ссылается на `index-ru.html` и наоборот. Contents идентичны, меняется только язык. Блок `s-ecosystem` — только часы (Garmin / Polar / Suunto / Coros / Amazfit / Huawei).

---

## Структура `index.html`

Светлая тема (`#fafaf7`), оранжево-фиолетовая акцентная палитра, sticky top-nav,
anchor-линки на секции, phone-frame мокапы для демо, inline SVG-визуализации
(HRV ЭКГ, кривая Banister).

Пятнадцать секций по порядку скролла:

| №  | ID     | Что                                     |
|----|--------|------------------------------------------|
| 01 | `s01`  | Hook: три числа (1:48 PB → CTL 70→11 → 151 день до Ironman) |
| 02 | `s02`  | Data gap: у всех на руке биолаборатория, никто её не читает |
| 03 | `s03`  | Glossary: HRV, RHR, TSS, CTL, ATL простыми словами |
| 04 | `s04`  | HRV deep-dive в двух частях: (1) resting RMSSD — ЭКГ-сравнение «плохой vs хороший»; (2) in-exercise DFA-α1 — нагрудник, пороги 1.0 / 0.75 / 0.5, Ra + Da |
| —  | `s-zones` | **Интермедия · «зоны + прогресс»**: Z1-Z5 стрип, два способа держать зоны живыми (ramp test vs пассивный DFA-α1 из тренировки) + блок «тот же пульс, быстрее» (EF-тренд, сравнение тренировок) |
| 05 | `s05`  | CTL/ATL/TSB: SVG-кривая Banister с маркером гонки |
| 06 | `s06`  | Smart training: before/after сравнение подхода |
| 07 | `s07`  | Morning report: Telegram-phone-frame с GIF-слотом (morning.gif) |
| 08 | `s08`  | **Autonomous agent**: 4-шаговая цепочка tool_use — главный wow |
| 09 | `s09`  | Live chat: phone-frame с GIF-слотом (chat.gif) |
| 10 | `s10`  | MCP (REST для AI) + Skill (`SKILL.md` как персонализация) |
| 11 | `s11`  | Архитектура: диаграмма User → Bot/Agent → MCP → DB + Skill + Sync |
| 12 | `s12`  | Стек + пример MCP-тула на Python (`@mcp.tool()` декоратор) |
| —  | `s-ecosystem` | **Интермедия · «экосистема»**: 6 часовых брендов (Garmin / Polar / Suunto / Coros / Amazfit / Huawei) — «агенту всё равно, на чём ты тренируешься» |
| 13 | `s13`  | ML сейчас и дальше: Banister / dual HRV / weighted score / ramp predict + digital twin roadmap |
| 14 | `s14`  | Приглашение: демо-блок `endurai.me` + `heyenduro` + 4 invite-карточки (плато / травма / Ironman / агент) + Strava |
| 15 | `s15`  | Финал: одна мысль + CTA-ряд (демо, GitHub, Strava, в начало) |

---

## Speaker notes

Весь presenter-only контент обёрнут парными маркерами:

```html
<!-- SPEAKER:START -->
<aside class="speaker-notes">
  <details class="do">🎬 Действие ...</details>
  <details class="say">🎤 Вслух ...</details>
  <details class="ifask">💬 Если спросят ...</details>
  <details class="sources">🔗 Источники ...</details>
</aside>
<!-- SPEAKER:END -->
```

В наличии 20 пар маркеров (по 1-2 блока на большинство секций, включая две интермедии — «зоны + прогресс» и «экосистема»). Для публичной версии
без notes — три варианта:

1. **Runtime:** в nav справа кнопка `👁 Hide notes` — один клик, `body.notes-hidden` скрывает всё.
2. **Удалить вручную:** все `<aside class="speaker-notes">...</aside>` блоки.
3. **Regex-strip при деплое:** удалить всё между `<!-- SPEAKER:START -->` и `<!-- SPEAKER:END -->`.

---

## GIF-слоты

Два плейсхолдера с shimmer-анимацией — пока файлов нет, страница рабочая, место держится.

| Слот | Файл                        | Длительность | Что снимать                                            |
|------|-----------------------------|---------------|-------------------------------------------------------|
| s07  | `assets/morning.gif`        | 8-12 с        | `/morning` → отчёт разворачивается → медленный скролл |
| s09  | `assets/chat.gif`           | 10-15 с       | Вопрос про recovery → typing-indicator (tool_use в работе) → ответ с числами |

Канвас 420×900, 15 fps, после экспорта сжать:

```bash
ffmpeg -i src.mov -vf "fps=15,scale=420:-2:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif
gifsicle --lossy=80 -O3 --colors 192 out.gif -o assets/morning.gif
```

Держать каждый < 4 MB — GitHub Pages отдаёт raw, а вес страницы при лайв-показе важен.

---

## Открыть локально

Любой static-server или просто `file://`:

```bash
cd pitch
python -m http.server 8000     # → http://localhost:8000
```

Никаких зависимостей не нужно.

---

## Deploy на GitHub Pages

**Быстрый путь** — отдать папку `/pitch` целиком:

1. Запушить `pitch/` в `main`.
2. Settings → Pages → **Source: Deploy from a branch**.
3. Branch: `main`, folder: `/pitch`. Save.
4. ~30 секунд — живёт на `https://<user>.github.io/<repo>/`.

**С workflow** (если хочется деплоить только при изменениях в `pitch/**`) — положить
`.github/workflows/pitch-pages.yml`:

```yaml
name: Deploy pitch page
on:
  push:
    branches: [main]
    paths: ['pitch/**', '.github/workflows/pitch-pages.yml']
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: pitch
      - id: deployment
        uses: actions/deploy-pages@v4
```

Settings → Pages → **Source: GitHub Actions**.

---

## Что можно быстро подкрутить

Всё в `index.html`, без Tailwind CLI — конфиг инлайновый в `<head>`.

- **Заголовок h1, подзаголовок** — hero в `<header class="hero-bg">`, около строки 248.
- **Stat-строка** — 4 числа под hero (1:48 / 70→19 / 151 / 49).
- **Demo-код и URL** — `endurai.me` и `heyenduro` приходят в s14 (~строка 1197) и s15 (~строка 1302).
- **Strava** — два href на `strava.com/athletes/127939106` (s14 внизу, s15 в CTA-ряду).
- **GitHub** — один href на `github.com/radikkhaziev/triathlon-agent/` (s15 CTA).
- **Цвета** — `tailwind.config.extend.colors` в `<script>` верхнего блока. `accent` = оранжевый, `violet` = фиолетовый.

---

## Зачем эта страница

Проект большой, README его не описывает (скроллится бесконечно), а слайд-дек теряет
интерактив. Одна страница + два GIF-а + inline-заметки для speaker — даёт смешанной
аудитории «я понял» за полторы минуты, а кто хочет глубже — идёт в репу.
