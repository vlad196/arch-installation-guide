### Bottles
**Установка через flatpak:**

```bash
flatpak install flathub com.usebottles.bottles      
```

#### Доступ к префиксам steam
**К Steam не из Flatpak**
```bash
flatpak override --user com.usebottles.bottles --filesystem=xdg-data/Steam
```
**К Steam из Flatpak**
```bash
flatpak override --user com.usebottles.bottles --filesystem=~/.var/app/com.valvesoftware.Steam/data/Steam
```

**Или через paru**
```bash
paru -S bottles
```

#### Sketchup:
Зависимости:
Библиотеки vsredist2019 dotnet48 allfonts
