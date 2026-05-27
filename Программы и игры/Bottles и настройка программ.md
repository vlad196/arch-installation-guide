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

##### 360 Content Manager
**Добавляем доступ к необходимым каталогам**
```bash
flatpak override com.usebottles.bottles --filesystem=/mnt/sdb/Xbox\ 360/Tools/
```

#### Sketchup:
Зависимости:
Библиотеки vsredist2019 dotnet48 allfonts
