# ТИХИЕ ОГНИ — оригинальный 2D-мультсериал для Shorts / TikTok

**Серия 1 · «СЕДЬМОЙ ФОНАРЬ»**: 1080×1920 (9:16), 24 fps, ровно 120 с, русская озвучка, оригинальная музыка, SFX, субтитры. В финале — «Не забудь подписаться, чтобы не пропустить новую серию!»

## Статус репозитория

Проект полностью собран в рабочей папке чата Freebuff `originalmult-2d-series/` (ветка `freebuff/3212ce0bb86d13293e4e3555`, коммит `af97ab5`): исходники анимации и звука, листы моделей, документация, готовый MP4 `dist/episode-01.mp4` (1080×1920, 2880 кадров, 120.000 с, AAC 48 кГц).

В этот GitHub-репозиторий пока загружен только README: в облачной среде не было git-учётных данных для `git push`, а бинарные файлы (MP4 ~104 МБ, PNG, шрифты, MP3) нельзя передать через файловый API. Remote `origin` уже прописан.

## Что готово в локальной папке проекта

- `dist/episode-01.mp4` — готовая первая серия; `dist/contact-sheet.jpg` — контактный лист (30 кадров).
- `assets/models/*.png` — листы моделей Лёвы, Марты, Полуночника и общий состав пилота.
- `docs/01-world-bible.md` — библия мира; `docs/02-characters.md` — герои; `docs/03-episode-plan-20.md` — план 20 серий; `docs/04-pilot-script-storyboard.md` — сценарий и раскадровка; `docs/05-reference-analysis.md` — разбор референса; `docs/06-quality-report.md` — отчёт о проверке.
- `src/` — `timeline.json`, `cues.json`, `audio.py`, `lib.js`, `rig.js`, `backgrounds.js`, `props.js`, `subtitles.js`, `scenes.js`, `render.js`, `export-models.js`.
- `.github/workflows/build.yml` — сборка с телефона: звук → рендер → релиз `episode-01`.

## Как опубликовать проект (один раз, с компьютера или телефона через Termux)

```bash
cd originalmult-2d-series
git push -u origin HEAD:main
```

Нужна авторизация GitHub (Personal Access Token или `gh auth login`). После пуша в `main` автоматически запустится workflow **Build episode 01**: он скачает шрифты, соберёт озвучку (edge-tts), музыку и SFX, отрисует модели и серию, проверит `ffprobe` (1080×1920, 24 fps, 120 с) и опубликует **Release → episode-01** с `episode-01.mp4`, контактным листом, листами моделей и аудиостемами.

## Как запустить сборку с телефона (после публикации)

1. GitHub → репозиторий `originalmult-2d-series` → вкладка **Actions**.
2. Workflow **Build episode 01** → **Run workflow**.
3. Через 10–20 минут: **Releases → episode-01** или **Artifacts → tihie-ogni-episode-01**.
4. Скачать MP4 на телефон и загрузить в YouTube Shorts / TikTok.

Галочка «Перегенерировать озвучку» принудительно пересоздаёт голоса через edge-tts; без неё используются кэш реплик и обычная сборка.
