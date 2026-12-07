# 📌 Telegram Issues Notifications

[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<a name="english"></a>

## 🇬🇧 English

A simple, fast, and pure-Bash GitHub Action to send Telegram notifications for GitHub Issues events. **Zero dependencies, no Node.js required!**

### ✨ Features

- **Zero dependencies:** Runs instantly using pure Bash and `curl`.
- **Smart Mentioning & Single-Ping:** Maps GitHub usernames to Telegram, converts `@mentions` inside text, and keeps **only one** active `@tag` per notification to avoid spam.
- **Body Preview (`blockquote`):** Shows trimmed issue/comment text with configurable `max_body_length`.
- **PR Comment Filtering:** Can skip `issue_comment` events that belong to Pull Requests (`ignore_pr_comments`).
- **Context Override (`override_*`):** Allows passing outputs from previous workflow steps (e.g., AI bots) when `github.event` still holds the original trigger.
- **Thread Support & i18n:** Supports Telegram Supergroup Topics and `en` / `ru` languages.
- **Safe:** Escapes HTML characters (`&`, `<`, `>`) and uses URL-encoding.

### 🚀 Supported Events

- **`issues`:** `opened`, `edited`, `deleted`, `reopened`, `closed` (_Completed_ / _Not Planned_ / _Duplicate_), `assigned`, `unassigned`, `labeled`, `unlabeled`, `milestoned`, `demilestoned`, `pinned`, `unpinned`, `locked`, `unlocked`, `transferred`, `typed`, `untyped`.
- **`issue_comment`:** `created`, `edited`, `deleted` (with optional PR comment filtering).

### 🛠 Usage

Create a workflow file in your repository, e.g., `.github/workflows/issues-tg-notify.yml`:

```yaml
name: Issues Notifier

on:
  issues:
    types:
      - opened
      - edited
      - deleted
      - closed
      - reopened
      - assigned
      - unassigned
      - labeled
      - unlabeled
      - milestoned
      - demilestoned
      - pinned
      - unpinned
      - locked
      - unlocked
      - transferred
  issue_comment:
    types:
      - created
      - edited
      - deleted

permissions:
  contents: read

# Prevents race conditions for the same issue/comment action
concurrency:
  group: issues-notify-${{ github.event_name }}-${{ github.event.issue.number }}-${{ github.event.action }}-${{ github.event.comment.id || github.event.assignee.login || github.run_id }}
  cancel-in-progress: false

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Send Notification
        uses: Val-d-emar/telegram-issues-notifications@v1
        with:
          bot_token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          chat_id: ${{ secrets.TELEGRAM_CHAT_ID }}
          # message_thread_id: "12345" # Optional: for topic groups
          user_map: ${{ secrets.TELEGRAM_USER_MAP }}
          ignore_bots: "true"
          ignore_pr_comments: "true"
          language: "en"
```

🤖 Combining with AI bots (override_*)
When an AI helper step posts a comment inside a workflow, github.event still contains the original trigger. Pass the step outputs via override_*:

```yaml
- name: Notify AI Reply in Telegram
        if: steps.ai.outputs.executed == 'true' && steps.ai.outputs.status == 'success'
        uses: Val-d-emar/telegram-issues-notifications@v1
        with:
          bot_token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          chat_id: ${{ secrets.TELEGRAM_CHAT_ID }}
          user_map: ${{ secrets.TELEGRAM_USER_MAP }}
          language: "en"
          max_body_length: "600"
          override_event_name: "issue_comment"
          override_action: "created"
          override_actor: "AI (${{ steps.ai.outputs.provider }})"
          override_body: ${{ steps.ai.outputs.response }}
          override_url: ${{ steps.ai.outputs.comment_url }}

```

### ⚙️ Inputs


| Input                 | Required | Default | Description                                                               |
| --------------------- | -------- | ------- | ------------------------------------------------------------------------- |
| `bot_token`           | **Yes**  |         | Your Telegram Bot Token.                                                  |
| `chat_id`             | **Yes**  |         | Target chat ID (Group, Channel, or User).                                 |
| `message_thread_id`   | No       |         | Target Thread ID (if your group uses Topics).                             |
| `user_map`            | No       |         | Mapping of GitHub usernames to Telegram usernames.                        |
| `ignore_bots`         | No       | `false` | Ignore actions triggered by `[bot]` accounts.                             |
| `ignore_pr_comments`  | No       | `true`  | Ignore `issue_comment` events originating from Pull Requests.             |
| `language`            | No       | `ru`    | Notification language (`en` or `ru`).                                     |
| `max_body_length`     | No       | `300`   | Max length of issue/comment body snippet (`0` = no truncation).           |
| `override_event_name` | No       |         | Override `github.event_name` (e.g., `issue_comment`).                     |
| `override_action`     | No       |         | Override `github.event.action` (e.g., `created`).                         |
| `override_actor`      | No       |         | Override `github.actor` (e.g., `AI (deepseek)`). Automatically pings author. |
| `override_body`       | No       |         | Override issue/comment body text.                                         |
| `override_url`        | No       |         | Override target link URL (e.g., newly created bot comment `html_url`).    |                               |

### 👥 User Mapping (`user_map`)

To ping the right Telegram users (both as issue authors/assignees and via `@mentions` inside text), create a GitHub Secret (e.g., `TELEGRAM_USER_MAP`) with the following format:

```text
github_username1=telegram_username1
github_username2=@telegram_username2
```

_Note: Matching is case-insensitive. The `@` symbol for Telegram usernames is optional — the action adds it automatically when needed._

### License

This project is licensed under the [MIT License](LICENSE).

---

<a name="русский"></a>

## 🇷🇺 Русский

Простой и быстрый GitHub Action на чистом Bash для отправки уведомлений о событиях в GitHub **Issues** и **комментариях к ним** прямо в Telegram. **Никаких зависимостей и сборок на Node.js!**

### ✨ Особенности

- **Zero dependencies:** Работает мгновенно, использует только Bash и `curl`.
- **Задачи и комментарии:** Отслеживает как события `issues`, так и комментарии (`issue_comment`) с цитированием текста (`<blockquote>`) и прямой ссылкой на комментарий.
- **Умный выбор одного `@тега`:**
  - Маппит никнеймы GitHub → Telegram (`user_map`) как в шапке уведомления, так и внутри текста (`@gh_nick` → `@tg_nick`).
  - **Не тегает инициатора действия (`actor`)** — человек и так знает, что он нажал или написал.
  - Оставляет **строго не более 1 активного `@тега`** в сообщении, чтобы Telegram гарантированно доставлял push-уведомление:
    1. **Приоритет №1:** Первое `@упоминание` в тексте задачи или комментария (не равное автору действия). Последующие упоминания выводятся без `@` (`<code>nick</code>`).
    2. **Приоритет №2:** Если в тексте никого не упомянули — тегается назначенный/снятый исполнитель (для `assigned`/`unassigned`), либо **автор задачи** (если действие совершил другой человек), либо **ответственный за задачу** (если действие совершил сам автор задачи).
- **Никаких потерянных событий:** Неизвестные события или действия не прячутся через `exit 0`, а отправляются в чат с пометкой `⚠️ Неизвестное событие / действие`.
- **Фильтр комментариев PR:** Поскольку событие `issue_comment` в GitHub срабатывает и для Pull Request, их можно отфильтровать параметром `ignore_pr_comments`.
- **Игнорирование ботов:** Опционально пропускает действия от `[bot]`-аккаунтов (например, `dependabot`).
- **Поддержка топиков (Threads):** Умеет отправлять сообщения в конкретные ветки супергрупп (`message_thread_id`).
- **i18n:** Поддерживает русский (`ru`) и английский (`en`) языки.
- **Безопасность:** Экранирует HTML-символы (`&`, `<`, `>`, `"`) и использует URL-encoding, поэтому спецсимволы, кавычки, обратные слэши и переносы строк в тексте не сломают отправку.
- **Переопределение контекста (`override_*`):** Позволяет отправлять ответы AI-ботов и результаты предыдущих шагов workflow поверх исходного `github.event`.
- **Превью текста (`blockquote`):** Показывает текст задачи или комментария с настраиваемой обрезкой (`max_body_length`).

### 🚀 Поддерживаемые события

- **`issues`:**
  - `opened`, `edited`, `deleted`, `reopened`
  - `closed` (различает _Выполнено_, _Не планируется / Not Planned_ и _Дубликат_)
  - `assigned`, `unassigned`
  - `labeled`, `unlabeled`
  - `milestoned`, `demilestoned`
  - `pinned`, `unpinned`, `locked`, `unlocked`, `transferred`, `typed`, `untyped`
- **`issue_comment`:**
  - `created`, `edited`, `deleted`
- **Фолбэк:** При любом другом неизвестном событии или действии отправляет предупреждение с деталями и ссылкой.

### 🛠 Использование

Создайте файл workflow в вашем репозитории, например `.github/workflows/issues-tg-notify.yml`:

```yaml
name: Issues Notifier

on:
  issues:
    types:
      - opened
      - edited
      - deleted
      - closed
      - reopened
      - assigned
      - unassigned
      - labeled
      - unlabeled
      - milestoned
      - demilestoned
      - pinned
      - unpinned
      - locked
      - unlocked
      - transferred
  issue_comment:
    types:
      - created
      - edited
      - deleted

permissions:
  contents: read

# Защита от спама и "гонок" при параллельных событиях
concurrency:
  group: issues-notify-${{ github.event_name }}-${{ github.event.issue.number }}-${{ github.event.action }}-${{ github.event.comment.id || github.event.assignee.login || github.run_id }}
  cancel-in-progress: false

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Send Notification
        uses: Val-d-emar/telegram-issues-notifications@v1
        with:
          bot_token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          chat_id: ${{ secrets.TELEGRAM_CHAT_ID }}
          # message_thread_id: "12345" # Опционально: ID топика в форумах
          user_map: ${{ secrets.TELEGRAM_USER_MAP }}
          ignore_bots: "true"
          ignore_pr_comments: "true"
          language: "ru"
```

🤖 Комбинирование с AI-ботами (override_*)
Когда шаг с AI-ботом публикует комментарий внутри workflow, github.event всё ещё хранит исходное событие. Передайте outputs шага через параметры override_*:

```yaml
- name: Notify AI Reply in Telegram
        if: steps.ai.outputs.executed == 'true' && steps.ai.outputs.status == 'success'
        uses: Val-d-emar/telegram-issues-notifications@v1
        with:
          bot_token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          chat_id: ${{ secrets.TELEGRAM_CHAT_ID }}
          user_map: ${{ secrets.TELEGRAM_USER_MAP }}
          language: "ru"
          max_body_length: "600"
          override_event_name: "issue_comment"
          override_action: "created"
          override_actor: "AI (${{ steps.ai.outputs.provider }})"
          override_body: ${{ steps.ai.outputs.response }}
          override_url: ${{ steps.ai.outputs.comment_url }}
```

### ⚙️ Параметры (Inputs)

| Параметр              | Обязательный | По умолчанию | Описание                                                                        |
| --------------------- | ------------ | ------------ | ------------------------------------------------------------------------------- |
| `bot_token`           | **Да**       |              | Токен вашего Telegram бота.                                                     |
| `chat_id`             | **Да**       |              | ID чата (группа, канал или ЛС).                                                 |
| `message_thread_id`   | Нет          |              | ID топика (ветки), если группа в режиме форума.                                 |
| `user_map`            | Нет          |              | Маппинг никнеймов GitHub -> Telegram.                                           |
| `ignore_bots`         | Нет          | `false`      | Не отправлять уведомления, если действие совершил `[bot]`.                      |
| `ignore_pr_comments`  | Нет          | `true`       | Игнорировать `issue_comment`, оставленные в Pull Request'ах.                    |
| `language`            | Нет          | `ru`         | Язык уведомлений (`en` или `ru`).                                               |
| `max_body_length`     | Нет          | `300`        | Макс. длина превью текста (`0` = без обрезки).                                  |
| `override_event_name` | Нет          |              | Переопределить `github.event_name` (например, `issue_comment`).                 |
| `override_action`     | Нет          |              | Переопределить `github.event.action` (например, `created`).                     |
| `override_actor`      | Нет          |              | Переопределить `github.actor` (например, `AI (deepseek)`). Авто-тегнет автора.  |
| `override_body`       | Нет          |              | Переопределить текст задачи или комментария.                                    |
| `override_url`        | Нет          |              | Переопределить ссылку на объект (например, `comment_url` созданного ответа).    |                                |

### 👥 Маппинг пользователей (`user_map`)

Чтобы бот тегал нужных людей в Telegram (и в шапке уведомления, и при упоминаниях `@username` внутри текста), создайте секрет в GitHub (например, `TELEGRAM_USER_MAP`) в следующем формате:

```text
github_username1=telegram_username1
github_username2=@telegram_username2
```

_Примечание: Регистр GitHub-ника не важен. Символ `@` перед ником в Telegram писать не обязательно — скрипт добавит его автоматически там, где нужен тег._

### Лицензия

Этот проект распространяется под лицензией [MIT License](LICENSE).
