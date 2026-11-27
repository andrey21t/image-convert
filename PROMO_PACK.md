# PROMO PACK — Reddit-пакет для публикации (подготовлено 2026-11-26)

Два готовых поста + инструкция. Публикует владелец со своего Reddit-аккаунта.
Правила сабов проверить глазами в сайдбаре перед постингом (автофетч Reddit
блокирует 403). ПОРЯДОК (обновлено 2026-11-26 по решению владельца):
OCR — ПЕРВЫЙ пост (единственный монетизируемый продукт), конвертер —
второй/опциональный, не раньше чем через 2-3 дня.

---

## ПОСТ 1 — Snap Text OCR (день 1, главный)

**Куда:** https://www.reddit.com/r/chrome_extensions/ (главная цель)
**Тип:** текстовый пост (не линк). Флейр: если есть «Show and Tell» / «Self promo» — выбрать его.

### Заголовок:

```
I built a screenshot-to-text OCR extension that runs fully offline on your device
```

### Тело поста:

```
I often need to grab text from screenshots, but every OCR tool I found either uploads the image to a server or wants an account. So I built my own.

**Snap Text OCR** — drop or paste a screenshot → text gets extracted → copy to clipboard.

- **Recognition runs entirely on your device** — tesseract.js compiled to WASM, bundled inside the extension. No image ever leaves the browser.
- English + Russian out of the box (I tested it on both — cyrillic chat screenshots work).
- Minimal permissions: `activeTab` + `storage`, that's it. No host permissions.
- Free core is fully functional and always will be: paste/drop, OCR, copy. Pro (one-time $5.99, lifetime — no subscription) adds capture-area and history.

Install: https://chromewebstore.google.com/detail/mdcoghjmfegoemialiljpailmnhldnoe

Manifest V3, vanilla JS. Which languages should I prioritize next — German, Spanish, French?
```

> СТАТУС: опубликован 2026-11-26, r/chrome_extensions, флейр «Sharing Resources/Tips»:
> https://www.reddit.com/r/chrome_extensions/comments/1y5vslw/

---

## ПОСТ 2 — Bulk Image Converter (опционально, не раньше 29.11)

**Куда:** r/chrome_extensions (или r/privacy — угол zero-permissions работает
лучше всего). У продукта нет монетизации — цель: установки конвертера ведут
в OCR-воронку (в следующей версии попап получит ссылку «наш другой тул»),
отзывы на dev-аккаунт, репутация.

### Заголовок (выбрать один):

1. I built a bulk image converter with zero browser permissions — nothing ever leaves your device
2. Zero-permission bulk image converter: 20 files → PNG/JPG/WebP/AVIF → one ZIP, no uploads

### Тело поста:

```
Hey all — I got tired of cloud converters uploading my images to some random server, so I built an extension that does it all locally.

**Bulk Image Converter** — drop up to 20 images, pick a format (PNG / JPG / WebP / AVIF), one click, get a single ZIP with converted files.

What makes it different from most converters in the store:

- **Zero permissions.** The manifest literally has `permissions: []` and `host_permissions: []`. No access to tabs, history, clipboard, downloads — nothing to grant, because nothing is needed.
- **No network access, enforced.** The Content Security Policy is `connect-src 'none'` — the extension physically cannot make an outbound request, even if a bug tried. Open DevTools → Network while using it: it stays empty. Forever.
- **EXIF is stripped automatically.** Camera model, GPS coordinates, capture date — all metadata removed during conversion (Canvas API redraws pixels fresh, the original EXIF stays behind).
- Per-file error isolation: one broken file doesn't kill the batch.
- Quality slider + optional resize, duplicate filenames auto-resolved.

Free, no signup: https://chromewebstore.google.com/detail/hflfoihnmcegpfoibeboppacchjjlnmm

Source code is public if you want to audit it: https://github.com/andrey21t/image-convert

Happy to answer questions. What would you want next — GIF output? Batch resize presets?
```

---

## ИНСТРУКЦИЯ ДЛЯ ВЛАДЕЛЬЦА (5 минут на пост)

1. **Проверить аккаунт:** Reddit-аккаунт должен быть живой, не созданный вчера.
   Нулевая карма ок для r/chrome_extensions, но аккаунт должен существовать.
2. **Открыть саб:** https://www.reddit.com/r/chrome_extensions/
   В правом сайдбаре прочитать правила (30 сек). Искать пункт про self-promotion.
   Если правило требует флейра — выбрать его при создании поста.
3. **Создать пост:** кнопка «Create post» → тип «Text» → вставить заголовок и тело
   из этого файла (текст копируется из этого .md напрямую).
4. **Время постинга:** утро или день по США (14:00–20:00 МСК рабочих дней) —
   максимум живых глаз. НЕ постить в ночь по США.
5. **Первые 2 часа — критичны:** отвечать на каждый комментарий быстро и по делу.
   Ответы поднимают пост в алгоритме сильнее, чем сам пост.
6. **Не постить оба расширения в один день** — выглядит как спам-кампания.
   OCR сегодня (главный), конвертер через 2-3 дня (опционально).
7. **На вопросы «why not use iloveimg/convertio»** отвечать спокойно:
   «those upload your files to a server; this one can't — CSP block».
8. **Не удалять пост при минусах** — спорить в комментариях, отвечать на критику.
9. После 24 часов скинуть ссылку на пост в чат — ассистент проанализирует
   реакцию и подготовит следующий шаг.

## Запасные сабы (если первый пост зашёл, по одному в день max)

- r/productivity — только конвертер, и только если в истории аккаунта
  самопромо < 10% постов (правило саба)
- r/privacy — конвертер с углом «connect-src none, audit me»
- r/opensource — конвертер (репо публичное)
