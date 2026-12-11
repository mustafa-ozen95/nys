# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| ** (her ekleme ve çıkarma) | .ai/rules/modularity.md |
| tests/**, app/** (test yazarken) | .ai/rules/tests.md |
| app/Services/Netconf/**, app/Jobs/**, config/netconf.php | .ai/rules/netconf.md |
| app/Services/Netconf/**, app/Http/Requests/Switching/**, switch controller ve ekranları | .ai/rules/junos.md |
| app/Services/Settings/**, app/Services/Measurement/**, config/settings.php, config/measurement.php, config/sync.php, routes/console.php | .ai/rules/settings.md |
| app/Services/Activity/**, app/Http/Middleware/RecordUserActivity.php, config/activity.php | .ai/rules/record.md |
| resources/views/**, resources/css/**, resources/js/** | .ai/rules/interface.md |
| config/permissions.php, app/Services/Authorization/**, app/Policies/** | .ai/rules/permission.md |
| app/Models/Role.php, app/Models/ApiToken.php, app/Services/Api/**, routes/api.php, app/Http/Controllers/Api/** | .ai/rules/permission-api.md |
| app/Services/Announcement/**, AnnouncementController, config/announcements.php | .ai/rules/announcement.md |
| app/Services/Addressing/**, app/View/Components/Form/IpPicker.php, IP alanı olan form ve istekler | .ai/rules/addressing.md |
| docker/**, Dockerfile, .dockerignore | docker/README.md |
| database/seeders/** | .ai/rules/seeders.md |
| app/Services/Credentials/**, app/Jobs/RotateSwitchPasswordJob.php, config/credentials.php | .ai/rules/passwords.md |
| app/Services/** | .ai/rules/services.md |

**Okuma kuralı:** Büyük kural dosyaları (özellikle `junos.md`, `netconf.md`) baştan sona okunmaz. Önce `grep -n '^#' <dosya>` ile başlıkları al, yalnızca yapılan işle ilgili bölümü satır aralığıyla oku.
