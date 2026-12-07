# CampusConnect — IIS Deployment нұсқаулығы

## Нақты мәртебе
Локалды Release publish және smoke test орындалды. Нақты IIS серверіне қолжетімділік болмағандықтан серверге жариялау орындалмады.

## 1. IIS орнату
Windows Features → Internet Information Services (IIS) қызметін қосыңыз.

## 2. Hosting Bundle
Жоба .NET 10 болғандықтан серверге сәйкес Microsoft .NET 10 Hosting Bundle орнатыңыз. Орнатудан кейін IIS және серверді қайта іске қосыңыз.

## 3. ASP.NET Core Module
IIS → Modules бөлімінен `AspNetCoreModuleV2` тіркелгенін тексеріңіз.

## 4. Publish
```powershell
dotnet publish CampusConnect.csproj -c Release -o ./publish
```
`publish` бумасының барлық DLL, `appsettings*.json`, `wwwroot`, Views және runtime файлдарының бар екенін тексеріңіз.

## 5. IIS қолданбасын құру
1. IIS Manager → Sites → Add Website.
2. Site name: `CampusConnect`.
3. Physical path: publish бумасы.
4. Binding: HTTPS және сертификат.

## 6. Application Pool
1. .NET CLR: `No Managed Code`.
2. Managed pipeline: Integrated немесе сервер саясатымен сәйкес.
3. ApplicationPoolIdentity немесе бөлек service account таңдау.

## 7. Бумалық рұқсаттар
App_Data және SQLite бумасына application pool identity үшін Modify рұқсатын беріңіз.

## 8. Environment Variables
IIS → Configuration Editor → `ASPNETCORE_ENVIRONMENT=Production`.
Қажет болса connection string:
- `ConnectionStrings__DefaultConnection`
- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`

## 9. HTTPS
Host header және HTTPS binding орнатыңыз. Сертификат сенімді шығарушыдан алынған немесе ішкі CA арқылы орнатылуы керек.

## 10. Migration
IIS тоғысында migration автоматты орындалмасын. Алдымен desktop/server-backup тәртіппен migration орындаңыз.

## 11. Іске қосу және тексеру
1. Бетті Start жасаңыз.
2. `/` негізгі бетін тексеріңіз.
3. `/Account/Register`, `/Account/Login` тексеріңіз.
4. `/Students` маршрутын тексеріңіз.
5. Static CSS/JS жүктелуін тексеріңіз.
6. Қате бетінде SQL немесе Stack Trace жоқ екенін тексеріңіз.

