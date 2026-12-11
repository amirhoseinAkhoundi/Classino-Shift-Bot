# 🎓 Classino Shift Bot

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/License-Private-red?style=for-the-badge" alt="License">
</p>

<p align="center">
  <strong>Smart shift & schedule management bot for Classino</strong><br>
  Automates daily operations, staff coordination, teacher notifications, and studio tracking — all inside Telegram.
</p>

---

## ✨ Features

| Category | Capabilities |
|----------|-------------|
| **Schedule Parsing** | Automatically detects and stores multi-day shift plans from Telegram messages |
| **Role-Based Access** | Fine-grained permissions for Admins, Supervisors, Shift Managers, Bot Managers, Company Managers & Teachers |
| **Daily Notifications** | Automatic schedule reminders at 04:00 Tehran time (toggleable per user) |
| **Teacher Management** | Link teachers to groups, register Telegram IDs, assign supervisors, manage online status |
| **Studio Tracking** | Usage reports by current week, current Persian month, or full period |
| **Staff Panel** | Add / edit / delete personnel directly from the bot (synced with `staff.csv`) |
| **Help & Support** | “I have a problem” and “Who can help?” flows with OPS group integration |
| **Smart Date Handling** | Maps weekdays to nearest future dates in Tehran timezone with editable overrides |

---

## 🚀 Quick Start

### 1. Clone & Setup

```bash
git clone https://github.com/amirhoseinAkhoundi/Classino-Shift-Bot.git
cd Classino-Shift-Bot

python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` and fill in the required values:

| Variable | Description |
|----------|-------------|
| `BOT_TOKEN` | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `GROUP_CHAT_ID` | Main schedule group chat ID |
| `OPS_GROUP_ID` | Optional separate group for problem/help messages |
| `OWNER_TELEGRAM_ID` | Owner’s numeric Telegram ID (full admin panel access) |
| `SCHEDULE_SENDER_IDS` | Comma-separated IDs allowed to post schedules (or leave empty) |
| `SCHEDULE_ROLES` | Roles allowed to post schedules when `SCHEDULE_SENDER_IDS` is empty |
| `MIN_PARSED_LINES` | Minimum valid lines for a message to be treated as a schedule |
| `DB_PATH` | Path to SQLite database (default: `data/bot.db`) |

### 3. Prepare Staff Data

Create `data/staff.csv` with the following columns:

```csv
name,phone,role,supervisor
وحید,09120000001,shift_manager,
سهیل,09120000002,supervisor,
علی,09120000003,admin,سهیل
```

**Column rules:**
- `name` — Must match the exact name used in schedule messages
- `role` — One of: `shift_manager` · `supervisor` · `admin` · `bot_manager` · `company_manager`
- `supervisor` — Exact name of the person’s supervisor (required for team members)

> The bot automatically imports `staff.csv` into the database on every startup.

### 4. Run Tests & Start

```bash
python -m pytest -q          # All tests should pass
python bot.py
```

---

## ⚙️ Group Setup Checklist

1. In [@BotFather](https://t.me/BotFather): set `/setprivacy` → **Disable** (or make the bot a group admin).
2. Add the bot to the schedule group → send `/chatid` → put the number in `GROUP_CHAT_ID` → restart the bot.
3. The schedule sender must send `/myid` in private chat with the bot and add their ID to `SCHEDULE_SENDER_IDS`.
4. Every staff member: `/start` → share phone number → confirm identity.
5. Owner registers teachers in the **Teacher Management** panel and assigns supervisors + phone numbers.
6. Add the bot to each teacher’s group → authorized supervisor or bot manager runs `/linkteacher <TeacherName>`.
7. To enable direct teacher mentions: reply to a teacher’s message and run `/registerteacher`.
8. (Optional) Set `OPS_GROUP_ID` for a dedicated problem/help channel.

**Recommended BotFather group commands:**

```text
chatid - Show group chat ID
linkteacher - Link group to a teacher
registerteacher - Register teacher's Telegram ID
```

> You can also test schedule parsing by sending (and editing) schedule text directly in private chat with the bot.

---

## 👥 Roles & Permissions

| Role | Key Capabilities |
|------|------------------|
| **Teacher** | View own classes, see assigned admins & contact info, toggle daily notifications |
| **Admin** | `/my` `/today` `/tomorrow`, “I have a problem”, “Who can help?” |
| **Supervisor** | Everything above + `/team` `/person` `/class` `/day` `/free` `/staff` `/notify_teachers` `/linkteacher` `/groups` |
| **Shift Manager** | Full access + Staff Management panel |
| **Bot Manager** | Combined admin + shift manager powers + full studio reports + mode switching |
| **Company Manager** | Full today’s schedule, teacher search, teacher phone lookup (no shift planning) |
| **Owner** | All panels including Shift Date Correction, Teacher Management, Studio Management |

**Notes:**
- Daily notifications are enabled by default and can be toggled via the 🔔 button.
- Schedules are saved and distributed automatically upon receipt (no manual approval needed).
- Bot Managers can switch to “Admin view” to see only their own supervised scope.
- Legacy roles `observer` → `supervisor` and `database_admin` → `bot_manager` are migrated automatically.

---

## 🛠️ Project Structure

```text
Classino-Shift-Bot/
├── bot.py                  # Entry point
├── app.py                  # Application bootstrap
├── config.py               # Configuration loader
├── db.py                   # Database layer (SQLite)
├── schedule_parser.py      # Schedule text parser
├── analysis.py             # Reporting & analytics
├── reports.py              # Studio & usage reports
├── daily_notifications.py  # Scheduled morning alerts
├── h_*.py                  # Feature handlers (admin, staff, teachers, etc.)
├── data/                   # Runtime data (CSV, DB, logs)
├── deploy/                 # Systemd service file
├── scripts/                # Backup & utility scripts
├── tests/                  # Pytest suite
├── .env.example
└── requirements.txt
```

---

## 📦 Dependencies

```text
pyTelegramBotAPI >= 4.20
requests[socks]
python-dotenv >= 1.0
openpyxl >= 3.1
tzdata
pytest >= 8.0
```

---

## 🖥️ Production Deployment (Linux)

```bash
# Install service
sudo cp deploy/classino-bot.service /etc/systemd/system/
sudo systemctl enable --now classino-bot

# Update
git pull
sudo systemctl restart classino-bot

# Daily backup (recommended)
# Add scripts/backup.sh to crontab
```

**Important files ignored by Git:**
- `.env`
- `data/staff.csv`
- Database & backup files

---

## 💡 Tips & Behavior Notes

- Each schedule message can cover one or more days. Empty days are shifted to the next matching weekday.
- Editing a schedule message keeps the original stored dates and only notifies affected people.
- Dates are resolved relative to the message send time in **Asia/Tehran** and displayed as e.g. “Friday 24 Mehr”.
- New teacher/studio names are auto-detected and stored; correct multi-part names via the management panels if needed.
- Online teachers have no assigned studio.
- Helpers who already have a class are hidden as available helpers 30 minutes before until 30 minutes after that class.
- Past days appear with strikethrough in reports.
- Studio → Building mapping lives in `data/studio_buildings.txt`.
- Logs are written to `data/bot.log`.

---

## 📄 License

This project is private and intended for internal use at Classino.

---

<p align="center">
  Made with ❤️ for Classino operations team
</p>
