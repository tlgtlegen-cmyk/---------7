# CampusConnect — бақылау тест жауаптары

1. **ASP.NET Core жобасын Release режимінде publish командасы:** `dotnet publish -c Release`
   - Нұсқаны оптимизацияланған Release конфигурациясында шығаруға арналған.

2. **Production Stack Trace көрсетпеу:** `ExceptionHandler` қолданылып, толық мәлімет ILogger арқылы журналға жазылуы керек.
   - Пайдаланушыға тек қауіпсіз қате беті беріледі.

3. **IIS серверіне қажет модуль:** `ASP.NET Core Module V2 (AspNetCoreModuleV2)`.
   - IIS сұрауларын ASP.NET Core процесіне бағыттайды.

4. **Кодты белгілі жолда тоқтататын құрал:** Breakpoint.
   - Қатарда орындауды тоқтатып Watch және Call Stack қолдануға мүмкіндік береді.

5. **Connection String сақтау орны:** Git репозиторийінде сақталмайды.
   - Environment variable, IIS environment settings немесе secret manager қолданылады.

6. **IIS Application Pool параметрі:** `No Managed Code`.
   - ASP.NET Core Module өз процесін басқарады.

7. **Publish алдында:** резервтік көшірме және migration жоспары.
   - Дерекқорды қате migrate етуден және деректердің жоғалуынан қорғайды.

8. **Журналдау интерфейсі:** `ILogger<T>`.
   - Типке қатысты категориямен қате және маңызды оқиға жазылады.

9. **Publish нұсқасын тексеру:** таза ортадағы Smoke Test.
   - Басты бет, login, static және дерекқор байланысы тексеріледі.

10. **Сәтсіз жариялаудан қалпына келтіру:** Rollback жоспары.
   - Алдыңғы publish және дерекқор резервтік көшірмесін қалпына келтіреді.

