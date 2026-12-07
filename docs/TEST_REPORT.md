# CampusConnect — тест нәтижелері

## Жобаның тест күні
Тестталды: 7 желтоқсан 2026

## Орындау ортасы
- ASP.NET Core MVC, .NET 10
- SQLite уақытша тест дерекқоры
- xUnit және WebApplicationFactory
- Release конфигурациясы

## Автоматты тесттер

| Test ID | Сценарий | Бастапқы шарт | Орындау қадамдары | Күтілетін нәтиже | Нақты нәтиже | Status |
|---|---|---|---|---|---|---|
| T01 | Дұрыс тіркеу деректері | RegisterViewModel бос емес | Аты, тегі, email және Valid123 құпиясөзін тексеру | Валидация қатесі болмауы | 0 қате | Pass |
| T02 | Қате парольмен кіру моделі | LoginViewModel бар | Қате парольді дұрыс парольмен салыстыру | Қате анықталады | Модель тексерілді, парольлер сәйкес емес | Pass |
| T03 | Student рөлімен admin бетіне кіру | Анонимді клиент | `/Students/Delete/1` және `/Students` сұраулары | Login бетіне redirect | 302/redirect және `/Account/Login` | Pass |
| T04 | Студент жазбасын қосу | SQLite memory дерекқоры | Entity қосу және SaveChanges | Жазба дерекқорда сақталуы | Жазба табылды | Pass |
| T05 | Студент жазбасын өзгерту | Бар студент жазбасы | Мамандығын өзгертіп сақтау | Жаңа мән сақталуы | Жаңа мамандық шықты | Pass |
| T06 | Студент жазбасын жою | Бар студент жазбасы | Entity-ні Remove және SaveChanges | Жазба дерекқордан өшуі | Жазба табылмады | Pass |
| T07 | JPEG/PNG форматын тексеру | PNG сигнатурасы бар файл | ProfileImageStorage арқылы сақтау | Файл қабылдануы және өшірілуі | PASS | Pass |
| T08 | Рұқсат етілмеген файл | `.txt`, text/plain файл | Жүктеуді сақтау қызметіне беру | Файл қабылданбауы | JPEG/PNG қатесі қайтарылды | Pass |
| T09 | Production қате өңдеу | Production WebApplicationFactory | `/Home/DefinitelyMissing` сұрауы | StackTrace/SQL деректері көрсетілмеуі | StackTrace және SQL деректері жоқ | Pass |
| T10 | Publish стиліндегі басты бет | Тест host | `/` сұрауы | Бет 2xx/4xx ауқымында; техникалық stack жоқ | Бет жауап берді, stack жоқ | Pass |
| T11 | Міндетті өрістерді бос қалдыру | RegisterViewModel бос | DataAnnotations тексеру | Аты және Email үшін қате | Қажетті қателер табылды | Pass |
| T12 | Delete/Identity рөлдері | Анонимді клиент және memory DB | Delete және Identity table/rôle тексеру | Қатынас шектелуі және рөлдер жасалуы | Қорғалған және рөлдер бар | Pass |
| T13 | Static files | Тест host | `/css/site.css` сұрауы | 200 және text/css | 200 OK | Pass |
| T14 | Identity tables және рөлдер | SQLite memory дерекқоры | EnsureCreated және Admin/Student рөлдерін қосу | Екі рөл сақталуы | 2 рөл табылды | Pass |
| T15 | Іздеу және беттеу моделі | 7 student, екі мамандық | Computer сөзімен сүзу және беттеу | Сәйкес жазбалар және сүзгі сақталуы | 3 сәйкес жазба | Pass |
| T16 | Профиль суретін тазалау | PNG тест файлы | SaveAsync, содан кейін TryDelete | Сурет сақталуы және өшірілуі | Файл сақталды және өшірілді | Pass |

## Жарияланған нұсқа Smoke Test

| Test ID | Сценарий | Нақты нәтиже | Status |
|---|---|---|---|
| T13-RT1 | Негізгі бет | `http://127.0.0.1:5227/` — 200 OK | Pass |
| T13-RT2 | Login беті | `http://127.0.0.1:5227/Account/Login` — 200 OK | Pass |
| T13-RT3 | Static CSS | `/css/site.css` — 200 OK және text/css | Pass |
| T13-RT4 | Production 404 | `/Home/DefinitelyMissing` — 404, StackTrace=False, SQL=False | Pass |
| T13-RT5 | Ашық workspace publish | `http://127.0.0.1:5228` — Home 200, Login 200, CSS 200, Missing 404 | Pass |

## Қорытынды
- Автоматты тесттер: 16/16 Pass
- Жарияланған нұсқа smoke: 4/4 Pass
- IIS нақты серверге жарияланбады: серверге қолжетімділік берілмеген.

