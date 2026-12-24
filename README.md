# NO RESPECT V2 — Global Gaming Network
Free community beta. No payments or paid premium features.

## Railway setup (Turkish)
1. Önce ayrı bir test Discord sunucusu ve PostgreSQL veritabanı kullan. Mevcut veritabanını yedekle.
2. Bu klasörü GitHub reposuna yükle. Railway Dockerfile ile deploy eder.
3. Variables: TOKEN, GUILD_ID, DATABASE_URL. SETUP_ENABLED=true sadece kurulum sırasında.
4. Discord Developer Portal > Bot: Server Members Intent ve Message Content Intent açık olmalı. Botu bot ve applications.commands scope ile davet et. Testte kanal/rol yönetimi, mesaj yönetimi, üyeleri taşıma, mesaj gönderme ve okuma yetkileri ver; bot rolü oluşturulan rollerden yukarıda olmalı.
5. Sunucu sahibi /setup çalıştırır. Mevcut kanallar silinmez; aynı isimli V2 kategorilerinin izinleri ve alt kanallarının izinleri eşitlenir. Eski Türkçe kanallar ayrıca elle arşivlenmelidir. SETUP_ENABLED=false yap.
6. /roles, /rank, /daily, /store, /apply, /lfg, /ticket, /voice, /leaderboard komutlarını test et. Başvuru değerlendirmesi için Recruitment Team rolünü yalnız güvenilir kişilere elle ver. Diğer personel rolleri varsayılan olarak yetkisizdir; yetkileri elle tanımla.

## Implemented
15 game categories, game/region/platform/style/notification selection, verification, XP levels and leaderboard, daily coins, two cosmetic reward roles, eight staff application departments and manual trial acceptance, LFG with join/leave/close and one-hour expiry enforcement, private tickets, temporary voice channels, basic message anti-spam/invite filtering, early join roles (count starts at V2 launch).

## Limitations
Syntax checked only; no live Discord or PostgreSQL integration test. Not production-ready. Existing legacy XP table is reused if the same DB is used. Old warning data is not deleted but moderation commands are not migrated. Legacy source is archived as non-executable text. Tournament/giveaway channels are placeholders, not automated systems. No automated trial promotion, advanced anti-nuke, prestige, weekly missions, payment system, graphical profile cards, full cosmetic customization, or automatic LFG voice creation yet. Voice XP uses eligibility sampling, not actual speech detection. Review existing role names/permissions before setup, especially on an existing guild. Use a fresh test guild first. Application records are stored in PostgreSQL; restrict access and define retention policy before public launch.

## Clean rebuild
Set SETUP_ENABLED=true, put the bot role above all removable roles, grant Administrator, and run `/reset confirm:RESET` as server owner. This permanently deletes existing channels and their messages and removable roles. Managed roles, @everyone, members and XP database are retained. Community-required channels may need Community disabled first. Watch Railway logs for progress; do not restart during setup. Set SETUP_ENABLED=false after completion. Styled channels use emoji prefixes; Discord does not support arbitrary channel name colors.

## 4.1.0 — Department permissions and voice expansion
Use `/reset confirm:RESET` only on an empty or backed-up guild. This deletes channels and removable roles. Existing database XP is preserved. The guild owner retains full Discord permissions; staff roles do not receive Administrator or Manage Roles. Assign leadership roles manually as owner. Moderation permissions are native Discord permissions; department rooms are private to the assigned team and leadership. Recruitment answers are restricted to Recruitment and leadership (Discord administrators can always bypass channel restrictions). Each of the 15 games has two duo and two team rooms. Existing setup names changed; use reset rather than setup to avoid duplicates. Live Discord permission and database integration tests are still required.
