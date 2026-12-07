# CampusConnect — дерекқорды жариялауға дайындау

## Мақсат
SQLite дерекқорын және EF Core migration-дарын Application іске қосылғаннан бұрын қауіпсіз әзірлеу.

## 1. Резервтік көшірме
Deployment алдында дерекқордың көшірмесін жасау:
```powershell
Copy-Item campusconnect.db campusconnect.db.backup
Copy-Item campusconnect.db-shm campusconnect.db-shm.backup
Copy-Item campusconnect.db-wal campusconnect.db-wal.backup
```

Іске қосу уақыты:
```powershell
dotnet ef migrations list --context AppDbContext
```

## 2. Migration тексеру
Deployment workstation-да тексеру:
```powershell
dotnet ef migrations list --context AppDbContext
dotnet ef migrations has-pending-model-changes --context AppDbContext
```

Нақты тексеру нәтижесі:
- `20261205115752_InitialCreate`
- `20261206090012_AddIdentityAndAdminRoles`

## 3. Migration қолдану
```powershell
$env:ConnectionStrings__DefaultConnection = "Data Source=C:\inetpub\campusconnect\campusconnect.db"
dotnet ef database update --context AppDbContext
```
Migration-ды IIS application іске қосылуында автоматты орындамау керек.

## 4. Қалпына келтіру
1. IIS сайтты stop жасаңыз.
2. Қолданыстағы SQLite файлын резервке көшіріңіз.
3. Алдынғы `.backup` файлын негізгі дерекқор орнына қайта қойыңыз.
4. Қолданбаны қайта іске қосып, login және студент тізімін тексеріңіз.

## 5. Rollback
- Қолданба үшін алдыңғы publish бумасын қалпына келтіріңіз.
- Дерекқор backup көшірмесін қалпына келтіріңіз.
- Migration кері алмағанда migration нұсқасын сәйкес алдыңғы нұсқамен қолмен/жоспармен қайтарасыз.
- Deployment логын сақтаңыз және қателерді ILogger/Windows Event Log арқылы тексеріңіз.

