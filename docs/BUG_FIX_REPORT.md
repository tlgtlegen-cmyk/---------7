# CampusConnect — бұзылған функциялар және түзетулер

## BUG-01: Static files middleware тікелей көрсетілмеген
- Пайда болу себебі: .NET 10 `MapStaticAssets` қолданылады, бірақ конвенциялық `UseStaticFiles()` middleware тізімінде тікелей жоқ еді.
- Файл: `Program.cs`
- Қауіп: IIS немесе басқа публикация режимінде CSS/JS static assets ретсіз немесе күтпеген түрде берілуі мүмкін.
- Түзету: `app.UseHttpsRedirection();` кейін `app.UseStaticFiles();` қосылды.
- Нәтиже: `/css/site.css` үшін 200 OK және `text/css` нәтижесі тексерілді.

## BUG-02: Бар әкімшіге Admin рөлі қосылмауы мүмкін
- Пайда болу себебі: startup логикасы тек жаңа әкімші жасалғанда рөл қосатын еді; бұрыннан бар пайдаланушыға рөл қайта тексерілмейді.
- Файл: `Program.cs`
- Қауіп: environment арқылы админ аккаунты бар, бірақ рөлі жоқ болып, CRUD беттері қолжетімсіз қалуы мүмкін.
- Түзету: бар әкімші табылғанда `IsInRoleAsync("Admin")` тексеріліп, жоқ болса `AddToRoleAsync("Admin")` орындалады.
- Нәтиже: әкімшінің рөлі келесі іске қосылуда қалпына келтіріледі.

## Назар аударылған тұстар
- Register, Login және role protection логикасы сақталды.
- Пайдаланушы құпия сөзі журналға жазылмайды.
- Сәтсіз login әрекеті ILogger арқылы жазылады.

## Debugger нұсқаулығы
1. VS Code-те `.NET 10` Debug конфигурациясын таңдаңыз.
2. Қажетті код жолында Breakpoint қойыңыз:
   - `StudentsController.Create`
   - `AccountController.Login`
   - `ProfileImageStorage.SaveAsync`
3. `F5` немесе Run and Debug арқылы іске қосыңыз.
4. Step Over: ағымдағы жолдағы әдісті кірмей орындату.
5. Step Into: әдістің ішіне кіру.
6. Variables/Watch: `model`, `student`, `result` және `searchString` мәндерін бақылау.
7. Call Stack: шақыру тізбегін және шақырған Controller/Action-ды тексеру.

