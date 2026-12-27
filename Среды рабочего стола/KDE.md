### Установка:
```bash
runuser -u vlad paru -Sy --needed plasma-meta kde-{graphics,system,utilities,multimedia,network,pim,sdk}-meta power-profiles-daemon kde-cdemu-manager  xdg-desktop-portal-gtk
```

```bash
runuser -u vlad paru -S --asdep --needed {flatpak,plymouth}-kcm cracklib galera judy perl-dbd-mariadb python-{mysqlclient,libevdev,pyudev,yaml,gobject,lsp-server}  gtk3 gtk4 sshfs kplotting kleopatra languagetool unrar p7zip lzop lrzip arj dosfstools fatresize {exfat,nilfs}-utils {a,h}spell speech-dispatcher gst-libav kimageformats cryfs s-nail catdoc libappimage quota-tools freetds bluez-obex libwmf libopenraw webp-pixbuf-loader kdenetwork-filesharing gvfs-smb
```

**Опциональные зависимости приложений KDE:**
```bash
runuser -u vlad paru -S --asdeps --needed \
  gvfs-mtp gvfs-gphoto2 gvfs-afc \
  unarchiver jxrlib \
  udisks2-btrfs udisks2-lvm2 libblockdev-dm \
  python-mccabe python-pycodestyle python-pydocstyle python-pyflakes \
  python-pylint python-rope autopep8 flake8 yapf python-whatthepatch \
  lua-language-server typescript-language-server \
  vscode-json-languageserver vscode-css-languageserver vscode-html-languageserver \
  texlab python-pure-eval python-executing
```
>[!NOTE]
>`gvfs-mtp`/`gvfs-gphoto2`/`gvfs-afc` — доступ к Android (MTP), камерам (PTP) и iPhone/iPad (AFC) в GTK/Nautilus; `unarchiver` — дополнительные архивы (RAR) для Ark/Okular; `jxrlib` — формат JPEG XR для `kimageformats`; `udisks2-btrfs`, `udisks2-lvm2` и `libblockdev-dm` — работа udisks2 и KDE Partition Manager с Btrfs, LVM и device-mapper; пакеты `python-*` и LSP-серверы — автодополнение, линтеры и форматирование в Kate (Python, Lua, TypeScript/JS, JSON, CSS/HTML, LaTeX); `python-pure-eval` и `python-executing` — более подробные stacktrace в отчётах DrKonqi (Sentry).
>
>Если установлен Firefox, для интеграции с Plasma дополнительно установить: `paru -S --asdeps --needed firefox-extension-plasma-integration`.

>[!NOTE]
>Экранная клавиатура: в Plasma используется нативная `plasma-keyboard` (входит в метапакет plasma, отдельно ставить не нужно). `maliit-keyboard` больше не требуется и отсутствует в репозиториях — в нём нет звуковых ассетов, а демон спамит в лог.

>[!NOTE]
>Для роли phonon backend всегда выбрать VLC, т.к. на сегодня нормально [только он и поддерживается](https://community.kde.org/Distributions/Packaging_Recommendations#Non-Plasma_packages).
>При выборе tesdate нужно быть внимательней! Наш регион 96

**Включить экранный менеджер:**
```bash
systemctl enable plasmalogin.service
```
>[!NOTE]
> На данный момент SDDM ушёл на второй план у KDE Plasma и сейчас рекомендуется использовать plasma-login

Включаем power-profiles-daemon для powerdevil:
```bash
sudo systemctl enable power-profiles-daemon.service
```
Сканируем lm_sensors доступные датчики устройств (для корректного отображения датчиков в настройках KDE plasma):

```bash
sensors-detect
```

#### Для плавного перехода plymouth, нужно прописать следующее:
**Для начала создать папку, если её нет:**
```bash
mkdir /etc/systemd/system/display-manager.service.d
```
**Добавить юнит:**
```bash
cat << _EOF_ > /etc/systemd/system/display-manager.service.d/plymouth.conf
[Unit]
Conflicts=plymouth-quit.service
After=plymouth-quit.service rc-local.service plymouth-start.service systemd-user-sessions.service
OnFailure=plymouth-quit.service

[Service]
ExecStartPost=-/usr/bin/sleep 30
ExecStartPost=-/usr/bin/plymouth quit --retain-splash
_EOF_
```


# KDE настройка после перезагрузки
### Файловые диалоги (file picker):
В KDE-сессии диалог выбора файла выглядит по-разному в зависимости от тулкита:

| Тип приложения | Какой диалог | Что нужно |
|----------------|---------------|------------|
| Qt6 (в т.ч. не-KDE: qbittorrent, wireshark, sigil) | KDE | ничего: `plasma-integration` даёт `KDEPlasmaPlatformTheme6` |
| Qt5 (openscad, makemkv, pulseview) | свой QFileDialog | `QT_QPA_PLATFORMTHEME=xdgdesktopportal` для конкретного приложения |
| GTK3/GTK4 (nautilus, inkscape, lutris, virt-manager) | свой GTK-диалог | `GTK_USE_PORTAL=1` (уже задан в `10-wayland.conf`) |
| Flatpak (любой тулкит) | KDE | ничего: уже идёт через портал |

>[!NOTE]
>`plasma-integration` 6 больше не включает Qt5-плагин темы, поэтому Qt5-приложения не могут получить KDE-диалог автоматически. Задавать `QT_QPA_PLATFORMTHEME` глобально не стоит — это переключит и Qt6-приложения с Breeze. Лучше прописать переменную только нужному приложению в его `.desktop` (или `flatpak override --env=`).

>[!NOTE]
>`GTK_USE_PORTAL=1` включает файловый портал, но шрифты и тему GTK-приложения получают через Settings-портал. В KDE по умолчанию его обслуживает `xdg-desktop-portal-kde`, который не знает GNOME-ключи. Если нужны GNOME-настройки в Flatpak GTK-приложениях — направить `org.freedesktop.impl.portal.Settings` в `gtk` (см. раздел «Портал настроек GNOME»).

### Настройка Dolphin:
**Добавить недостающие опциональные thumbnails для файлов:**
```bash
paru -S --asdeps --needed libheif taglib
```
**Добавить дополнительные thumbnails для файлов:**
```bash
paru -S --needed libheif resvg raw-thumbnailer kde-thumbnailer-apk
```

### KDE PIM (Akonadi)
>[!NOTE]
>При старте KDE PIM 26.08 пишет `Agent instance ... has no agent account interface` на каждого агента Akonadi. Это предупреждение upstream: агенты при этом запускаются и работают. Если почта, календарь и контакты синхронизируются — игнорировать.
>
>Если PIM не нужен, автозапуск Akonadi можно отключить; это уберёт и фоновые процессы, и предупреждения. Если нужен — оставить.
>
>Ошибки `Запись не найдена, ключ: ... , папка: Akonadi Google` и `Unable to read password` означают, что ресурс не нашёл пароль в KWallet. Переавторизовать Google в System Settings → Online Accounts и проверить запись в KWallet.

### Baloo
>[!NOTE]
>Baloo индексирует содержимое файлов для поиска в KRunner и Dolphin; индекс может занимать несколько ГиБ (в проверенной системе — около 4 ГиБ при 600 тыс. файлов). Проверить состояние: `balooctl6 status`, размер индекса: `balooctl6 indexSize`.
>
>По умолчанию индексируется весь `$HOME`. Если домашний каталог большой (репозитории, кэши, игры), лучше индексировать только диск с данными и исключить мусорные каталоги. Настройка хранится в `~/.config/baloofilerc`:

**Настроить индексацию только `/mnt/storage` с исключениями:**
```ini
[Basic Settings]
Indexing-Enabled=true

[General]
folders[$e]=/mnt/storage/
exclude folders[$e]=/mnt/storage/.Trash-1000/,/mnt/storage/$$RECYCLE.BIN/,/mnt/storage/System Volume Information/,/mnt/storage/msdownld.tmp/,/mnt/storage/lost+found/,/mnt/storage/Загрузки/lost+found/,/mnt/storage/vms/,/mnt/storage/YandexDisk/Удаленные/,/mnt/storage/YandexDisk/.sync/
```
>[!NOTE]
>В ключах с суффиксом `[$e]` KConfig раскрывает переменные окружения (`$HOME`), поэтому для literal-каталога `$RECYCLE.BIN` нужно экранирование `$$RECYCLE.BIN`. Пути с пробелами (например, `System Volume Information`) указываются как есть.
>
>Исключаются корзины (`.Trash-1000`, `$RECYCLE.BIN`), системные метаданные Windows (`System Volume Information`), временные/потерянные каталоги (`msdownld.tmp`, `lost+found`), образы VM (`vms`), удалённые файлы и служебный `.sync` Яндекс.Диска.

**Включить индексацию:**
```bash
balooctl6 enable
balooctl6 status
```
>[!NOTE]
>Для уже существующего индекса от `$HOME` можно очистить старую базу: `balooctl6 purge`, затем снова `balooctl6 enable`. Исторические coredump'ы `baloo_file_extractor` в `coredumpctl` не означают, что индексатор сломан сейчас: проверять новые записи после текущей загрузки.

### Автозагрузка:
**Сделать автозагрузку usbguard:**
```bash
cat << _EOF_ > $HOME/.config/autostart/usbguard-qt.desktop
[Desktop Entry]
Categories=System;
Comment=USBGuard-Qt
Exec=usbguard-qt
GenericName=USBGuard
Icon=usbguard-icon
Keywords=USB;USBGuard;Qt;
Name=USBGuard
TryExec=usbguard-qt
Type=Application
_EOF_
```

**Сделать автозагрузку yd-go:**
```bash
cat << _EOF_ > $HOME/.config/autostart/yd-go-applet.desktop
[Desktop Entry]
Categories=System;
Comment=Yandex-disk QT applet
Exec=yd-go
GenericName=Yandex Disk
Keywords=Yandex Disk;yd-go;Qt;
Name=yd-go-applet
TryExec=yd-go
Type=Application
_EOF_
```

### Закрепление приложений
>[!NOTE]
>Plasma ищет `.desktop` по имени, указанному в закреплённом ярлыке. Если приложение установлено как `fi.skyjake.Lagrange.desktop`, а ярлык ссылается на `lagrange.desktop`, в логе появится `Failed to find service for Unity Launcher "lagrange.desktop"`, и ярлык не запустится. Перезакрепить приложение из меню (правильный ID — `fi.skyjake.Lagrange.desktop`).

### Включение темы breeze для приложений GTK в Flatpak.

**Удостовериться, что установлены порталы gtk:**
```bash
paru -S --asdep xdg-desktop-portal-gtk
```
**Для приложений GTK ставим тему breeze:**
```bash
flatpak install flathub org.gtk.Gtk3theme.Breeze
```
**Глобально внедряем папку с GTK настройками:**
```bash
mkdir -p ~/.local/share/flatpak/overrides && \
cat << _EOF_ > $HOME/.local/share/flatpak/overrides/global
[Context]
filesystems=xdg-config/gtk-3.0:ro;xdg-config/gtk-4.0:ro;
_EOF_
```

### Портал настроек GNOME
>[!NOTE]
>`xdg-desktop-portal-kde` не реализует `org.gnome.desktop.interface` и `org.gnome.desktop.wm.preferences`, поэтому в логе появляется `Namespace ... is not supported`. Для KDE это не ошибка: настройки GTK-приложений обычно берутся из `~/.config/gtk-3.0/settings.ini`.
>
>Если нужны GNOME-настройки в Flatpak GTK-приложениях, направить Settings-портал в `gtk`.

**Создать `portals.conf`:**
```bash
mkdir -p ~/.config/xdg-desktop-portal
cat << _EOF_ > ~/.config/xdg-desktop-portal/portals.conf
[preferred]
default=kde
org.freedesktop.impl.portal.Settings=gtk
_EOF_
```
**Перезапустить порталы:**
```bash
systemctl --user restart xdg-desktop-portal.service plasma-xdg-desktop-portal-kde.service xdg-desktop-portal-gtk.service
```

### Настройка ufw для kdeconnect:
Создание правила:
```bash
cat << _EOF_ > /etc/ufw/applications.d/ufw-kde-connect
[KDE Connect]
title= KDE Connect
description=KDE Connect makes your phone and computer work better together
ports=1714:1764/tcp|1714:1764/udp
_EOF_
```
Разрешение правила:
```bash
sudo ufw allow "KDE Connect"
```
>[!NOTE]
>`TypeError ... DeviceDelegate.qml` и `BackgroundAppItem.qml` — предупреждения QML upstream. Если апплет KDE Connect и системный трей отображаются нормально, ничего делать не нужно. Если список устройств пустой — переподключить телефон/устройство.

### Оптимизация Firefox
Включить file picker Dolphin в Firefox:
В about:config искать `widget.use-xdg-desktop-portal.file-picker`, изменить значение на `1`

>[!NOTE]
>Глобальный эквивалент для всех GTK-приложений — `GTK_USE_PORTAL=1` в `/etc/environment.d/10-wayland.conf` (см. секцию «Переменные для wayland»).

Для интеграции KDE MIME type системы, прокси и file-dialog, сделать символическую ссылку MIME базы:
```bash
ln -s ~/.config/mimeapps.list ~/.local/share/applications/mimeapps.list
```

### Включить Numlock в самой kde:
```bash
sed -i "/\[\$Version\]/{
n
n
a\\
\[Keyboard\]\\
NumLock=0 \n
}" $HOME/.config/kcminputrc
```

### Добавление аватара:
```bash
sudo curl -o /var/lib/AccountsService/icons/vlad https://besplatnye-programmy.com/uploads/posts/2021-04/1617720980_arch-linux.png
```
