# MineFrames access

`access.json` — список лицензионных аккаунтов Minecraft Java, у которых работает мод MineFrames.
Создатели (коллабораторы приватного репозитория MineFrames) проходят по входу в GitHub и без списка.

Менять список могут только коллабораторы этого репозитория:

```powershell
.\tools\access.ps1 add <ник> -Note "кто это"
.\tools\access.ps1 remove <ник>
.\tools\access.ps1 list
```
