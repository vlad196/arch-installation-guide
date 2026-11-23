# Xbox 360 HDD (FATX)

Заметка по подключению внутреннего HDD Xbox 360 (retail, «толстая» приставка) к Arch Linux. Используется FUSE-драйвер `fusefatx`; монтирование выполняется вручную.

## Установка компонентов

**Установить FUSE и FATX-утилиты:**
```bash
sudo pacman -S --needed fuse3
paru -S --needed fatx
```

Пакет `fatx` из AUR предоставляет:
```bash
/usr/bin/fatx
/usr/bin/fusefatx
/usr/bin/mkfs.fatx
/usr/bin/fsck.fatx
/usr/bin/label.fatx
/usr/bin/unrm.fatx
```

**Проверить установку:**
```bash
fusefatx --version
```

**Установить утилиты для диагностики и остановки диска:**
```bash
sudo pacman -S --needed smartmontools hdparm
```

>[!NOTE]
>В AUR сейчас `fatx 1.19-1`. Для чтения HDD этого достаточно. В upstream 1.20 есть мелкие исправления (в частности, создание и переименование файлов с пробелами), но логика раскладки разделов и опций та же.

## Поиск диска

**Показать блочные устройства:**
```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
```

Ориентироваться на диск объёмом около `112G`, подключённый по `usb`, с `FSTYPE=fatx` и без разделов:
```bash
sdc  111,8G  Hard Disk  ...  usb  fatx
```

>[!WARNING]
>Имя устройства может меняться: `/dev/sdb`, `/dev/sdc`, `/dev/sdd` и т.д. Ориентироваться на размер, модель, серийный номер и `TRAN=usb`, а не на букву.

**Проверить SMART (опционально):**
```bash
sudo smartctl -i /dev/sdX
```

## Обычное монтирование

**Создать точку монтирования и назначить владельцем текущего пользователя:**
```bash
sudo mkdir -p /mnt/xbox360
sudo chown "$USER:$USER" /mnt/xbox360
```

**Смонтировать в режиме чтения и записи:**
```bash
sudo fusefatx -b hd -p x2 \
  --uid="$(id -u)" --gid="$(id -g)" \
  -o "allow_other,fsname=/dev/sdX,subtype=fatx" \
  /dev/sdX /mnt/xbox360
```

**Проверить результат:**
```bash
findmnt /mnt/xbox360
ls -la /mnt/xbox360
df -h /mnt/xbox360
```

>[!NOTE]
>`-b hd` — таблица разделов retail HDD Xbox 360. `-p x2` — раздел Data (по умолчанию). `allow_other` нужен, чтобы пользователь мог читать FUSE-монтирование, созданное от root. `--uid` и `--gid` задают владельца файлов.

Если в системе установлен helper `mount.fatx`, можно короче:
```bash
sudo mount -t fatx /dev/sdX /mnt/xbox360
```

## Монтирование только для чтения

Режим только для чтения использовать при первом подключении, для просмотра и копирования данных. Он исключает случайное изменение сохранений, профилей и игровых файлов.

**Смонтировать read-only напрямую через `fusefatx`:**
```bash
sudo fusefatx -t -b hd -p x2 \
  --uid="$(id -u)" --gid="$(id -g)" \
  -o "allow_other,fsname=/dev/sdX,subtype=fatx" \
  /dev/sdX /mnt/xbox360
```

**Или через helper:**
```bash
sudo mount -t fatx -o ro /dev/sdX /mnt/xbox360
```

**Проверить, что режим действительно read-only:**
```bash
findmnt -no TARGET,SOURCE,FSTYPE,OPTIONS /mnt/xbox360
# в OPTIONS должно быть ro
```

>[!NOTE]
>В `fusefatx` опция `-t` (`--test`) означает открытие файловой системы только для чтения. Для FUSE нельзя перемонтировать `ro` ↔ `rw` через `mount -o remount`; нужно отмонтировать и смонтировать заново.

## Dolphin

**Открыть смонтированный диск:**
```bash
file:///mnt/xbox360
```

**Добавить закладку (опционально):**
1. Открыть `/mnt/xbox360` в Dolphin.
2. Нажать правой кнопкой на свободное место в панели «Места».
3. Выбрать «Добавить в места» и задать имя, например `Xbox 360 HDD`.

>[!INFO]
>udisks2 не отслеживает FUSE-монтирования: в `/proc/self/mountinfo` у них `major == 0`, и udisks не связывает их с блочным устройством. Поэтому диск может не отображаться как «смонтированное съёмное устройство», а повторное нажатие в списке устройств может создать второе монтирование. Для ручного режима это не важно: диск открывается по пути `/mnt/xbox360`.

## Безопасное отключение и остановка HDD

**1. Закрыть все файлы, Dolphin и терминалы, которые находятся внутри `/mnt/xbox360`.**

**2. Сбросить данные на диск:**
```bash
sync
```

**3. Отмонтировать файловую систему:**
```bash
sudo umount /mnt/xbox360
# альтернатива:
# fusermount3 -u /mnt/xbox360
```

**4. Если `umount` сообщает `target is busy` — найти процессы, которые держат диск:**
```bash
sudo lsof +f -- /mnt/xbox360
sudo fuser -vm /mnt/xbox360
```

Закрыть найденные программы и повторить `umount`.

**5. Проверить, что диск больше не смонтирован:**
```bash
findmnt /mnt/xbox360
lsblk -o NAME,MOUNTPOINTS
```

`findmnt` не должен показывать `/mnt/xbox360`, а в `lsblk` у диска не должно быть точки монтирования.

**6. Остановить диск (перевести в standby или выключить USB-мост):**
```bash
udisksctl power-off -b /dev/sdX
```

Если USB-мост не поддерживает `power-off`, перевести диск в standby:
```bash
sudo hdparm -Y /dev/sdX
```

Допустимый вариант через SMART:
```bash
sudo smartctl -s standby,now /dev/sdX
```

**7. После успешного `umount` и остановки диска — физически отключить USB.**

>[!WARNING]
>Не отключать диск, пока он смонтирован. Это может привести к повреждению FATX, потере сохранений или повреждению служебных разделов.

**Если диск уже отключён, а FUSE-монтирование осталось:**
```bash
sudo umount /mnt/xbox360
ps -eo pid,cmd | grep '[f]usefatx'
sudo kill <PID>
findmnt /mnt/xbox360
```

## Если что-то не так

**`mount: unknown filesystem type 'fatx'`**

Не установлен helper `mount.fatx`. Использовать `fusefatx` напрямую либо установить helper:
```bash
sudo ~/.local/share/xbox360-fatx/install.sh "$USER"
```

**`No FATX partition found`**

Указан не тот диск или не тот раздел. Проверить `lsblk`, использовать `-b hd -p x2`.

**`Directory / needs corrections`**

Файловая система требует проверки. Сначала выполнить read-only проверку:
```bash
sudo fsck.fatx -t -n -b hd -p x2 /dev/sdX
```

>[!WARNING]
>Не запускать `fsck.fatx -a` без резервной копии. `fsck` может изменять удалённые и служебные записи.

**`Transport endpoint is not connected`**

Осталось «зависшее» FUSE-монтирование после отключения диска:
```bash
sudo umount /mnt/xbox360
ps -eo pid,cmd | grep '[f]usefatx'
sudo kill <PID>
```

**Диск не появляется в `lsblk`**

Проверить USB-кабель, питание и переходник:
```bash
journalctl -k -n 50 --no-pager
```

**Dolphin показывает пустую папку**

Проверить, смонтирован ли диск:
```bash
findmnt /mnt/xbox360
```

Если `findmnt` ничего не показывает, папка `/mnt/xbox360` пустая — это нормально. Сначала смонтировать диск.

## Раскладка FATX

У retail HDD Xbox 360 нет MBR/GPT. Разделы расположены по фиксированным смещениям.

| Смещение | Раздел | ФС |
|---|---|---|
| `0x2000` | Security Sector | binary |
| `0x80000` | System Cache | SFCX |
| `0x80080000` | Game Cache | SFCX |
| `0x10C080000` | SysExt | FATX |
| `0x118EB0000` | SysExt2 | FATX |
| `0x120EB0000` | Xbox 1 Backwards Compatibility | FATX |
| `0x130EB0000` … конец | Data (`x2`) | FATX |

`fusefatx -b hd -p x2` монтирует раздел Data. Другие разделы:
```bash
sc, gc, se1, se2, x1
```
Например, для Xbox 1 Backwards Compatibility:
```bash
sudo fusefatx -t -b hd -p x1 \
  --uid="$(id -u)" --gid="$(id -g)" \
  -o "allow_other,fsname=/dev/sdX,subtype=fatx" \
  /dev/sdX /mnt/xbox360-bc
```

## Опционально: helper `mount.fatx` и udev

Для ручного монтирования helper не обязателен. Он нужен, если требуется:
- команда `mount -t fatx`;
- определение `ID_FS_TYPE=fatx` в udev (`lsblk` показывает `FSTYPE=fatx`);
- скрытие некорректной udisks-записи через `UDISKS_IGNORE=1`.

В текущей системе установлены:
```bash
/usr/bin/mount.fatx
/usr/lib/udev/fatx-probe
/etc/udev/rules.d/61-xbox360-fatx.rules
```

Установить из готового комплекта:
```bash
sudo ~/.local/share/xbox360-fatx/install.sh "$USER"
sudo udevadm control --reload-rules
sudo udevadm trigger --action=change --subsystem-match=block
```

>[!NOTE]
>Комплект не включает авто-монтирование: после установки диск всё равно монтируется вручную. Udev-правило только определяет FATX и выставляет свойства.

## Важно

>[!WARNING]
>Не форматировать диск и не соглашаться на «Initialize» / «Format». Восстановить FATX-разметку и подписи Xbox 360 после форматирования штатными средствами нельзя.

- Первое подключение выполнять в режиме **read-only**.
- Не изменять файлы профилей, сохранений и игр: они имеют внутренние подписи, и правка может сделать их невалидными для консоли.
- Не трогать Security Sector и служебные разделы.
- Перед записью рекомендуется сделать полный образ диска:
```bash
sudo dd if=/dev/sdX of=/path/to/xbox360-hdd.img bs=4M status=progress conv=fsync
```
- Перед физическим отключением всегда выполнять `sync`, `umount` и, при возможности, `udisksctl power-off`.
