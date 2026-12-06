# 📌 Telegram Issues Notifications

[🇷🇺 Русский](#русский) | [🇬🇧 English](#english)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

<a name="english"></a>

## 🇬🇧 English

A simple, fast, and pure-Bash GitHub Action to send Telegram notifications for GitHub Issues events. **Zero dependencies, no Node.js required!**

### ✨ Features

- **Zero dependencies:** Runs instantly using pure Bash and `curl`.
- **Issues & Comments:** Tracks both `issues` lifecycle events and `issue_comment` activity with quoted previews (`<blockquote>`) and direct links to comments.
- **Smart Single-Tag Mentioning:**
  - Maps GitHub usernames (`user_map`) both in notifications and inside `@mentions` in issue/comment text.
  - **Never pings the actor** (the person who triggered the event).
  - Guarantees **at most 1 active `@mention`** per Telegram message so Telegram reliably triggers push notifications:
    1. **Priority 1:** First `@mention` inside the issue/comment body (excluding the actor). Additional mentions are rendered without `@` (`<code>nick</code>`).
    2. **Priority 2:** If there are no mentions in the body — pings the assignee (for `assigned`/`unassigned`), or the **issue author** (when someone else acts), or the **issue assignee** (when the author acts on their own issue).
- **No Silent Drops:** Unknown events or actions trigger a warning notification instead of being silently ignored.
- **PR Comment Filtering:** Can optionally ignore `issue_comment` events coming from Pull Requests (`ignore_pr_comments`).
- **Bot Ignoring:** Can ignore actions triggered by `[bot]` accounts (e.g., `dependabot`).
- **Thread Support:** Sends messages to specific topics in Telegram Supergroups (`message_thread_id`).
- **i18n:** Supports English (`en`) and Russian (`ru`).
- **Safe:** Escapes HTML characters (`&`, `<`, `>`, `"`) and uses URL-encoding so special symbols, quotes, or backslashes won't break message delivery.

### 🚀 Supported Events

- **`issues`:**
  - `opened`, `edited`, `deleted`, `reopened`
  - `closed` (distinguishes between _Completed_, _Not Planned_, and _Duplicate_)
  - `assigned`, `unassigned`
  - `labeled`, `unlabeled`
  - `milestoned`, `demilestoned`
  - `pinned`, `unpinned`, `locked`, `unlocked`, `transferred`, `typed`, `untyped`
- **`issue_comment`:**
  - `created`, `edited`, `deleted`
- **Fallback:** Any other unexpected event or action sends a `⚠️ Unknown Event / Action` notification with details and a link.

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

### ⚙️ Inputs

| Input                | Required | Default | Description                                                            |
| -------------------- | -------- | ------- | ---------------------------------------------------------------------- |
| `bot_token`          | **Yes**  |         | Your Telegram Bot Token.                                               |
| `chat_id`            | **Yes**  |         | Target chat ID (Group, Channel, or User).                              |
| `message_thread_id`  | No       |         | Target Thread ID (if your group uses Topics).                          |
| `user_map`           | No       |         | Mapping of GitHub usernames to Telegram usernames (`gh_user=tg_user`). |
| `ignore_bots`        | No       | `false` | Do not send notifications if the actor is a `[bot]` account.           |
| `ignore_pr_comments` | No       | `true`  | Ignore `issue_comment` events originating from Pull Requests.          |
| `language`           | No       | `ru`    | Notification language (`en` or `ru`).                                  |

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

### ⚙️ Параметры (Inputs)

| Параметр             | Обязательный | По умолчанию | Описание                                                           |
| -------------------- | ------------ | ------------ | ------------------------------------------------------------------ |
| `bot_token`          | **Да**       |              | Токен вашего Telegram-бота.                                        |
| `chat_id`            | **Да**       |              | ID чата (группа, канал или ЛС).                                    |
| `message_thread_id`  | Нет          |              | ID топика (ветки), если группа в режиме форума.                    |
| `user_map`           | Нет          |              | Маппинг никнеймов GitHub -> Telegram (`gh_user=tg_user`).          |
| `ignore_bots`        | Нет          | `false`      | Не отправлять уведомления, если действие совершил `[bot]`-аккаунт. |
| `ignore_pr_comments` | Нет          | `true`       | Игнорировать события `issue_comment`, относящиеся к Pull Request.  |
| `language`           | Нет          | `ru`         | Язык уведомлений (`en` или `ru`).                                  |

### 👥 Маппинг пользователей (`user_map`)

Чтобы бот тегал нужных людей в Telegram (и в шапке уведомления, и при упоминаниях `@username` внутри текста), создайте секрет в GitHub (например, `TELEGRAM_USER_MAP`) в следующем формате:

```text
github_username1=telegram_username1
github_username2=@telegram_username2
```

_Примечание: Регистр GitHub-ника не важен. Символ `@` перед ником в Telegram писать не обязательно — скрипт добавит его автоматически там, где нужен тег._

### Лицензия

Этот проект распространяется под лицензией [MIT License](LICENSE).
