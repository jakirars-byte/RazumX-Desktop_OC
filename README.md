# RazumX Desktop (OC) — 29.12.2026
Десктопное ИИ-приложение проекта RazumX. Движок — OpenCode / преемник **Crush** (charmbracelet/crush v1.2.1).
Windows x86_64. Русский интерфейс, наша модель razumx (токены DeepSeek/Сбер/собственные).

## Быстрый старт (сейчас, до инсталлятора)
1. `release\crush_extract\crush_1.2.1_Windows_x86_64\crush.exe` — движок (110 МБ).
   Переименуйте: `copy release\crush_extract\crush_1.2.1_Windows_x86_64\crush.exe release\RazumX.exe` (или `make_razumx.cmd`).
2. Конфиг провайдера: `razumx.config.toml` → `~/.config/razumx/config.toml`.
3. Вход: e-mail код на app.razumx.ru (`/v1/auth/email/*`) или device flow; тот же аккаунт, что на сайте/в чате.

## Статус (29.12)
- движок скачан/распакован, README RU + конфиг готовы;
- прод: app.razumx.ru/readyz 200, chat.razumx.ru 200, razumx.ru 200 (после DSN in-cluster фикса 29.12);
- бинарник/zip НЕ в git (>100 МБ, GH001) — кладём в GitHub Release assets; README+конфиг+make cmd в репозитории.

## Провайдер razumx (наша модель)
base_url `https://app.razumx.ru/v1` (OpenAI-совместимо); `/v1/models`, `/v1/credits` (RC), `/v1/chat/completions` (SSE, списание RC).

## Дальше (этапы)
1. первый успешный push основного коммита (pre-receive hook → временное ограничение, решаем);
2. `RazumX.exe` smoke (--version/--help);
3. RU-строки TUI (поверх движка), конфиг дефолтом `razumx`;
4. лендинг razumx.ru секция «Скачать» (отдельный деплой A0).
