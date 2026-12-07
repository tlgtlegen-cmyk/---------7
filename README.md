# CampusConnect — студент профилдерін басқару жүйесі

## Жоба сипаттамасы
CampusConnect — Айшаға арналған ASP.NET Core MVC студент профилдерін басқару жүйесі. Жоба студенттерді тізімдеу, іздеу, беттеу, профиль суреттерін жүктеу және рөлдер негізінде қатынасты шектеу мүмкіндігін береді.

## Қолданылған технологиялар
- .NET 10 және ASP.NET Core MVC
- C#
- Entity Framework Core 10
- SQLite
- ASP.NET Core Identity
- Razor Views
- xUnit және WebApplicationFactory

## Архитектура
- `Controllers/` — HTTP сұраулары және рұқсатты өңдеу
- `Models/` — студент және Identity пайдаланушы модельдері
- `ViewModels/` — тіркелу, кіру және студент формалары
- `Data/AppDbContext.cs` — Identity және студент дерекқорын қосудың құрамдас бөлігі
- `Services/ProfileImageStorage.cs` — JPEG/PNG суреттерін қауіпсіз сақтау
- `Views/` — Razor интерфейсі
- `Migrations/` — EF Core migration тарихы
- `Tests/` — автоматтандырылған тесттер
- `docs/` — тест, debugging, deployment және қорғау құжаттары

## Функционалдық мүмкіндіктер
- Тіркелу, кіру және шығу
- Admin және Student рөлдері
- Admin үшін студент қосу, өзгерту және жою
- Барлық аутентификацияланған пайдаланушыларға тізім және профильді көру
- Аты, тегі және мамандық бойынша іздеу
- Беттеу және іздеу сүзгісін сақтау
- JPEG/PNG профиль суретін тексеріп жүктеу
- Developer және Production қате өңдеу режимдері

## Жүйелік талаптар
- Windows 10/11 немесе Linux/macOS
- .NET 10 SDK
- SQLite
- IIS қолданса: IIS пен сәйкес .NET 10 Hosting Bundle

## Орнату
```powershell
dotnet restore CampusConnect.slnx
dotnet tool install --global dotnet-ef --version 10.0.15
```

## Іске қосу
```powershell
dotnet run --project CampusConnect.csproj
```
Әзірлеу интерфейсі үшін http://localhost:5200 немесе https://localhost:7175 адресін қолданыңыз.

## Дерекқор конфигурациясы
Негізгі әзірлеу конфигурациясы `appsettings.json` ішінде SQLite дерекқорын көрсетеді:
- Дерекқор файлы: `campusconnect.db`
- Миграцияларды қосымша іске қосу автоматтандырылмаған.

Өндірісте connection string-ті құпия ретінде environment variable арқылы беріңіз:
```powershell
$env:ConnectionStrings__DefaultConnection = "Data Source=C:\inetpub\campusconnect\campusconnect.db"
$env:ASPNETCORE_ENVIRONMENT = "Production"
```

## Migration қолдану
Жариялаудан бұрын резервтік көшірме жасаңыз және миграцияны тексеріңіз:
```powershell
Copy-Item campusconnect.db campusconnect.db.backup
dotnet ef migrations list --context AppDbContext
dotnet ef database update --context AppDbContext
```

## Environment Variables
```powershell
$env:ADMIN_EMAIL = "<құрылатын әкімші электрондық поштасы>"
$env:ADMIN_PASSWORD = "<күшті уақытша құпиясөз>"
```
Нақты құпия мәндерді файлға немесе Git тарихына жазбаңыз. Қажет болса `dotnet user-secrets init` және `dotnet user-secrets set "ADMIN_PASSWORD" "<value>"` қолданыңыз.

## Тестілеу
```powershell
dotnet test Tests/CampusConnect.Tests.csproj -c Release
```
Тесттер `Tests/CampusConnectTests.cs` ішінде орналасқан. Нақты нәтижелер [docs/TEST_REPORT.md](docs/TEST_REPORT.md) файлын қамтиды.

## Release Build
```powershell
dotnet restore CampusConnect.slnx
dotnet build CampusConnect.slnx -c Release
```

## Publish
```powershell
dotnet publish CampusConnect.csproj -c Release -o ./publish
$env:ASPNETCORE_ENVIRONMENT = "Production"
dotnet .\publish\CampusConnect.dll
```

## IIS Deployment
1. IIS және сәйкес .NET 10 Hosting Bundle орнату.
2. `publish` мазмұнын сервер бумасына көшіру.
3. IIS сайтын және Application Pool-ды жасау.
4. Application Pool `.NET CLR` параметрін `No Managed Code` ету.
5. `IIS_IUSRS` немесе Pool identity-ға дерекқор бумасына Modify рұқсатын беру.
6. IIS environment variable ретінде `ASPNETCORE_ENVIRONMENT=Production` орнату.
7. HTTPS binding және сертификатты баптау.
8. Толық нұсқаулық: [docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md).

## Қауіпсіздік
- Парольдерді Git репозиторийіне жазбаңыз.
- Production Stack Trace-ін пайдаланушыға көрсетпеңіз.
- Антифоржері және Identity cookie қауіпсіздігі қолданылған.
- Рөлдерге негізделген маршруттар `[Authorize(Roles = "Admin")]` арқылы шектелген.
- Профиль суреттері 2 МБ шегімен және JPEG/PNG сигнатурасымен тексеріледі.

## Жиі кездесетін қателер
- `HTTPS_PORT` белгіленбеген кезде HTTPS redirection ескерту беруі мүмкін; Production үшін HTTPS URL-ды баптаңыз.
- SQLite бумасына жазу рұқсаты болмаса, дерекқор немесе сурет жүктелмейді.
- IIS-тегі Application Pool No Managed Code күйінде болмауы керек.
- Әкімші құпия ақпаратын production environment ішінде бермей, логқа жазбаңыз.
