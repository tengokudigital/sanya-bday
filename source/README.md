# Исходник index.html

Основа — референс convert-card (https://zaikopewpew.github.io/convert-card/).
Оригинал референса лежит в `../convert/convert-card-main/`.

- Исходник: `index.html` (рядом `assets/fonts/` — Geist Rounded variable 100–900, кириллица + латиница, `geist-rounded.woff2` из https://mishanaer.com/ui/geist-rounded; `assets/voice.mp3` — копия озвучки, вшитой в HTML как data URL).
- Экспорт (один самодостаточный файл): `../../index.html`.
- Сборка: `multitool-node --skill websites site.cjs bundle reference/portfolio-source/index.html index.html`
- Проверка: `multitool-node --skill websites site.cjs check index.html`
- Браузерная проверка: `multitool-node --skill websites site.cjs verify.cjs index.html`

Что где менять:
- Текст поздравления — блок `<article class="letter" id="letter">`; каждый абзац — отдельный `<p>` (отступы .42em одинаковые). DOM-текст остаётся для озвучки/скринридеров и виден в покое.
- Текст-частицы (только на наведение) — блок «particle text» в `<script>`: `buildDots()` растрирует текст в offscreen-canvas и собирает точки по сетке (центроиды по ячейкам) + `inkBox`; `enterDots(x, y)` включает частицы по наведению (класс `dots-on` на `.letter-text`, класс `on` на `#dots`) и «разлетает» точки импульсом от курсора; `stepDots(dt)` — пружины к дому (`DOT_K`, `DOT_C`), отталкивание курсора (`DOT_R`, `repRad`), ударная волна по клику (`waves`, `WAVE_SPEED`, `WAVE_BAND`, `WAVE_A`); `exitDots()` возвращает обычный текст; хук в `frame()` — `if (letterAt && dotsOn) stepDots(dt);`.
- Озвучка — элемент `<audio id="voiceClip" src="data:audio/mpeg;base64,…">` (два исходных файла пользователя `1.ogg` и `2.ogg`, склеенные через ffmpeg в один mp3 64 кбит/с, 29.5 с, 24 кГц mono). `sayLetter()` запускает клип, `stopSpeech()` ставит на паузу; `speakSynth()` — запасной вариант на speechSynthesis (ru-RU), если аудио не проигралось.
- Размер и наклон текста — `.letter-text` (`font-size:min(39px,5.4vw,calc((100dvh - 160px)/18.4));font-weight:500`) и пружины `tilt`.
- Шрифт — `@font-face` в начале `<style>` и `font-family` у `body` (Geist).
- Вдавленный Боб-король — `<symbol id="a">` (все фигуры `fill="currentColor"` + `filter="url(#press)"`), фильтр `#press`, цвет `var(--pack)` у `.emb`.
- Постоянной текстовой подсказки нет; на линии перфорации в верхней части конверта — SVG-ножницы `<svg class="scissors">` (стили `.scissors`, `.sc-blade`, анимация `snip`, скрываются при `.held`/`.tug`).
- Тултип при наведении на конверт — `<p class="tip" id="tip" aria-hidden="true">Потяни или кликни, чтобы открыть</p>` над конвертом (`.tip`, показывается классом `on` из `showTip()/hideTip()` по `pointerenter/pointermove` на `#hit`, скрывается при уходе курсора, клике/перетаскивании и в `enter()/open()`; на touch не показывается).
- Кнопка звука убрана; звук всегда включён. «Открыть ещё раз» — `.again`: синяя пилюля в стиле кнопки Update Telegram (градиент с синим свечением, живой шейдер `.again::before` с анимацией `againWave`, полутоновые точки и глянец `.again::after`, подпись `.again-tx`). Той же стилистикой оформлена кнопка «Склеить конверт» (`#glue`, класс `.again`): показывается в цикле кадров, когда `state === 'idle' && 0 < tear.p.to < 1`, и по клику (`glueBack()`) откатывает частичный разрыв — сбрасывает клипы/плитки/классы и заново генерирует линию разрыва `path()`.
- Палитра конверта — `--pack` в `:root` и `SKINS`.
- Выемка на правом краю конверта — `<i class="notch"></i>` и правило `.notch`.
