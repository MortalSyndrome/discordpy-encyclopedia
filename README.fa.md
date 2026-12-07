<div dir="rtl">

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![discord.py](https://img.shields.io/badge/discord.py-2.7.1-5865F2)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-maintained-brightgreen)
![Version](https://img.shields.io/badge/version-2.0.0-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

---

# 📘 دانشنامه و چیت‌شیت نهایی `discord.py` — **نسخه ۲.۰**

**[English](./README.md)** · فارسی

> **مرجع کامل و قطعی برای `discord.py` نسخه v2.7.1 — تمام APIها، رویدادها (Event)، کلاس‌ها و قابلیت‌ها به زبان ساده توضیح داده شده‌اند و برای هر مفهوم یک مثال قابل اجرا آورده شده است.**  
> *به گونه‌ای نوشته شده که یک مبتدیِ کامل بتواند یک بار آن را بخواند، مثال‌ها را تمرین کند و یک بات آماده‌ی Production بسازد.*

---

## 📑 فهرست مطالب

**بخش اول — مبانی**
1.  [مقدمه، نصب و راه‌اندازی پروژه](#1-مقدمه-نصب-و-راهاندازی-پروژه)
2.  [Intentها — ماتریس کامل](#2-intentها--ماتریس-کامل)
3.  [Client در برابر Bot در برابر AutoShardedBot](#3-client-در-برابر-bot-در-برابر-autoshardedbot)

**بخش دوم — API هسته**<br>
4.  [اطلاعات اپلیکیشن، تیم‌ها و PartialAppInfo](#4-اطلاعات-اپلیکیشن-تیمها-و-partialappinfo)<br>
5.  [Guild — تمام متدها و Attributeها](#5-guild--تمام-متدها-و-attributeها)<br>
6.  [Member و User — تمام متدها و Attributeها](#6-member-و-user--تمام-متدها-و-attributeها)<br>
7.  [کانال‌ها — متنی، صوتی، دسته‌بندی، Thread، Forum، Stage](#7-کانالها--متنی-صوتی-دستهبندی-thread-forum-stage)<br>
8.  [Message، Attachment، Reaction و Poll](#8-message-attachment-reaction-و-poll)<br>
9.  [Embedها — مرجع کامل](#9-embedها--مرجع-کامل)<br>
10. [کامپوننت‌های UI — دکمه، سلکت، View و Modal](#10-کامپوننتهای-ui--دکمه-سلکت-view-و-modal)<br>

**بخش سوم — API پیشرفته**<br>
11. [دستورهای اپلیکیشن (Slash، Context Menu، Autocomplete)](#11-دستورهای-اپلیکیشن-slash-context-menu-autocomplete)<br>
12. [Interactionها — Response، Followup و Original Response](#12-interactionها--response-followup-و-original-response)<br>
13. [Permissionها، Roleها، Timeout و Audit Log](#13-permissionها-roleها-timeout-و-audit-log)<br>
14. [AutoMod — Ruleها، Triggerها و Actionها](#14-automod--ruleها-triggerها-و-actionها)<br>
15. [رویدادهای زمان‌بندی‌شده (Scheduled Events)](#15-رویدادهای-زمانبندیشده-scheduled-events)<br>
16. [Sticker، Emoji و Integration](#16-sticker-emoji-و-integration)<br>
17. [Webhook و WebhookMessage](#17-webhook-و-webhookmessage)<br>
18. [صدا (Voice) — VoiceClient، Audio Source و Stage Channel](#18-صدا-voice--voiceclient-audio-source-و-stage-channel)<br>

**بخش چهارم — رویدادها و زمان‌بندی**<br>
19. [مرجع کامل رویدادها (بیش از ۱۰۰ رویداد)](#19-مرجع-کامل-رویدادها-بیش-از-۱۰۰-رویداد)<br>
20. [رویدادهای Raw — فهرست کامل](#20-رویدادهای-raw--فهرست-کامل)<br>
21. [Presence، Status و Activity — همه‌ی نوع‌ها](#21-presence-status-و-activity--همهی-نوعها)<br>
22. [Taskهای پس‌زمینه — `discord.ext.tasks`](#22-taskهای-پسزمینه--discordexttasks)<br>

**بخش پنجم — Production**<br>
23. [Cog و Extension](#23-cog-و-extension)<br>
24. [مدیریت خطا و سلسله‌مراتب Exceptionها](#24-مدیریت-خطا-و-سلسلهمراتب-exceptionها)<br>
25. [Rate Limit، Sharding و Logging](#25-rate-limit-sharding-و-logging)<br>
26. [بهترین روش‌ها و امنیت](#26-بهترین-روشها-و-امنیت)<br>
27. [عیب‌یابی — ۲۵ خطای رایج](#27-عیبیابی--۲۵-خطای-رایج)<br>
28. [پروژه‌ی کامل قابل اجرا — «Studio Bot»](#28-پروژهی-کامل-قابل-اجرا--studio-bot)<br>
29. [چیت‌شیت جامع](#29-چیتشیت-جامع)<br>

---

# بخش اول — مبانی

## 1. مقدمه، نصب و راه‌اندازی پروژه

`discord.py` یک **کتابخانه‌ی Pythonic و async-first** برای کار با API دیسکورد است. **نسخه‌ی پایدار فعلی v2.7.1** (منتشرشده در دسامبر ۲۰۲۵) است و سری 2.x تنها سری پشتیبانی‌شده محسوب می‌شود. نسخه‌ی 1.x رسماً منسوخ (deprecated) شده است.

### 1.1 نصب

```bash
# نصب استاندارد
pip install discord.py

# با پشتیبانی صدا (نیاز به FFmpeg روی سیستم دارید)
pip install discord.py[voice]

# پکیج‌های کمکی پیشنهادی
pip install python-dotenv aiohttp
```

> **پیش‌نیاز:** پایتون **۳.۸ یا جدیدتر** (پیشنهاد: ۳.۱۱+).

### 1.2 ساختار پیشنهادی پروژه

```
my-bot/
├── .env                  ← اطلاعات حساس (هرگز commit نکنید)
├── .gitignore
├── requirements.txt
├── main.py               ← نقطه‌ی ورود برنامه
├── config.py             ← ثابت‌ها / IDها
├── cogs/
│   ├── __init__.py
│   ├── general.py
│   ├── moderation.py
│   └── events.py
├── utils/
│   ├── __init__.py
│   └── helpers.py
└── data/
    └── bot.db            ← SQLite / اختیاری
```

### 1.3 حداقل بات قابل اجرا (سبک v2.7)

```python
# main.py
import discord
from discord.ext import commands
import os
from dotenv import load_dotenv

load_dotenv()

intents = discord.Intents.default()
intents.message_content = True
intents.members = True

bot = commands.Bot(command_prefix="!", intents=intents)

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user} (ID: {bot.user.id})")

@bot.command()
async def ping(ctx: commands.Context):
    await ctx.send("Pong!")

if __name__ == "__main__":
    bot.run(os.getenv("DISCORD_TOKEN"))
```

---

## 2. Intentها — ماتریس کامل

Intentها یک **bitmask** هستند که به دیسکورد می‌گویند بات شما مشترک کدام گروه از رویدادهاست. از نسخه‌ی v2.0 به بعد، **دادن `intents` اجباری است** — ساخت `discord.Client()` بدون intents خطای `TypeError` می‌دهد.

### 2.1 همه‌ی فلگ‌های Intent

| فلگ Intent | نوع | رویدادهایی که فعال می‌کند | Privileged؟ |
|---|---|---|---|
| `guilds` | استاندارد | `on_guild_*`، کانال‌ها، رول‌ها، تردها | خیر |
| `members` | **ویژه (Privileged)** | `on_member_join/remove/update` | **بله** |
| `moderation` | استاندارد | `on_member_ban/unban` | خیر |
| `emojis` | استاندارد | `on_guild_emojis_update` | خیر |
| `stickers` | استاندارد | `on_guild_stickers_update` | خیر |
| `integrations` | استاندارد | `on_integration_*` | خیر |
| `webhooks` | استاندارد | `on_webhooks_update` | خیر |
| `invites` | استاندارد | `on_invite_create/delete` | خیر |
| `voice_states` | استاندارد | `on_voice_state_update` | خیر |
| `presences` | **ویژه (Privileged)** | `on_presence_update`، فعالیت اعضا | **بله** |
| `messages` | استاندارد | `on_message`، `on_message_*` | خیر |
| `guild_messages` | استاندارد | پیام‌های فقط داخل سرور | خیر |
| `dm_messages` | استاندارد | پیام‌های DM | خیر |
| `reactions` | استاندارد | `on_reaction_*` | خیر |
| `typing` | استاندارد | `on_typing` | خیر |
| `message_content` | **ویژه (Privileged)** | `message.content`، embedها، attachmentها | **بله** |
| `auto_moderation` | استاندارد | `on_automod_rule_*` | خیر |
| `auto_moderation_configuration` | استاندارد | رویدادهای اجرای AutoMod | خیر |
| `auto_moderation_execution` | استاندارد | `on_automod_action` | خیر |
| `scheduled_events` | استاندارد | `on_scheduled_event_*` | خیر |
| `poll` | استاندارد | `on_poll_vote_*` | خیر |

### 2.2 تنظیم صحیح Intentها

```python
# فقط برای توسعه — همه چیز را فعال می‌کند (این حالت را دیپلوی نکنید)
intents = discord.Intents.all()

# حالت Production — فقط همان‌هایی که نیاز دارید را فعال کنید
intents = discord.Intents.default()          # همه‌ی intentهای استاندارد
intents.message_content = True               # privileged
intents.members = True                       # privileged
intents.presences = True                     # privileged
intents.guild_messages = True
intents.dm_messages = True
intents.reactions = True
intents.voice_states = True
intents.auto_moderation_execution = True
intents.scheduled_events = True
```

> **قانون طلایی:** سه **intent ویژه** (`message_content`، `members`، `presences`) باید **قبل از اجرا** در Discord Developer Portal → اپ شما → **Bot** → بخش *Privileged Gateway Intents* هم فعال شده باشند؛ وگرنه بات آن رویدادها را دریافت نمی‌کند.

---

## 3. Client در برابر Bot در برابر AutoShardedBot

| کلاس | دستور Prefix | دستور Slash | Sharding | چه زمانی استفاده شود |
|---|---|---|---|---|
| `discord.Client` | ❌ | ✅ | دستی | بات‌های رویدادمحور یا فقط اسلش |
| `commands.Bot` | ✅ | ✅ | دستی | بات‌های کلاسیک با prefix |
| `discord.AutoShardedClient` | ❌ | ✅ | ✅ خودکار | بات‌های بزرگ فقط رویدادی (۲۵۰۰+ سرور) |
| `commands.AutoShardedBot` | ✅ | ✅ | ✅ خودکار | بات‌های بزرگ دستوری (۲۵۰۰+ سرور) |

```python
# بات Auto-sharded — کتابخانه خودش تعداد shard پیشنهادی را از دیسکورد می‌گیرد
bot = commands.AutoShardedBot(command_prefix="!", intents=intents)

# تعداد shard دستی (پیشرفته)
bot = commands.AutoShardedBot(shard_count=10, command_prefix="!", intents=intents)
```

> **چه زمانی Shard لازم است؟** وقتی بات به **۲۵۰۰ سرور** برسد، دیسکورد sharding را الزام می‌کند. `AutoShardedBot` این موضوع را شفاف مدیریت می‌کند و نیازی به محاسبه‌ی دستی ندارید.

### 3.1 اعضای مهم `Client`

| عضو | نوع | کاربرد |
|---|---|---|
| `client.user` | `ClientUser` | کاربرِ خود بات |
| `client.application_id` | `int` | شناسه (snowflake) اپلیکیشن |
| `client.guilds` | `list[Guild]` | سرورهای کش‌شده |
| `client.users` | `list[User]` | کاربران کش‌شده |
| `client.latency` | `float` | تأخیر وب‌سوکت |
| `client.is_ready()` | `bool` | وضعیت آماده بودن |
| `await client.fetch_user(id)` | `User` | دریافت از API |
| `await client.fetch_guild(id)` | `Guild` | دریافت از API |
| `await client.fetch_channel(id)` | `Channel` | دریافت از API |
| `client.get_guild(id)` | `Guild \| None` | جست‌وجو در کش |
| `client.get_channel(id)` | `Channel \| None` | جست‌وجو در کش |
| `await client.change_presence(...)` | coroutine | تغییر وضعیت/Presence |

### 3.2 امکانات اضافه‌ی `commands.Bot`

| عضو | کاربرد |
|---|---|
| `bot.tree` | `CommandTree` برای sync کردن دستورات اسلش |
| `@bot.command()` | تعریف دستور prefix |
| `@bot.hybrid_command()` | دستور هم prefix و هم slash |
| `bot.add_cog(cog)` / `await bot.add_cog(cog)` | ثبت Cog |
| `await bot.load_extension("cogs.x")` | بارگذاری Extension |
| `await bot.tree.sync()` | ارسال دستورات اسلش به دیسکورد |

---

# بخش دوم — API هسته

## 4. اطلاعات اپلیکیشن، تیم‌ها و PartialAppInfo

کلاس `discord.AppInfo` اطلاعات اپلیکیشن شما را نگه می‌دارد. کلاس `discord.Team` هم برای اپلیکیشن‌هایی استفاده می‌شود که مالکیت تیمی دارند.

| کلاس | Attributeهای مهم |
|---|---|
| `AppInfo` | `id`, `name`, `description`, `bot_public`, `bot_require_code_grant`, `owner`, `team`, `icon`, `flags`, `install_params` |
| `PartialAppInfo` | زیرمجموعه‌ی کوچک‌تری که در Interactionها استفاده می‌شود |
| `Team` | `id`, `name`, `owner_id`, `members`, `icon` |
| `TeamMember` | `membership_state`, `team_id`, `user`, `role` |
| `AppInstallParams` | `scopes`, `permissions` — پیش‌فرض‌های نصب توسط کاربر |

```python
info = await bot.application_info()
print(info.name, info.owner, info.team)
```

---

## 5. Guild — تمام متدها و Attributeها

### 5.1 Attributeها

| Attribute | نوع | توضیح |
|---|---|---|
| `id` | `int` | شناسه Snowflake |
| `name` | `str` | نام سرور |
| `owner_id` | `int` | شناسه کاربر مالک |
| `owner` | `Member \| None` | مالک (اگر در کش باشد) |
| `member_count` | `int` | تعداد تقریبی اعضا |
| `members` | `list[Member]` | اعضای کش‌شده |
| `channels` | `list[GuildChannel]` | همه‌ی کانال‌ها |
| `text_channels` | `list[TextChannel]` | کانال‌های متنی |
| `voice_channels` | `list[VoiceChannel]` | کانال‌های صوتی |
| `stage_channels` | `list[StageChannel]` | کانال‌های استیج |
| `forum_channels` | `list[ForumChannel]` | کانال‌های فروم |
| `categories` | `list[CategoryChannel]` | دسته‌بندی‌ها |
| `threads` | `list[Thread]` | تردهای فعال |
| `roles` | `list[Role]` | رول‌ها (از پایین به بالا) |
| `emojis` | `list[Emoji]` | ایموجی‌های سفارشی |
| `stickers` | `list[GuildSticker]` | استیکرهای سرور |
| `me` | `Member` | آبجکت Memberِ خود بات |
| `icon` | `Asset \| None` | آیکن سرور |
| `banner` | `Asset \| None` | بنر سرور |
| `created_at` | `datetime` | زمان ساخت |
| `premium_tier` | `int` | سطح بوست (۰ تا ۳) |
| `premium_subscription_count` | `int` | تعداد بوست |
| `afk_channel` | `VoiceChannel \| None` | کانال AFK |
| `system_channel` | `TextChannel \| None` | کانال پیام‌های سیستمی |
| `rules_channel` | `TextChannel \| None` | کانال قوانین |
| `public_updates_channel` | `TextChannel \| None` | کانال آپدیت‌های مود |
| `verification_level` | `VerificationLevel` | سطح احراز |
| `explicit_content_filter` | `ContentFilter` | فیلتر محتوای صریح |
| `mfa_level` | `MFALevel` | الزام 2FA برای مودها |
| `features` | `list[str]` | قابلیت‌های فعال سرور |
| `vanity_url_code` | `str \| None` | کد لینک Vanity |

### 5.2 متدها

| متد | توضیح |
|---|---|
| `await guild.edit(...)` | ویرایش تنظیمات سرور |
| `await guild.delete()` | حذف سرور (فقط مالک) |
| `await guild.create_text_channel(name, **opts)` | ساخت کانال متنی |
| `await guild.create_voice_channel(name, **opts)` | ساخت کانال صوتی |
| `await guild.create_stage_channel(name, **opts)` | ساخت کانال استیج |
| `await guild.create_forum(name, **opts)` | ساخت کانال فروم |
| `await guild.create_category(name, **opts)` | ساخت دسته‌بندی |
| `await guild.create_role(name, **opts)` | ساخت رول |
| `await guild.create_custom_emoji(name, image)` | آپلود ایموجی |
| `await guild.create_sticker(name, description, emoji, file)` | آپلود استیکر |
| `await guild.create_scheduled_event(...)` | ساخت ایونت زمان‌بندی‌شده |
| `await guild.fetch_member(id)` | گرفتن یک عضو از API |
| `await guild.fetch_members(limit=None)` | پیمایش async همه‌ی اعضا |
| `await guild.fetch_ban(user)` | گرفتن اطلاعات بن |
| `await guild.fetch_emoji(id)` / `fetch_sticker(id)` | گرفتن ایموجی/استیکر |
| `guild.get_member(id)` | جست‌وجو در کش |
| `guild.get_role(id)` | جست‌وجو در کش |
| `guild.get_channel(id)` | جست‌وجو در کش |
| `guild.bans()` | پیمایش async بن‌ها (`BanEntry`) |
| `guild.audit_logs(**filters)` | پیمایش async لاگ‌های Audit |
| `guild.query_members(query, limit=...)` | جست‌وجوی عضو از Gateway |
| `await guild.estimate_pruned_members(days=7)` | تخمین تعداد اعضای pruneشدنی |
| `await guild.prune_members(days=7, reason=...)` | حذف اعضای غیرفعال |
| `await guild.change_voice_state(...)` | تغییر وضعیت صوتی بات |
| `guild.icon.url` / `guild.banner.url` | URL فایل آیکن/بنر |

---

## 6. Member و User — تمام متدها و Attributeها

### 6.1 `User` (هویت سراسری)

| Attribute | نوع |
|---|---|
| `id` | `int` |
| `name` | `str` |
| `discriminator` | `str` |
| `global_name` | `str \| None` |
| `display_name` | `str` |
| `mention` | `str` |
| `bot` | `bool` |
| `system` | `bool` |
| `avatar` | `Asset \| None` |
| `banner` | `Asset \| None` |
| `accent_color` | `Colour \| None` |
| `created_at` | `datetime` |
| `default_avatar` | `Asset` |

| متد | توضیح |
|---|---|
| `await user.send(content=..., embed=...)` | ارسال DM به کاربر |
| `await user.create_dm()` | گرفتن/ساخت کانال DM |
| `user.mutual_guilds` | سرورهای مشترک با بات |

### 6.2 `Member` (در محدوده‌ی سرور، ارث‌بری از `User`)

| Attribute | نوع |
|---|---|
| `guild` | `Guild` |
| `nick` | `str \| None` |
| `display_name` | `str` (نیک‌نیم یا نام کاربری) |
| `roles` | `list[Role]` (به‌جز `@everyone`) |
| `top_role` | `Role` |
| `guild_permissions` | `Permissions` |
| `status` | `Status` |
| `activity` | `Activity \| None` |
| `activities` | `tuple[Activity, ...]` |
| `mobile_status` / `desktop_status` / `web_status` | `Status` |
| `joined_at` | `datetime` |
| `premium_since` | `datetime \| None` |
| `timed_out_until` | `datetime \| None` |
| `is_timed_out()` | `bool` |
| `voice` | `VoiceState \| None` |
| `flags` | `MemberFlags` |

| متد | توضیح |
|---|---|
| `await member.edit(nick=..., roles=..., voice_channel=..., timed_out_until=...)` | ویرایش عضو |
| `await member.kick(reason=...)` | کیک کردن |
| `await member.ban(reason=..., delete_message_days=...)` | بن کردن |
| `await member.unban(reason=...)` | آن‌بن |
| `await member.add_roles(*roles, reason=...)` | اضافه کردن رول |
| `await member.remove_roles(*roles, reason=...)` | حذف رول |
| `await member.timeout(until, reason=...)` | تایم‌اوت (حداکثر ۲۸ روز) |
| `await member.move_to(channel)` | جابه‌جایی در ویس |
| `await member.request_to_speak()` | درخواست صحبت در استیج |
| `await member.send(...)` | ارسال DM |
| `member.permissions_in(channel)` | پرمیشن کانال (قدیمی) |
| `channel.permissions_for(member)` | API پیشنهادی برای پرمیشن |

---

## 7. کانال‌ها — متنی، صوتی، دسته‌بندی، Thread، Forum، Stage

### 7.1 enum `ChannelType` — همه‌ی نوع‌ها

| `ChannelType` | کلاس |
|---|---|
| `text` | `TextChannel` |
| `voice` | `VoiceChannel` |
| `category` | `CategoryChannel` |
| `news` | `TextChannel` (اعلانی/Announcement) |
| `news_thread` | `Thread` |
| `public_thread` | `Thread` |
| `private_thread` | `Thread` |
| `stage_voice` | `StageChannel` |
| `forum` | `ForumChannel` |
| `dm` | `DMChannel` |
| `group` | `GroupChannel` |

### 7.2 `TextChannel` — اعضای مهم

| عضو | توضیح |
|---|---|
| `await channel.send(content=..., embed=..., view=..., file=..., stickers=...)` | ارسال پیام |
| `await channel.fetch_message(id)` | گرفتن یک پیام |
| `channel.history(limit=..., before=..., after=..., around=...)` | پیمایش async تاریخچه |
| `await channel.purge(limit=..., check=...)` | حذف گروهی پیام‌ها |
| `await channel.edit(topic=..., slowmode_delay=..., nsfw=...)` | ویرایش کانال |
| `await channel.delete(reason=...)` | حذف کانال |
| `await channel.set_permissions(target, overwrite=..., **perms)` | تنظیم پرمیشن |
| `await channel.create_thread(name=..., type=..., auto_archive_duration=...)` | ساخت ترد |
| `channel.threads` | تردهای فعال |
| `await channel.archived_threads()` | تردهای آرشیو شده |
| `channel.is_nsfw()` | بررسی NSFW بودن |
| `channel.slowmode_delay` | مدت اسلومود (ثانیه) |

### 7.3 `VoiceChannel`

| عضو | توضیح |
|---|---|
| `await channel.connect(cls=VoiceClient, self_deaf=False, self_mute=False)` | اتصال بات به ویس |
| `channel.members` | اعضای داخل ویس |
| `channel.voice_states` | نگاشت `VoiceState` |
| `await channel.edit(bitrate=..., user_limit=...)` | ویرایش |
| `channel.rtc_region` | ریجن صدا |

### 7.4 `StageChannel` — تصویر کامل

**StageChannel** یک کانال صوتی ویژه برای **رویدادهای صوتی با ساختار سخنران/مخاطب** است. در آن **سخنران‌ها** (روی استیج) و **مخاطب‌ها** (شنونده) جدا هستند. بات برای صحبت باید درخواست بدهد.

```python
# تشخیص استیج
channel = bot.get_channel(channel_id)
if isinstance(channel, discord.StageChannel):
    print("This is a stage channel:", channel.name)

# درخواست صحبت روی استیج
await member.request_to_speak()

# ویرایش session استیج (موضوع، سطح حریم خصوصی)
stage = channel.stage_instance
if stage:
    await stage.edit(topic="Q&A with the devs", privacy_level=discord.StagePrivacyLevel.public)

# یک stage instance شامل:
#   id, guild, channel, topic, privacy_level, discoverable_disabled
```

> **`StageInstance`** نماینده‌ی *جلسه‌ی زنده* داخل استیج است (نه خود کانال). می‌توانید با `guild.get_stage_instance(id)` یا `await guild.fetch_stage_instance(id)` آن را بگیرید.

### 7.5 `ForumChannel` — ساخت پست

**ForumChannel** کانالی است که در آن **هر پیام یک Thread (پست)** محسوب می‌شود. نمی‌توانید مستقیم پیام معمولی داخل فروم بفرستید — باید یک **ترد همراه پیام شروع** بسازید.

```python
forum: discord.ForumChannel = bot.get_channel(FORUM_ID)

# ساخت پست فروم (ترد + پیام آغازین) — خروجی: (thread, message)
thread, message = await forum.create_thread(
    name="Bug report: login fails",
    content="Steps to reproduce: …",
    # همچنین می‌توانید embed=, embeds=, file=, files=, view= بدهید
    applied_tags=[forum.available_tags[0]] if forum.available_tags else None,
    auto_archive_duration=1440,          # دقیقه
    slowmode_delay=0,
    reason="User report"
)
print(thread.mention, message.id)

# ویژگی‌های کانال فروم
forum.available_tags      # list[ForumTag]
forum.default_layout      # ForumLayoutType
forum.default_sort_order  # SortOrder
forum.require_tag         # bool
```

> **نکته‌ی مهم:** `ForumChannel.create_thread()` باید حداقل یکی از `content`، `embed`، `embeds`، `file`، `files` یا `view` را دریافت کند — چون هر پست فروم باید یک پیام شروع داشته باشد.

### 7.6 `Thread`

| عضو | توضیح |
|---|---|
| `thread.name` | عنوان ترد |
| `thread.owner_id` | سازنده |
| `thread.parent` | کانال والد |
| `thread.parent_id` | ID والد |
| `thread.archived` | آرشیو شده؟ |
| `thread.locked` | قفل شده؟ |
| `thread.auto_archive_duration` | زمان آرشیو خودکار (دقیقه) |
| `await thread.edit(name=..., archived=..., locked=...)` | ویرایش |
| `await thread.delete()` | حذف |
| `await thread.join()` / `thread.leave()` | عضویت/خروج |
| `thread.members` | پیمایش async اعضای ترد |
| `thread.starter_message` | پیام شروع (اگر کش شده باشد) |
| `await thread.fetch_members()` | دریافت کامل اعضا |

---

## 8. Message، Attachment، Reaction و Poll

### 8.1 `Message` — همه‌ی Attributeها

| Attribute | نوع | توضیح |
|---|---|---|
| `id` | `int` | شناسه Snowflake |
| `content` | `str` | متن پیام |
| `author` | `User \| Member` | فرستنده |
| `channel` | `Messageable` | کانال مبدا |
| `guild` | `Guild \| None` | سرور (در DM مقدار None) |
| `attachments` | `list[Attachment]` | فایل‌ها |
| `embeds` | `list[Embed]` | Embedها |
| `stickers` | `list[StickerItem]` | استیکرها |
| `mentions` | `list[User \| Member]` | کاربران منشن‌شده |
| `role_mentions` | `list[Role]` | رول‌های منشن‌شده |
| `channel_mentions` | `list[GuildChannel]` | کانال‌های منشن‌شده |
| `reactions` | `list[Reaction]` | ری‌اکشن‌ها |
| `pinned` | `bool` | پین شده؟ |
| `tts` | `bool` | TTS؟ |
| `type` | `MessageType` | نوع پیام |
| `flags` | `MessageFlags` | فلگ‌ها (مثل suppress embeds، ephemeral و ...) |
| `created_at` | `datetime` | زمان ساخت |
| `edited_at` | `datetime \| None` | زمان آخرین ویرایش |
| `jump_url` | `str` | لینک پرش به پیام |
| `reference` | `MessageReference \| None` | مرجع reply |
| `poll` | `Poll \| None` | نظرسنجی |
| `application` | `MessageApplication \| None` | اپ Rich Presence |
| `webhook_id` | `int \| None` | شناسه وبهوک (اگر وبهوک فرستاده باشد) |
| `is_system()` | `bool` | پیام سیستمی؟ |
| `is_forwardable()` | `bool` | قابل فوروارد؟ (v2.7) |

### 8.2 `Message` — همه‌ی متدها

| متد | توضیح |
|---|---|
| `await message.edit(content=..., embed=..., view=...)` | ویرایش |
| `await message.delete(delay=None)` | حذف |
| `await message.reply(content, mention_author=True)` | ریپلای |
| `await message.add_reaction(emoji)` | افزودن ری‌اکشن |
| `await message.remove_reaction(emoji, member)` | حذف ری‌اکشن |
| `await message.clear_reactions()` | پاک کردن همه‌ی ری‌اکشن‌ها |
| `await message.pin(reason=...)` / `unpin()` | پین/آن‌پین |
| `await message.publish()` | انتشار در کانال Announcement |
| `await message.create_thread(name=...)` | ساخت ترد روی پیام |
| `await message.end_poll()` | پایان دادن به نظرسنجی |
| `message.fetch()` | گرفتن مجدد از API |
| `message.to_reference()` | ساخت `MessageReference` |

### 8.3 `Attachment`

| عضو | توضیح |
|---|---|
| `id`, `filename`, `size`, `url`, `proxy_url` | اطلاعات پایه |
| `content_type` | نوع MIME |
| `width`, `height` | ابعاد تصویر |
| `is_spoiler()` | اسپویلر است؟ |
| `await attachment.save(fp)` | ذخیره روی دیسک |
| `await attachment.to_file()` | تبدیل به `File` |
| `await attachment.read()` | خواندن به صورت `bytes` |

### 8.4 `Reaction`

| عضو | توضیح |
|---|---|
| `emoji` | `Emoji \| PartialEmoji \| str` |
| `count` | تعداد کل |
| `me` | آیا بات ری‌اکت کرده؟ |
| `message` | پیام والد |
| `users()` | پیمایش async کاربران |
| `await reaction.clear()` | حذف همه |
| `await reaction.remove(user)` | حذف یک ری‌اکشن کاربر |

### 8.5 `Poll` (نسخه 2.5+)

| عضو | توضیح |
|---|---|
| `question` | `str` |
| `answers` | `list[PollAnswer]` |
| `duration` | `timedelta` |
| `multiple` | اجازه انتخاب چند گزینه |
| `expires_at` | `datetime` |
| `is_finalised()` | بسته شده؟ |
| `await poll.end()` | بستن زودهنگام |

```python
poll = discord.Poll(
    question="Which feature next?",
    duration=timedelta(days=1),
    multiple=False
)
poll.add_answer(text="Slash commands")
poll.add_answer(text="Buttons")
await channel.send(poll=poll)
```

---

## 9. Embedها — مرجع کامل

### 9.1 محدودیت‌ها (ثابت در سمت دیسکورد)

| فیلد | محدودیت |
|---|---|
| `title` | **۲۵۶** کاراکتر |
| `description` | **۴۰۹۶** کاراکتر |
| `fields` | حداکثر **۲۵** فیلد |
| `field.name` | **۲۵۶** |
| `field.value` | **۱۰۲۴** |
| `footer.text` | **۲۰۴۸** |
| `author.name` | **۲۵۶** |
| **مجموع** (title + description + همه fieldها + footer + author) | **۶۰۰۰** |

### 9.2 همه‌ی متدهای ساخت `Embed`

| متد | کاربرد |
|---|---|
| `Embed(title=, description=, colour=, url=, timestamp=)` | ساخت Embed |
| `add_field(name, value, inline=True)` | افزودن فیلد |
| `insert_field_at(index, name, value, inline=True)` | درج در ایندکس مشخص |
| `set_field_at(index, name, value, inline=True)` | جایگزینی فیلد |
| `remove_field(index)` | حذف فیلد |
| `clear_fields()` | حذف همه‌ی فیلدها |
| `set_footer(text, icon_url=None)` | فوتر |
| `remove_footer()` | حذف فوتر |
| `set_image(url)` | تصویر بزرگ |
| `set_thumbnail(url)` | تصویر کوچک |
| `set_author(name, url=None, icon_url=None)` | بخش نویسنده |
| `remove_author()` | حذف نویسنده |
| `copy()` | کپی سطحی |

### 9.3 رنگ‌های آماده‌ی `Colour`

`default`, `teal`, `dark_teal`, `green`, `dark_green`, `blue`, `dark_blue`, `purple`, `dark_purple`, `magenta`, `dark_magenta`, `gold`, `dark_gold`, `orange`, `dark_orange`, `red`, `dark_red`, `lighter_grey`, `dark_grey`, `light_grey`, `dark_theme`, `blurple`, `greyple`, `random`.

```python
# رنگ سفارشی
discord.Colour(0xFF5733)
discord.Colour.from_rgb(255, 87, 51)
discord.Colour.from_hsv(0.05, 0.8, 1.0)
discord.Colour.from_str("#FF5733")
```

### 9.4 مثال کامل Embed

```python
embed = discord.Embed(
    title="🚀 Server Rules",
    description="Please read and follow these rules.",
    colour=discord.Colour.green(),
    timestamp=discord.utils.utcnow()
)
embed.set_author(name="Moderation Team", icon_url="https://example.com/mod.png")
embed.set_thumbnail(url="https://example.com/logo.png")
embed.add_field(name="1. Be respectful", value="No harassment or hate speech.", inline=False)
embed.add_field(name="2. No spam", value="Keep the chat clean.", inline=False)
embed.set_image(url="https://example.com/banner.png")
embed.set_footer(text="Last updated", icon_url="https://example.com/footer.png")

await channel.send(embed=embed)
```

---

## 10. کامپوننت‌های UI — دکمه، سلکت، View و Modal

### 10.1 `ButtonStyle` — همه‌ی استایل‌ها

| استایل | مقدار | رنگ | کاربرد |
|---|---:|---|---|
| `primary` / `blurple` | 1 | بنفش/Blurple | اکشن اصلی |
| `secondary` / `grey` | 2 | خاکستری | اکشن ثانویه |
| `success` / `green` | 3 | سبز | تأیید |
| `danger` / `red` | 4 | قرمز | عملیات خطرناک |
| `link` / `hyperlink` | 5 | خاکستری + آیکن | باز کردن URL (بدون callback) |

### 10.2 Button — همه‌ی پارامترها

| پارامتر | نوع | نکته |
|---|---|---|
| `style` | `ButtonStyle` | اجباری |
| `label` | `str` | متن دکمه |
| `emoji` | `PartialEmoji \| str` | ایموجی کنار متن |
| `custom_id` | `str` | کلید یکتا برای callback |
| `url` | `str` | برای `link` لازم است |
| `disabled` | `bool` | غیرفعال/خاکستری |
| `row` | `int` (0–4) | ردیف داخل View |

```python
class MyView(discord.ui.View):
    @discord.ui.button(label="Click me", style=discord.ButtonStyle.primary, emoji="👋")
    async def click(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_message("Clicked!", ephemeral=True)

    @discord.ui.button(label="Docs", style=discord.ButtonStyle.link, url="https://discordpy.readthedocs.io")
    async def docs(self, interaction: discord.Interaction, button: discord.ui.Button):
        pass   # دکمه‌های link هیچ callbackای اجرا نمی‌کنند
```

### 10.3 `Select` — همه‌ی پارامترها

| پارامتر | محدودیت/توضیح |
|---|---|
| `options` | حداکثر **۲۵** گزینه |
| `placeholder` | متن پیش‌فرض وقتی چیزی انتخاب نشده |
| `min_values` | پیش‌فرض ۱ |
| `max_values` | پیش‌فرض ۱ |
| `disabled` | bool |
| `row` | 0–4 |

```python
class Dropdown(discord.ui.View):
    @discord.ui.select(
        placeholder="Pick a colour…",
        min_values=1, max_values=1,
        options=[
            discord.SelectOption(label="Red", value="red", emoji="🔴"),
            discord.SelectOption(label="Green", value="green", emoji="🟢"),
            discord.SelectOption(label="Blue", value="blue", emoji="🔵"),
        ]
    )
    async def pick(self, interaction: discord.Interaction, select: discord.ui.Select):
        await interaction.response.send_message(f"You chose {select.values[0]}")
```

### 10.4 `View` — قوانین کانتینر

- تا **۵ ردیف** مجاز است.
- هر ردیف می‌تواند **۱ Select** یا تا **۵ Button** داشته باشد.
- `timeout` بر حسب **ثانیه** است (`None` یعنی بدون انقضا).
- `disable_on_timeout=True` باعث می‌شود بعد از انقضا کامپوننت‌ها غیرفعال شوند.

```python
class Confirm(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=60, disable_on_timeout=True)

    @discord.ui.button(label="Yes", style=discord.ButtonStyle.success)
    async def yes(self, interaction, button):
        await interaction.response.send_message("Confirmed!", ephemeral=True)
        self.stop()

    @discord.ui.button(label="No", style=discord.ButtonStyle.danger)
    async def no(self, interaction, button):
        await interaction.response.send_message("Cancelled.", ephemeral=True)
        self.stop()
```

### 10.5 Modal — استایل‌های `TextInput`

| استایل | معنی |
|---|---|
| `discord.TextStyle.short` | تک‌خطی (پیش‌فرض) |
| `discord.TextStyle.paragraph` | چندخطی |

```python
class Feedback(discord.ui.Modal, title="Feedback"):
    name = discord.ui.TextInput(label="Your name", placeholder="John Doe")
    feedback = discord.ui.TextInput(
        label="Feedback",
        style=discord.TextStyle.paragraph,
        max_length=500,
        required=True
    )

    async def on_submit(self, interaction: discord.Interaction):
        await interaction.response.send_message(
            f"Thanks {self.name.value}!", ephemeral=True
        )

await interaction.response.send_modal(Feedback())
```

---

# بخش سوم — API پیشرفته

## 11. دستورهای اپلیکیشن (Slash، Context Menu، Autocomplete)

### 11.1 دستور Slash

```python
from discord import app_commands

@bot.tree.command(name="greet", description="Greet a user")
@app_commands.describe(user="The user to greet")
async def greet(interaction: discord.Interaction, user: discord.Member):
    await interaction.response.send_message(f"Hello, {user.mention}!")
```

### 11.2 دستورهای Context Menu

```python
@bot.tree.context_menu(name="Report message")
async def report(interaction: discord.Interaction, message: discord.Message):
    await interaction.response.send_message("Reported.", ephemeral=True)

@bot.tree.user_command(name="Wave")
async def wave(interaction: discord.Interaction, user: discord.User):
    await interaction.response.send_message(f"👋 {user.mention}")
```

### 11.3 نوع پارامترها و Autocomplete

| نوع پارامتر پایتون | نوع در دیسکورد |
|---|---|
| `str` | String |
| `int` | Integer |
| `float` | Number |
| `bool` | Boolean |
| `discord.User` | User |
| `discord.Member` | Member |
| `discord.Role` | Role |
| `discord.TextChannel` / `VoiceChannel` / `StageChannel` / `ForumChannel` | Channel |
| `discord.Attachment` | Attachment |
| `app_commands.Choice` | Enum/Choice |

```python
async def fruit_ac(interaction: discord.Interaction, current: str):
    fruits = ["apple", "banana", "cherry", "mango"]
    return [
        app_commands.Choice(name=f, value=f)
        for f in fruits if current.lower() in f.lower()
    ][:25]

@bot.tree.command()
@app_commands.autocomplete(fruit=fruit_ac)
async def pick(interaction: discord.Interaction, fruit: str):
    await interaction.response.send_message(f"Picked {fruit}")
```

### 11.4 Check و Cooldown

```python
@app_commands.checks.has_permissions(manage_messages=True)
@app_commands.checks.bot_has_permissions(manage_messages=True)
@app_commands.checks.cooldown(1, 10.0, key=lambda i: i.user.id)
@bot.tree.command()
async def clean(interaction: discord.Interaction, amount: app_commands.Range[int, 1, 100]):
    await interaction.response.defer(ephemeral=True)
    deleted = await interaction.channel.purge(limit=amount)
    await interaction.followup.send(f"Deleted {len(deleted)} messages.", ephemeral=True)
```

### 11.5 Sync کردن دستورات

```python
@bot.event
async def on_ready():
    await bot.tree.sync()                       # سراسری — ممکن است تا ۱ ساعت طول بکشد
    # await bot.tree.sync(guild=discord.Object(id=GUILD_ID))   # فوری برای توسعه
```

---

## 12. Interactionها — Response، Followup و Original Response

`discord.Interaction` **مهم‌ترین آبجکت** برای دستورهای اسلش، دکمه، سلکت و مودال است و به همه‌ی callbackها پاس داده می‌شود.

### 12.1 همه‌ی Attributeهای `interaction`

| Attribute | نوع |
|---|---|
| `id` | `int` |
| `type` | `InteractionType` |
| `data` | `dict` (payload خام) |
| `guild` | `Guild \| None` |
| `guild_id` | `int \| None` |
| `channel` | `TextChannel \| Thread \| …` |
| `channel_id` | `int \| None` |
| `user` | `User \| Member` |
| `user_id` | `int` |
| `member` | `Member \| None` |
| `token` | `str` (توکن interaction) |
| `response` | `InteractionResponse` |
| `followup` | `Webhook` |
| `message` | `Message \| None` (برای interactionهای کامپوننت) |
| `command` | `Command \| None` |
| `namespace` | `Namespace` (پارامترهای اسلش) |
| `locale` / `guild_locale` | `Locale` |
| `app_permissions` | `Permissions` |
| `created_at` | `datetime` |
| `is_expired()` | `bool` |
| `extras` | `dict` (ذخیره‌ی دلخواه) |

### 12.2 `interaction.response` — همه‌ی متدها

| متد | کاربرد |
|---|---|
| `send_message(content=..., embed=..., view=..., ephemeral=...)` | ارسال پاسخ |
| `defer(thinking=..., ephemeral=...)` | نمایش حالت «در حال فکر کردن…» (پنجره ۱۵ دقیقه‌ای) |
| `edit_message(message=..., content=..., embed=..., view=...)` | ویرایش پیامی که کامپوننت روی آن است |
| `send_modal(modal)` | باز کردن مودال |
| `send_message(poll=poll)` | ارسال نظرسنجی |
| `is_done()` | آیا پاسخ اولیه ارسال شده؟ |

### 12.3 `interaction.followup` — بعد از پاسخ اولیه

```python
await interaction.response.defer(ephemeral=True)     # وقت بخرید
# … کار طولانی …
await interaction.followup.send("Done!", ephemeral=True)

# followup.send(wait=True) یک WebhookMessage برمی‌گرداند که بعداً قابل ویرایش است
msg = await interaction.followup.send("Working…", wait=True)
await msg.edit(content="Finished!")
```

### 12.4 `interaction.edit_original_response()` — ویرایش بعد از ۱۵ دقیقه

متد معمولی `interaction.response.edit_message()` فقط **داخل پنجره‌ی ۱۵ دقیقه‌ای** کار می‌کند. بعد از آن از `edit_original_response()` استفاده کنید — این حتی بعد از ۳۰ دقیقه هم کار می‌کند.

```python
# ویرایش طولانی‌مدت
await interaction.edit_original_response(content="Updated after 20 minutes")

# حذف پاسخ اصلی
await interaction.delete_original_response()
```

### 12.5 چرخه‌ی کامل Interaction

```
کاربر /slash یا دکمه را می‌زند
        │
        ▼
interaction.response.send_message(...)      ← باید ظرف ۳ ثانیه انجام شود
        │  (یا defer() برای خریدن ۱۵ دقیقه)
        ▼
interaction.followup.send(...)              ← هر تعداد follow-up
        │
        ▼
interaction.edit_original_response(...)     ← ویرایش پاسخ اصلی
interaction.delete_original_response()      ← حذف پاسخ اصلی
```

---

## 13. Permissionها، Roleها، Timeout و Audit Log

### 13.1 `Permissions` — فلگ‌های مهم

| فلگ | بیت | کاربرد |
|---|---|---|
| `administrator` | 1 << 3 | همه‌ی دسترسی‌ها |
| `view_audit_log` | 1 << 7 | دیدن Audit Log |
| `manage_guild` | 1 << 5 | مدیریت سرور |
| `manage_roles` | 1 << 28 | مدیریت رول‌ها |
| `manage_channels` | 1 << 4 | مدیریت کانال‌ها |
| `kick_members` | 1 << 1 | کیک |
| `ban_members` | 1 << 2 | بن |
| `moderate_members` | 1 << 40 | تایم‌اوت |
| `manage_messages` | 1 << 13 | حذف/پین پیام |
| `read_message_history` | 1 << 16 | خواندن تاریخچه |
| `send_messages` | 1 << 11 | ارسال پیام |
| `embed_links` | 1 << 14 | ارسال Embed |
| `attach_files` | 1 << 15 | ارسال فایل |
| `mention_everyone` | 1 << 17 | منشن everyone |
| `use_application_commands` | 1 << 31 | استفاده از اسلش |
| `create_public_threads` | 1 << 34 | ساخت ترد عمومی |
| `create_private_threads` | 1 << 36 | ساخت ترد خصوصی |
| `manage_threads` | 1 << 34 | مدیریت تردها |

```python
perms = discord.Permissions(send_messages=True, manage_messages=True)
if member.guild_permissions.administrator:
    ...
if channel.permissions_for(member).attach_files:
    ...
```

### 13.2 Timeout (قطع ارتباط/Communication Disabled)

```python
from datetime import timedelta

# تایم‌اوت ۱ ساعته
await member.timeout(timedelta(hours=1), reason="Spamming")

# حذف تایم‌اوت
await member.timeout(None)
```

> محدودیت دیسکورد: حداکثر زمان Timeout برابر **۲۸ روز** است.

### 13.3 Audit Log

```python
async for entry in guild.audit_logs(limit=20, action=discord.AuditLogAction.member_kick):
    print(entry.user, "kicked", entry.target, "—", entry.reason)
```

`AuditLogEntry` این موارد را می‌دهد: `action`, `user`, `target`, `reason`, `changes`, `extra`, `created_at`. enum مربوط به `AuditLogAction` بیش از **۸۰ مقدار** دارد (مثل `member_kick`، `member_ban`، `channel_create`، `message_delete`، `role_update`، `automod_rule_create` و ...).

---

## 14. AutoMod — Ruleها، Triggerها و Actionها

AutoMod به سرور اجازه می‌دهد پیام‌ها و پروفایل اعضا را **به‌صورت خودکار** مدیریت کند. این سیستم سه بخش دارد: **Ruleها**، **Triggerها** و **Actionها**.

### 14.1 نوع تریگر (`AutoModRuleTriggerType`)

| تریگر | چه چیزی را تشخیص می‌دهد | Attributeهای مهم |
|---|---|---|
| `keyword` | کلمه/عبارت سفارشی یا regex | `keyword_filter`, `regex_patterns`, `allow_list` |
| `harmful_link` | تشخیص لینک مخرب توسط دیسکورد | — |
| `spam` | تشخیص اسپم توسط دیسکورد | — |
| `keyword_preset` | فیلترهای آماده (توهین، محتوای جنسی، نفرت‌پراکنی) | `presets`, `allow_list` |
| `mention_spam` | منشن بیش‌ازحد | `mention_total_limit` |

### 14.2 نوع اکشن (`AutoModRuleActionType`)

| اکشن | رفتار | فیلدهای لازم |
|---|---|---|
| `block_message` | جلوگیری از ارسال پیام | `custom_message` (اختیاری) |
| `send_alert_message` | ارسال هشدار به یک کانال | `channel_id` |
| `timeout` | تایم‌اوت کردن کاربر | `duration` (timedelta) |

### 14.3 ساخت یک Rule

```python
rule = await guild.create_automod_rule(
    name="Block scam links",
    event_type=discord.AutoModRuleEventType.message_send,
    trigger=discord.AutoModTrigger(
        type=discord.AutoModRuleTriggerType.keyword,
        keyword_filter=["free nitro", "steamcommunity.gift"],
        regex_patterns=[r"https?://discord\.(gift|gg)/\w+"],
        allow_list=["discord.gg/official"]
    ),
    actions=[
        discord.AutoModRuleAction(
            type=discord.AutoModRuleActionType.block_message,
            custom_message="This message was blocked by AutoMod."
        ),
        discord.AutoModRuleAction(
            type=discord.AutoModRuleActionType.send_alert_message,
            channel_id=ALERT_CHANNEL_ID
        ),
        discord.AutoModRuleAction(
            type=discord.AutoModRuleActionType.timeout,
            duration=timedelta(minutes=10)
        )
    ],
    enabled=True,
    exempt_roles=[mod_role],
    exempt_channels=[staff_channel],
    reason="Anti-scam policy"
)
```

### 14.4 ویرایش/حذف Rule

```python
await rule.edit(name="No invites — v2", enabled=True)
await rule.edit(actions=rule.actions + [
    discord.AutoModRuleAction(type=discord.AutoModRuleActionType.timeout, duration=timedelta(hours=1))
])
await rule.delete(reason="Policy change")
```

### 14.5 رویدادهای AutoMod

| رویداد | زمان اجرا |
|---|---|
| `on_automod_rule_create(rule)` | وقتی Rule ساخته می‌شود |
| `on_automod_rule_update(rule)` | وقتی Rule ویرایش می‌شود |
| `on_automod_rule_delete(rule)` | وقتی Rule حذف می‌شود |
| `on_automod_action(execution)` | وقتی یک Rule روی پیام فعال می‌شود |

```python
@bot.event
async def on_automod_action(execution: discord.AutoModAction):
    print(execution.guild_id, execution.rule_id, execution.user_id, execution.action)
```

---

## 15. رویدادهای زمان‌بندی‌شده (Scheduled Events)

Scheduled Eventها به سرور اجازه می‌دهند رویدادهای **صوتی**، **Stage** یا **خارجی (External)** را اعلام کنند.

### 15.1 Attributeهای `ScheduledEvent`

| Attribute | نوع |
|---|---|
| `id`, `guild_id`, `channel_id`, `creator_id` | `int` / `int | None` |
| `name`, `description` | `str` |
| `start_time`, `end_time` | `datetime` |
| `status` | `EventStatus` |
| `entity_type` | `EntityType` |
| `privacy_level` | `PrivacyLevel` |
| `user_count` | `int` |
| `cover_image` | `Asset | None` |

### 15.2 ساخت رویداد

```python
# رویداد خارجی
event = await guild.create_scheduled_event(
    name="Community Picnic",
    description="Bring snacks!",
    start_time=discord.utils.utcnow() + timedelta(days=7),
    end_time=discord.utils.utcnow() + timedelta(days=7, hours=3),
    entity_type=discord.EntityType.external,
    location="Central Park",
    privacy_level=discord.PrivacyLevel.guild_only
)

# رویداد داخل کانال صوتی (نوع entity خودکار تشخیص داده می‌شود)
voice_event = await guild.create_scheduled_event(
    name="Voice Chat Hangout",
    start_time=discord.utils.utcnow() + timedelta(hours=1),
    channel=voice_channel
)
```

### 15.3 مدیریت رویداد

```python
await event.edit(name="New name", status=discord.EventStatus.active)
await event.delete()
event.start()   # علامت‌گذاری به‌عنوان فعال
event.end()     # علامت‌گذاری به‌عنوان پایان‌یافته
await event.subscribe() / event.unsubscribe()
```

### 15.4 رویدادهای مربوط به Scheduled Event

| رویداد | زمان اجرا |
|---|---|
| `on_scheduled_event_create(event)` | ساخت رویداد |
| `on_scheduled_event_update(event)` | ویرایش رویداد |
| `on_scheduled_event_delete(event)` | حذف رویداد |
| `on_scheduled_event_user_add(event, user)` | کاربر Subscribe کرد |
| `on_scheduled_event_user_remove(event, user)` | کاربر Unsubscribe کرد |

> **Intent مورد نیاز:** `Intents.scheduled_events`.

---

## 16. Sticker، Emoji و Integration

### 16.1 کلاس‌های Sticker

| کلاس | کاربرد |
|---|---|
| `StickerItem` | استیکرِ **ضمیمه‌شده به پیام** |
| `Sticker` | کلاس پایه |
| `StandardSticker` | استیکر رسمی دیسکورد |
| `GuildSticker` | استیکر آپلودشده توسط سرور |
| `StickerPack` | پک استیکرهای استاندارد |

```python
# استیکرهای روی پیام
for sticker in message.stickers:
    print(sticker.name, sticker.id, sticker.format)

# آپلود استیکر سرور
with open("sticker.png", "rb") as f:
    sticker = await guild.create_sticker(
        name="Cool Cat",
        description="A very cool cat",
        emoji="🐱",
        file=discord.File(f, "sticker.png")
    )
```

### 16.2 Emoji

```python
emoji = await guild.create_custom_emoji(name="party", image=open("party.png", "rb").read())
await guild.fetch_emoji(emoji.id)
await emoji.delete(reason="No longer needed")
```

### 16.3 Integrationها

`discord.Integration` نماینده‌ی یک Integration سرور است (مثل Twitch، YouTube، Spotify و ...). با `guild.integrations()` لیست بگیرید، با `guild.fetch_integration(id)` یکی را دریافت کنید و با `integration.edit()` / `integration.delete()` مدیریت کنید. رویدادها: `on_integration_create`, `on_integration_update`, `on_integration_delete`. Intent: `Intents.integrations`.

---

## 17. Webhook و WebhookMessage

Webhookها پیام را **بدون کاربر بات** ارسال می‌کنند — برای اعلان CI، لاگ و آینه‌کردن پیام بین کانال‌ها عالی هستند.

### 17.1 Webhook ناهمگام (Async)

```python
webhook = await discord.Webhook.from_url(WEBHOOK_URL, session=bot.http._HTTPClient__session)
msg = await webhook.send(
    content="Build succeeded ✅",
    username="CI Bot",
    avatar_url="https://example.com/ci.png",
    wait=True
)
await msg.edit(content="Build succeeded ✅ (edited)")
```

### 17.2 Webhook همگام (Sync) — فقط برای اسکریپت‌ها

```python
from discord import SyncWebhook

wh = SyncWebhook.from_url(WEBHOOK_URL)
wh.send("Hello from a script!")
```

### 17.3 همه‌ی پارامترهای `Webhook.send()`

`content`, `username`, `avatar_url`, `tts`, `embed`, `embeds`, `file`, `files`, `allowed_mentions`, `view`, `thread`, `wait`, `suppress_embeds`, `silent`, `applied_tags`.

اگر `wait=True` بدهید، خروجی به‌جای `None` یک `WebhookMessage` خواهد بود که می‌توانید `.edit()` / `.delete()` کنید.

---

## 18. صدا (Voice) — VoiceClient، Audio Source و Stage Channel

> نصب با `pip install discord.py[voice]`. باید FFmpeg روی سیستم نصب و در `PATH` باشد.

### 18.1 اتصال

```python
voice_client: discord.VoiceClient = await voice_channel.connect(
    self_deaf=False, self_mute=False, reconnect=True
)
```

### 18.2 منبع‌های صوتی (Audio Sources)

| منبع | کاربرد |
|---|---|
| `FFmpegPCMAudio` | دیکد هر فایل/URL به PCM |
| `FFmpegOpusAudio` | دیکد مستقیم به Opus (CPU کمتر) |
| `PCMAudio` | بایت خام PCM |
| `AudioSource` | کلاس پایه برای منبع سفارشی |
| `PCMVolumeTransformer` | کنترل ولوم |
| `opus.load_opus()` / `opus.is_loaded()` | بارگذاری دستی Opus |

### 18.3 پخش

```python
source = discord.FFmpegPCMAudio("song.mp3")
source = discord.PCMVolumeTransformer(source, volume=0.5)

voice_client.play(
    source,
    after=lambda e: print("Finished:", e)
)

voice_client.pause() / resume() / stop()
voice_client.is_playing() / is_paused()
await voice_client.disconnect(force=True)
```

### 18.4 استریم یک URL

```python
FFMPEG_OPTIONS = {
    "before_options": "-reconnect 1 -reconnect_streamed 1 -reconnect_delay_max 5",
    "options": "-vn"
}
source = discord.FFmpegPCMAudio(stream_url, **FFMPEG_OPTIONS)
voice_client.play(source)
```

### 18.5 پخش در Stage Channel

```python
if isinstance(channel, discord.StageChannel):
    vc = await channel.connect(self_deaf=False, reconnect=True)
    vc.play(discord.FFmpegPCMAudio("intro.mp3"))
```

---

# بخش چهارم — رویدادها و زمان‌بندی

## 19. مرجع کامل رویدادها (بیش از ۱۰۰ رویداد)

همه‌ی handlerها باید `async def` باشند. ثبت رویداد از طریق `@client.event`، `@client.listen()` یا subclass کردن `Client` انجام می‌شود. **داخل Cog همیشه از `@commands.Cog.listener()` استفاده کنید** — نه `@bot.event`.

### 19.1 چرخه‌ی حیات و اتصال

`on_connect`, `on_disconnect`, `on_ready`, `on_resumed`, `on_shard_ready`, `on_shard_connect`, `on_shard_disconnect`, `on_shard_resumed`, `on_error`, `on_socket_raw_receive`, `on_socket_raw_send`.

### 19.2 پیام‌ها

`on_message`, `on_message_edit`, `on_message_delete`, `on_bulk_message_delete`, `on_message_reaction_add`, `on_message_reaction_remove`, `on_message_reaction_clear`, `on_message_reaction_clear_emoji`, `on_typing`, `on_poll_vote_add`, `on_poll_vote_remove`.

### 19.3 اعضا و کاربران

`on_member_join`, `on_member_remove`, `on_member_update`, `on_member_ban`, `on_member_unban`, `on_user_update`, `on_presence_update`.

### 19.4 سرورها (Guild)

`on_guild_join`, `on_guild_remove`, `on_guild_update`, `on_guild_available`, `on_guild_unavailable`, `on_guild_channel_create`, `on_guild_channel_delete`, `on_guild_channel_update`, `on_guild_channel_pins_update`, `on_guild_role_create`, `on_guild_role_delete`, `on_guild_role_update`, `on_guild_emojis_update`, `on_guild_stickers_update`, `on_guild_integrations_update`, `on_webhooks_update`, `on_invite_create`, `on_invite_delete`.

### 19.5 تردها

`on_thread_create`, `on_thread_delete`, `on_thread_update`, `on_thread_join`, `on_thread_remove`, `on_thread_member_join`, `on_thread_member_remove`.

### 19.6 صدا (Voice)

`on_voice_state_update`, `on_voice_channel_join`*, `on_voice_channel_leave`*.  
(*رویدادهای کمکی مخصوص بات.)

### 19.7 Stage Instanceها

`on_stage_instance_create`, `on_stage_instance_update`, `on_stage_instance_delete`.

### 19.8 رویدادهای زمان‌بندی‌شده

`on_scheduled_event_create`, `on_scheduled_event_update`, `on_scheduled_event_delete`, `on_scheduled_event_user_add`, `on_scheduled_event_user_remove`.

### 19.9 AutoMod

`on_automod_rule_create`, `on_automod_rule_update`, `on_automod_rule_delete`, `on_automod_action`.

### 19.10 دستورات اپلیکیشن

`on_application_command`, `on_application_command_completion`, `on_application_command_error`, `on_unknown_application_command`.

### 19.11 Integrationها

`on_integration_create`, `on_integration_update`, `on_integration_delete`.

### 19.12 رویدادهای Raw

بیش از **۲۰ رویداد raw** وجود دارد — بخش بعد را ببینید.

---

## 20. رویدادهای Raw — فهرست کامل

رویدادهای Raw حتی وقتی آبجکت در **کش بات نیست** هم اجرا می‌شوند. این موضوع برای **پیام‌های قدیمی**، **ری‌اکشن‌های بدون کش** و **بات‌های بزرگ با `max_messages` کم** حیاتی است.

| رویداد Raw | نوع Payload | چرا استفاده کنیم |
|---|---|---|
| `on_raw_message_delete` | `RawMessageDeleteEvent` | لاگ حذف (حتی پیام‌های خارج از کش) |
| `on_raw_bulk_message_delete` | `RawBulkMessageDeleteEvent` | لاگ حذف گروهی |
| `on_raw_message_edit` | `RawMessageUpdateEvent` | لاگ ویرایش |
| `on_raw_reaction_add` | `RawReactionActionEvent` | رول با ری‌اکشن (Reaction Role) |
| `on_raw_reaction_remove` | `RawReactionActionEvent` | رول با ری‌اکشن |
| `on_raw_reaction_clear` | `RawReactionClearEvent` | لاگ پاک شدن ری‌اکشن‌ها |
| `on_raw_reaction_clear_emoji` | `RawReactionClearEmojiEvent` | پاک شدن یک ایموجی خاص |
| `on_raw_poll_vote_add` / `remove` | `RawPollVoteActionEvent` | پیگیری رأی نظرسنجی |
| `on_raw_typing` | `RawTypingEvent` | تایپ خارج از کش |
| `on_raw_presence_update` | `RawPresenceUpdateEvent` | حضور بدون کش intent |
| `on_raw_member_remove` | `RawMemberRemoveEvent` | خروج عضو بدون کش |
| `on_raw_thread_update` | `RawThreadUpdateEvent` | آپدیت ترد |
| `on_raw_thread_delete` | `RawThreadDeleteEvent` | حذف ترد |
| `on_raw_thread_member_remove` | `RawThreadMemberRemoveEvent` | خروج عضو از ترد |

```python
@bot.event
async def on_raw_reaction_add(payload: discord.RawReactionActionEvent):
    # حتی اگر پیام در کش نباشد هم کار می‌کند
    if payload.message_id == ROLE_MESSAGE_ID:
        guild = bot.get_guild(payload.guild_id)
        member = guild.get_member(payload.user_id)
        role = guild.get_role(ROLE_ID)
        if str(payload.emoji) == "✅" and role not in member.roles:
            await member.add_roles(role)
```

> **قاعده‌ی سرانگشتی:** اگر می‌خواهید مدیریت ری‌اکشن/ویرایش/حذف روی **پیام‌های ارسال‌شده قبل از روشن شدن بات** هم کار کند، **همیشه از رویداد raw** استفاده کنید، نه نسخه‌ی کش‌شده.

---

## 21. Presence، Status و Activity — همه‌ی نوع‌ها

### 21.1 `discord.Status` — همه‌ی مقدارها

| وضعیت | معنی |
|---|---|
| `online` | نقطه سبز |
| `idle` | ماه زرد |
| `dnd` | قرمز (مزاحم نشوید) |
| `offline` | خاکستری / نامرئی |
| `invisible` | به صورت `offline` ارسال می‌شود (فقط برای حضور خود بات) |

### 21.2 `discord.ActivityType` — همه‌ی مقدارها

| نوع | نمایش |
|---|---|
| `playing` | «Playing {name}» |
| `streaming` | «Streaming {name}» (نیاز به `url`) |
| `listening` | «Listening to {name}» |
| `watching` | «Watching {name}» |
| `competing` | «Competing in {name}» |
| `custom` | **بات‌ها نمی‌توانند این را تنظیم کنند** |

### 21.3 `change_presence()`

```python
await bot.change_presence(
    status=discord.Status.idle,
    activity=discord.Activity(type=discord.ActivityType.watching, name="over the server")
)

await bot.change_presence(
    activity=discord.Streaming(name="Live coding", url="https://twitch.tv/yourchannel")
)

# Custom status — بات‌ها نمی‌توانند تنظیم کنند
```

> `change_presence()` را **داخل `on_ready`** (یا بعد از آن) صدا بزنید. صدا زدن قبل از آماده شدن Gateway بی‌اثر است.

---

## 22. Taskهای پس‌زمینه — `discord.ext.tasks`

`discord.ext.tasks` بخش‌های سخت حلقه‌های `asyncio` را ساده می‌کند: لغو، reconnect، مدیریت خطا و «صبر کن تا بات آماده شود».

### 22.1 حلقه‌ی ساده

```python
from discord.ext import tasks, commands

class MyCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        self.index = 0
        self.printer.start()                 # شروع حلقه

    def cog_unload(self):
        self.printer.cancel()                # همیشه هنگام unload لغو کنید

    @tasks.loop(seconds=5.0)
    async def printer(self):
        print(self.index)
        self.index += 1
```

### 22.2 پارامترهای `tasks.loop`

| پارامتر | معنی |
|---|---|
| `seconds` / `minutes` / `hours` / `time` | فاصله زمانی |
| `count` | N بار اجرا سپس توقف |
| `reconnect` | شروع دوباره بعد از reconnect کلاینت (پیش‌فرض `True`) |

### 22.3 هوک‌های چرخه‌ی حیات

```python
@printer.before_loop
async def before(self):
    await self.bot.wait_until_ready()        # صبر تا آماده شدن Gateway

@printer.after_loop
async def after(self):
    if self.printer.is_being_cancelled():
        ...                                  # پاکسازی هنگام لغو
```

### 22.4 مدیریت خطا

```python
self.batch.add_exception_type(asyncpg.PostgresConnectionError)
```

---

# بخش پنجم — Production

## 23. Cog و Extension

**Cog** یک کلاس است که دستورها، listenerها و state را گروه‌بندی می‌کند. هر فایل extension یک Cog و یک تابع `async def setup(bot)` دارد.

```python
# cogs/general.py
import discord
from discord.ext import commands

class General(commands.Cog):
    """General-purpose commands."""

    def __init__(self, bot: commands.Bot):
        self.bot = bot

    @commands.command()
    async def hello(self, ctx: commands.Context):
        await ctx.send(f"Hello {ctx.author.mention}!")

    @commands.Cog.listener()
    async def on_member_join(self, member: discord.Member):
        if member.guild.system_channel:
            await member.guild.system_channel.send(f"Welcome {member.mention}!")

async def setup(bot: commands.Bot):
    await bot.add_cog(General(bot))
```

```python
# main.py — بارگذاری
await bot.load_extension("cogs.general")
await bot.load_extension("cogs.moderation")
```

> **قواعد Cog:** برای رویدادها از `@commands.Cog.listener()`، برای دستور prefix از `@commands.command()` و برای اسلش از `@app_commands.command()` استفاده کنید. **هرگز** داخل Cog از `@bot.event` استفاده نکنید.

## 24. مدیریت خطا و سلسله‌مراتب Exceptionها

```
DiscordException
├── ClientException
├── GatewayNotFound
├── HTTPException
│   ├── Forbidden            (403)
│   ├── NotFound             (404)
│   ├── DiscordServerError   (5xx)
│   └── RateLimited          (429) — has .retry_after
├── InvalidData
├── LoginFailure
└── ConnectionClosed

commands.CommandError
├── CommandNotFound
├── MissingRequiredArgument
├── BadArgument
├── CheckFailure
│   ├── MissingPermissions
│   ├── BotMissingPermissions
│   └── NotOwner
├── CommandOnCooldown        — .retry_after
├── MaxConcurrencyReached
└── CommandInvokeError       — .original

app_commands.CommandError
├── CommandInvokeError
├── CommandOnCooldown
├── CheckFailure
└── TransformerError
```

### 24.1 هندلر خطای سراسری برای دستورهای prefix

```python
@bot.event
async def on_command_error(ctx: commands.Context, error: commands.CommandError):
    if isinstance(error, commands.CommandOnCooldown):
        await ctx.send(f"⏳ Try again in {error.retry_after:.1f}s.", delete_after=5)
    elif isinstance(error, commands.MissingPermissions):
        await ctx.send("🚫 You lack permissions.", delete_after=5)
    elif isinstance(error, commands.CommandNotFound):
        return
    else:
        raise error
```

### 24.2 هندلر خطای سراسری برای app command

```python
@bot.tree.error
async def on_app_command_error(interaction: discord.Interaction, error: app_commands.AppCommandError):
    if isinstance(error, app_commands.CommandOnCooldown):
        await interaction.response.send_message(
            f"⏳ Cooldown: {error.retry_after:.1f}s", ephemeral=True
        )
    else:
        await interaction.response.send_message("Something went wrong.", ephemeral=True)
        raise error
```

---

## 25. Rate Limit، Sharding و Logging

### 25.1 Rate Limit — چیزهایی که باید بدانید

- دیسکورد محدودیت را به‌صورت **per-route** و **global** اعمال می‌کند.
- `discord.py` به‌صورت خودکار **429** را مدیریت می‌کند (صبر و تلاش دوباره) — معمولاً نیازی به `sleep` دستی ندارید.
- عملیات حجیم (`purge`، ویرایش گروهی رول‌ها) استثنا هستند — بین آن‌ها فاصله بدهید.
- اگر خودتان `HTTPException` بگیرید، در وضعیت 429 مقدار `.retry_after` وجود دارد.

```python
import asyncio

# حذف گروهی امن با وقفه
for chunk in discord.utils.as_chunks(messages, 100):
    await channel.delete_messages(chunk)
    await asyncio.sleep(1.0)
```

### 25.2 Sharding

```python
# خودکار — پیشنهادی برای ۲۵۰۰+ سرور
bot = commands.AutoShardedBot(command_prefix="!", intents=intents)

# یا با تعداد مشخص
bot = commands.AutoShardedBot(shard_count=10, command_prefix="!", intents=intents)
```

> `AutoShardedBot` تعداد shard پیشنهادی را از دیسکورد می‌گیرد و همه را شفاف مدیریت می‌کند — یک کش واحد، یک مجموعه رویداد.

### 25.3 Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    handlers=[
        logging.FileHandler("bot.log", encoding="utf-8"),
        logging.StreamHandler()
    ]
)
logging.getLogger("discord.http").setLevel(logging.WARNING)   # کم‌کردن شلوغی لاگ HTTP
```

`discord.py` برای همه‌ی گزارش‌ها از ماژول `logging` استاندارد پایتون استفاده می‌کند.

---

## 26. بهترین روش‌ها و امنیت

### 26.1 هرگز Secret را هاردکد نکنید

```python
# .env
DISCORD_TOKEN=your_token_here
```

```python
# main.py
from dotenv import load_dotenv
import os
load_dotenv()
bot.run(os.getenv("DISCORD_TOKEN"))
```

**فایل `.env` را فوراً به `.gitignore` اضافه کنید.**

### 26.2 اصل کمترین دسترسی برای Intent

فقط intentهایی را فعال کنید که واقعاً استفاده می‌کنید. `Intents.all()` در production هم ریسک امنیتی است و هم بار اضافه می‌سازد.

### 26.3 بررسی پرمیشن برای هر دستور مخرب

```python
@bot.command()
@commands.has_permissions(ban_members=True)
@commands.bot_has_permissions(ban_members=True)
async def ban(ctx, member: discord.Member, *, reason="No reason"):
    await member.ban(reason=reason)
```

### 26.4 برای دستورهای کند زود `defer` کنید

```python
await interaction.response.defer(thinking=True)
# … کار طولانی …
await interaction.followup.send("Done!")
```

### 26.5 از اجرا در DM جلوگیری کنید

```python
if ctx.guild is None:
    return await ctx.send("This command only works in a server.")
```

### 26.6 سشن‌های HTTP را تمیز ببندید

```python
@bot.event
async def on_disconnect():
    logging.info("Disconnected — reconnecting automatically")
```

### 26.7 نسخه‌ی وابستگی را پین کنید

```
discord.py==2.7.1
python-dotenv==1.0.1
```

### 26.8 با یک سرور staging تست کنید

یک سرور خصوصی «dev» و یک توکن بات دوم برای تست بسازید — هرگز دستورهای مخرب را روی سرور اصلی تست نکنید.

---

## 27. عیب‌یابی — ۲۵ خطای رایج

| # | علامت/خطا | علت | راه‌حل |
|---|---|---|---|
| 1 | `on_message` اجرا نمی‌شود | intent مربوط به `message_content` خاموش است | intent ویژه را فعال کنید + `intents.message_content = True` |
| 2 | `TypeError: __init__() missing 'intents'` | در v2 دادن intents اجباری است | `intents=...` را پاس بدهید |
| 3 | دستورات اسلش ظاهر نمی‌شوند | Tree سینک نشده | `await bot.tree.sync()` (برای توسعه: sync گیلدی) |
| 4 | «The application did not respond» | ظرف ۳ ثانیه پاسخی داده نشده | `defer()` کنید سپس `followup.send()` |
| 5 | `403 Forbidden` هنگام ارسال | پرمیشن کانال کم است | `channel.permissions_for(guild.me)` را چک کنید |
| 6 | `404 Not Found` | ID اشتباه / آبجکت حذف شده | دوباره `fetch` کنید |
| 7 | `RuntimeWarning: coroutine was never awaited` | `await` فراموش شده | قبل از فراخوانی `await` بگذارید |
| 8 | `AttributeError: 'NoneType' object has no attribute …` | `get_x()` مقدار `None` داده | از `fetch_x()` یا شرط `if obj:` استفاده کنید |
| 9 | `on_member_join` اجرا نمی‌شود | intent اعضا خاموش است | intent ویژه‌ی `members` را فعال کنید |
| 10 | `on_reaction_add` پیام‌های قدیمی را نمی‌گیرد | پیام در کش نیست | از `on_raw_reaction_add` استفاده کنید |
| 11 | callback دکمه اجرا نمی‌شود | `custom_id` تکراری / View منقضی شده | `custom_id` یکتا بدهید؛ `timeout` را بیشتر کنید |
| 12 | `Invalid Form Body` برای Embed | طول فیلدها از حد گذشته | محدودیت‌های 256/1024/4096/25/6000 را رعایت کنید |
| 13 | اسپم خطای `CommandOnCooldown` | Cooldown تنگ است | bucket را بزرگ‌تر کنید یا `max_concurrency` بگذارید |
| 14 | بات رندوم آفلاین می‌شود | Exception هندل‌نشده در event | لاگ سراسری `on_error` اضافه کنید |
| 15 | `LoginFailure: Improper token` | توکن اشتباه/Regenerate شده | از Developer Portal دوباره بسازید |
| 16 | ویس چیزی پخش نمی‌کند | FFmpeg نصب نیست/در PATH نیست | FFmpeg را نصب و `ffmpeg -version` را تست کنید |
| 17 | `OpusNotLoaded` | پکیج voice نصب نیست | `pip install discord.py[voice]` |
| 18 | `create_thread` در Forum خطا می‌دهد | پیام شروع ندارد | `content=` / `embed=` / `file=` بدهید |
| 19 | بات در Stage نمی‌تواند صحبت کند | بات Speaker نیست | `await member.request_to_speak()` |
| 20 | رویدادهای AutoMod بی‌صدا هستند | intent درست فعال نیست | `auto_moderation_execution` را فعال کنید |
| 21 | ساخت Scheduled Event خطا می‌دهد | `entity_type` ندارید | `entity_type=` یا یک کانال مشخص بدهید |
| 22 | `edit_message` بعد از ۱۵ دقیقه fail می‌شود | پنجره Interaction تمام شده | از `edit_original_response()` استفاده کنید |
| 23 | `tasks.loop` قبل از آماده شدن اجرا می‌شود | زود استارت شده | در `before_loop` صبر کنید تا `wait_until_ready()` |
| 24 | لوپ قطع/وصل شدن Shard | سرور زیاد و بدون sharding | به `AutoShardedBot` مهاجرت کنید |
| 25 | Cog بی‌صدا لود نمی‌شود | Exception داخل `setup()` | لود را داخل `try/except` بگذارید و لاگ بگیرید |

---

## 28. پروژه‌ی کامل قابل اجرا — «Studio Bot»

یک بات کوچک اما **شبیه Production** که این‌ها را نشان می‌دهد: **dotenv، intent، cog، دستور اسلش، دکمه، مودال، embed، مدیریت خطا، task پس‌زمینه و logging**.

### `requirements.txt`

```
discord.py==2.7.1
python-dotenv==1.0.1
```

### `.env`

```
DISCORD_TOKEN=your_token_here
GUILD_ID=123456789012345678
```

### `main.py`

```python
import asyncio
import logging
import os

import discord
from discord.ext import commands
from dotenv import load_dotenv

load_dotenv()

logging.basicConfig(level=logging.INFO,
                    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s")

intents = discord.Intents.default()
intents.message_content = True
intents.members = True

bot = commands.Bot(command_prefix="!", intents=intents)
GUILD = discord.Object(id=int(os.getenv("GUILD_ID", "0")))

@bot.event
async def on_ready():
    logging.info("Logged in as %s (%s)", bot.user, bot.user.id)
    try:
        synced = await bot.tree.sync(guild=GUILD)
        logging.info("Synced %d guild commands", len(synced))
    except Exception:
        logging.exception("Slash sync failed")

async def main():
    async with bot:
        for ext in ("cogs.general", "cogs.modals", "cogs.tasks"):
            await bot.load_extension(ext)
        await bot.start(os.getenv("DISCORD_TOKEN"))

if __name__ == "__main__":
    asyncio.run(main())
```

### `cogs/general.py`

```python
import discord
from discord import app_commands
from discord.ext import commands

class General(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @app_commands.command(name="ping", description="Check latency")
    async def ping(self, interaction: discord.Interaction):
        await interaction.response.send_message(f"🏓 {round(self.bot.latency * 1000)} ms")

    @app_commands.command(name="embed", description="Show a demo embed")
    async def embed(self, interaction: discord.Interaction):
        e = discord.Embed(title="Demo", description="A complete embed.", colour=discord.Colour.blurple())
        e.add_field(name="Field 1", value="Value 1", inline=True)
        e.add_field(name="Field 2", value="Value 2", inline=True)
        e.set_footer(text="Studio Bot")
        await interaction.response.send_message(embed=e)

    @app_commands.command(name="button", description="Show a button")
    async def button(self, interaction: discord.Interaction):
        view = discord.ui.View(timeout=60)
        btn = discord.ui.Button(label="Say hi", style=discord.ButtonStyle.primary, emoji="👋")

        async def cb(itx: discord.Interaction):
            await itx.response.send_message(f"Hi {itx.user.mention}!", ephemeral=True)

        btn.callback = cb
        view.add_item(btn)
        await interaction.response.send_message("Press it!", view=view)

async def setup(bot):
    await bot.add_cog(General(bot))
```

### `cogs/modals.py`

```python
import discord
from discord.ext import commands

class FeedbackModal(discord.ui.Modal, title="Feedback"):
    name = discord.ui.TextInput(label="Your name")
    msg  = discord.ui.TextInput(label="Feedback", style=discord.TextStyle.paragraph, max_length=500)

    async def on_submit(self, interaction: discord.Interaction):
        await interaction.response.send_message(
            f"Thanks {self.name.value}! We got: {self.msg.value[:80]}…", ephemeral=True
        )

class Modals(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @discord.app_commands.command(name="feedback", description="Open the feedback modal")
    async def feedback(self, interaction: discord.Interaction):
        await interaction.response.send_modal(FeedbackModal())

async def setup(bot):
    await bot.add_cog(Modals(bot))
```

### `cogs/tasks.py`

```python
import discord
from discord.ext import commands, tasks

class Loops(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        self.counter = 0
        self.heartbeat.start()

    def cog_unload(self):
        self.heartbeat.cancel()

    @tasks.loop(minutes=1.0)
    async def heartbeat(self):
        self.counter += 1
        self.bot.dispatch("heartbeat", self.counter)

    @heartbeat.before_loop
    async def before(self):
        await self.bot.wait_until_ready()

async def setup(bot):
    await bot.add_cog(Loops(bot))
```

**اجرای پروژه:**

```bash
python -m venv .venv && source .venv/bin/activate   # ویندوز: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

---

## 29. چیت‌شیت جامع

### 🔑 Importها

```python
import discord
from discord import app_commands, ui
from discord.ext import commands, tasks
```

### ⚙️ راه‌اندازی بات

```python
intents = discord.Intents.default()
intents.message_content = True
intents.members = True
bot = commands.Bot(command_prefix="!", intents=intents)
```

### 💬 ارسال / ریپلای / Embed / فایل

```python
await ctx.send("hi")
await ctx.reply("hi")
await ctx.send(embed=embed)
await ctx.send(file=discord.File("img.png"))
```

### 👤 عضو و نقش

```python
await member.timeout(timedelta(minutes=10))
await member.add_roles(role)
await member.ban(reason="spam")
```

### 🧹 پاکسازی

```python
await channel.purge(limit=10)
await message.delete()
```

### 🔘 View / دکمه

```python
view = discord.ui.View(timeout=60)
view.add_item(discord.ui.Button(label="OK", style=discord.ButtonStyle.success))
await ctx.send("Pick:", view=view)
```

### ⏱️ Task loop

```python
@tasks.loop(minutes=5)
async def job(): ...
job.start()
```

### 🔒 بررسی پرمیشن

```python
@commands.has_permissions(manage_messages=True)
@commands.bot_has_permissions(manage_messages=True)
```

---

<div align="center">

**نسخه ۲.۰.۰ — discord.py v2.7.1 — آماده برای کپی/پیست و Production**  
ساخته‌شده با ❤️ برای کامیونیتی discord.py

</div>

</div>
