# CampusConnect — Debugging нұсқаулығы

## Қолданылатын құралдар
- VS Code Run and Debug
- ILogger
- EF Core SQL логтары
- xUnit тесттері

## Breakpoint
1. `StudentsController.cs` ішіндегі Create/Edit/Delete методына breakpoint қойыңыз.
2. `AccountController.cs` ішіндегі Login/Register методына breakpoint қойыңыз.
3. F5 басып Debug режимін іске қосыңыз.

## Step Over
Ағымдағы жолды орындап келесі жолға өту. Қажетсіз ішкі әдіске кірмеу үшін қолданылады.

## Step Into
Әдіс шақыруына кіріп ішкі орындалуды талдау үшін қолданылады.

## Watch
Келесі өрнектерді Watch тізіміне қосыңыз:
- `model.Email`
- `searchString`
- `pageNumber`
- `student.Id`
- `result.Succeeded`
- `storedImage`

## Call Stack
Қате қай Controller → Service → EF Core тізбегінен келіп шыққанын көрсету үшін Call Stack панелі қолданылады.

## Тестке дейін тексерілетін нүктелер
- `ModelState.IsValid`
- Email қайталануын тексеру
- Image MIME және signature
- Identity role-дің бар болуы
- `SaveChangesAsync` нәтижесі
- Search және pageNumber мәндері

## ILogger
Production режимінде толық exception SQL және stack trace тұрғысынан қызмет журналына жазылады, ал қате бетте тек қауіпсіз хабар және RequestId беріледі.

