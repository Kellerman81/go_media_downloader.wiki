# Notification Configuration

Notifications tell you when a release was sent to a client, a file was organized or upgraded, or something was added to a list or the database. A `[[notification]]` entry describes **how** a message is delivered; **which events** send **what text** is configured per media group (see [Notification Events](#notification-events)).

## General Parameters

| Parameter | Used by | Description |
|---|---|---|
| **name** | all | Unique name, referenced by `template_notification` in media groups |
| **type** | all | Notification type (see below) |
| **apikey** | most services | API key / token of the service |
| **recipient** | pushover, telegram, ntfy, join, pushcut, pushsafer, signal | Who receives it - meaning depends on the type |
| **sender** | signal | Registered phone number on the signal-cli-rest-api server |
| **server_url** | gotify, apprise, discord, slack, ntfy, webhook, signal, mailgun | Server, webhook or API URL |
| **apprise_urls** | apprise | Comma-separated Apprise URLs |
| **output_to** | csv | CSV file path |
| **command** | exec | Program to run |
| **smtp_server**, **smtp_port**, **smtp_username**, **smtp_password** | sendmail | SMTP connection (port default 587, STARTTLS) |
| **smtp_from_email**, **smtp_to_email** | sendmail, mailgun, sendgrid | Sender and recipient address |

Notification entries have no `enabled` switch - an entry is used as soon as a media group references it.

## Supported Notification Types

| Type | Service | Settings |
|---|---|---|
| `csv` | Append a line to a CSV file | `output_to` |
| `pushover` | [Pushover](https://pushover.net) | `apikey` = application token, `recipient` = user or group key |
| `gotify` | [Gotify](https://gotify.net) (self-hosted) | `server_url`, `apikey` = application token |
| `pushbullet` | [Pushbullet](https://www.pushbullet.com) | `apikey` = access token |
| `apprise` | [Apprise API](https://github.com/caronc/apprise-api) server | `server_url`, `apprise_urls` |
| `sendmail` | Email via SMTP | `smtp_*` fields |
| `discord` | Discord webhook ¹ | `server_url` = webhook URL |
| `slack` | Slack incoming webhook ¹ | `server_url` = webhook URL |
| `telegram` | Telegram bot ¹ | `apikey` = bot token, `recipient` = chat, group or channel ID |
| `ntfy` | [ntfy](https://ntfy.sh) | `recipient` = topic, `server_url` = server (default `https://ntfy.sh`), `apikey` = optional access token or `user:password` |
| `webhook` | JSON POST to any URL ¹ | `server_url` (`user:pass@` in the URL for basic auth) |
| `join` | [Join](https://joaoapps.com/join/) ¹ | `apikey`, `recipient` = comma-separated device IDs (empty = all) |
| `prowl` | [Prowl](https://www.prowlapp.com) ¹ | `apikey` |
| `pushcut` | [Pushcut](https://www.pushcut.io) ¹ | `apikey`, `recipient` = name of the notification defined in the app |
| `pushsafer` | [Pushsafer](https://www.pushsafer.com) ¹ | `apikey` = private key, `recipient` = device or group ID (empty = all) |
| `simplepush` | [Simplepush](https://simplepush.io) ¹ | `apikey` = key |
| `signal` | [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) ¹ | `server_url`, `sender`, `recipient` = number or group ID |
| `mailgun` | Mailgun email ¹ | `apikey`, `smtp_from_email`, `smtp_to_email`; `server_url` = API base for the EU region |
| `sendgrid` | SendGrid email ¹ | `apikey`, `smtp_from_email`, `smtp_to_email` |
| `exec` | Run a program | `command` |

¹ Implemented from the service's API but not yet tested against the real service. ntfy was tested against its Docker image.

## Examples

### CSV

```toml
[[notification]]
name = "csv_log"
type = "csv"
output_to = "./logs/downloads.csv"
```

The line written is the rendered `message` of the media group's notification (e.g. `{{.Time}};{{.Title}};{{.Imdb}}`).

### Pushover

```toml
[[notification]]
name = "pushover"
type = "pushover"
apikey = "your_app_token"
recipient = "your_user_key"
```

Pushover allows about 10,000 messages per month on the free tier.

### Gotify

```toml
[[notification]]
name = "gotify"
type = "gotify"
server_url = "https://gotify.example.com"
apikey = "your_app_token"
```

### Pushbullet

```toml
[[notification]]
name = "pushbullet"
type = "pushbullet"
apikey = "your_access_token"
```

### Apprise

Needs an [Apprise API](https://github.com/caronc/apprise-api) server; the URLs select the services (Discord, Teams, Matrix, ...).

```toml
[[notification]]
name = "apprise"
type = "apprise"
server_url = "http://apprise:8000"
apprise_urls = "discord://webhook_id/webhook_token,tgram://bot_token/chat_id"
```

### Email (SMTP)

```toml
[[notification]]
name = "mail"
type = "sendmail"
smtp_server = "smtp.example.com"
smtp_port = "587"
smtp_username = "downloader@example.com"
smtp_password = "secret"
smtp_from_email = "downloader@example.com"
smtp_to_email = "me@example.com"
```

Leave `smtp_username`/`smtp_password` empty for a server without authentication. The title becomes the subject.

### Discord / Slack

```toml
[[notification]]
name = "discord"
type = "discord"
server_url = "https://discord.com/api/webhooks/1234567890/abcdef"

[[notification]]
name = "slack"
type = "slack"
server_url = "https://hooks.slack.com/services/T000/B000/XXXX"
```

### Telegram

Create a bot with @BotFather; the chat ID of a user, group or channel is the recipient.

```toml
[[notification]]
name = "telegram"
type = "telegram"
apikey = "123456:ABC-your-bot-token"
recipient = "-1001234567890"
```

### ntfy

```toml
[[notification]]
name = "ntfy"
type = "ntfy"
server_url = "https://ntfy.example.com"   # empty = https://ntfy.sh
recipient = "media-downloads"              # topic
apikey = "tk_your_token"                   # optional, or "user:password"
```

### Webhook

Posts a JSON document to the URL:

```json
{"eventType": "Notification", "title": "...", "message": "...", "timestamp": "2026-11-09T08:00:00Z"}
```

`eventType` is `Test` for the connection test.

```toml
[[notification]]
name = "webhook"
type = "webhook"
server_url = "https://user:pass@example.com/hooks/media"
```

### Signal

Needs a [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api) server with a registered number.

```toml
[[notification]]
name = "signal"
type = "signal"
server_url = "http://signal-api:8080"
sender = "+4915112345678"
recipient = "+4915187654321"
```

### Join, Prowl, Pushcut, Pushsafer, Simplepush

```toml
[[notification]]
name = "join"
type = "join"
apikey = "your_api_key"
recipient = ""                 # device IDs, empty = all devices

[[notification]]
name = "prowl"
type = "prowl"
apikey = "your_api_key"

[[notification]]
name = "pushcut"
type = "pushcut"
apikey = "your_api_key"
recipient = "Downloads"        # notification name in the Pushcut app

[[notification]]
name = "pushsafer"
type = "pushsafer"
apikey = "your_private_key"
recipient = ""                 # device or group ID, empty = all

[[notification]]
name = "simplepush"
type = "simplepush"
apikey = "your_key"
```

### Mailgun / SendGrid

```toml
[[notification]]
name = "mailgun"
type = "mailgun"
apikey = "key-xxxx"
server_url = "https://api.eu.mailgun.net/v3/mg.example.com"   # EU region; empty for US
smtp_from_email = "downloader@mg.example.com"
smtp_to_email = "me@example.com"

[[notification]]
name = "sendgrid"
type = "sendgrid"
apikey = "SG.xxxx"
smtp_from_email = "downloader@example.com"
smtp_to_email = "me@example.com"
```

### Exec (run a program)

Runs a program on the server for every notification - for scripts, home automation or anything not supported directly.

```toml
[[notification]]
name = "script"
type = "exec"
command = "/config/scripts/notify.sh"
```

* The program is started **directly, not through a shell**. Title and message are its two arguments and are also set as the environment variables `GMD_TITLE` and `GMD_MESSAGE`.
* A non-zero exit code or a run longer than 60 seconds counts as a failed notification.
* Anyone who can edit the configuration can run programs on the server with it - protect the web interface accordingly.

Example script:

```sh
#!/bin/sh
echo "$(date) $GMD_TITLE: $GMD_MESSAGE" >> /config/logs/notify.log
```

## Notification Events

Which notification is sent for which event, and with which text, is configured in the media group with `[[media.<type>.notification]]` entries:

| Event | When |
|---|---|
| `added_download` | A release was sent to a download client |
| `added_data` | A file was organized into the library without replacing anything |
| `upgraded_data` | An organized file replaced older files |
| `added_to_list` | An entry was added to one of the group's lists (list import, `add_found`, manual add in the web interface) |
| `added_to_db` | A new movie/series/book/audiobook/album row was created in the database |

```toml
[[media.movies]]
name = "EN"
# ...

  [[media.movies.notification]]
  template_notification = "pushover"
  event = "added_data"
  title = "New movie in {{.Configuration}}"
  message = "{{.Title}} ({{.Year}}) - {{.Targetpath}}"

  [[media.movies.notification]]
  template_notification = "telegram"
  event = "added_to_list"
  title = "Added to {{.List}}"
  message = "{{.Title}} ({{.Year}}) {{.Imdb}}"
```

`title` and `message` are Go templates; the available fields depend on the event. See [Groups - Notification Templates](Groups#notification-templates) for the full list.

A large first list import can raise many `added_to_list` / `added_to_db` events. Notifications are sent from a queue of up to 1000 messages; further ones are dropped with a warning in the log.

## Testing Notifications

* The notification configuration page (`/api/admin/config/notifications`) has a **Test** button per entry that sends a test message with the entered settings.
* **Notification Test** (`/api/admin/pushovertest`) sends a custom title/message through any configured notification.

## Tips

1. Use `csv` next to a push service to keep a complete record
2. Use different notifications per event, e.g. push for `upgraded_data`, CSV for everything
3. Use `exec` or `webhook` to integrate services that are not supported directly
