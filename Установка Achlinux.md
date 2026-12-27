## Обозначения:
### Машина-клиент -- машина, на которую устанавливают систему
### Машина-настройщик -- машина, через которую устанавливают систему по ssh

# Часть 0. Настройка UEFI
1. Убедиться, что Secure-boot сброшен и ключи пусты (не вернувшиеся в дефолтное состояние, а именно пустые)

2. Проверить, что для не подписанного arch iso отключён Secure-boot

3. Проверить, что TPM включён

# Часть 1. Настройка ssh

>[!NOTE]
>Установка через ssh позволяет сразу копировать готовые команды

**На машине-клиенте установить пароль:**
```bash
passwd
```
**На машине-клиент узнать ip его локальный ip (будет примерно 192.168.1.111):**
```bash
ip -br a
```
**Далее на машине-настройщике подключиться по ssh к машине-клиенту**
```bash
ssh ssh -o ServerAliveInterval=29 root@<ip машины-клиента, который указан выше>
```
>[!NOTE]
>Добавил ServerAliveInterval=29, чтобы не было отключения при бездействии.
# Часть 2. Подготовка дисков:
## Удаление данных с диска:
```bash
wipefs -a /dev/nvme0n1
```

## Создание разметки и разделов:
**Разметить диск в GPT:**
```bash
parted /dev/nvme0n1 mklabel gpt
```
**Создать 2 раздела:**
```bash
parted /dev/nvme0n1 mkpart '"EFI system partition"' fat32 2048s 2GiB && \
parted /dev/nvme0n1 mkpart '"swap partition"' 2GiB 26GiB && \
parted /dev/nvme0n1 mkpart '"system partition"' 26GiB 100%
```
>[!NOTE]
>Очень важно, следить за размером секторов на диске! От этого зависит скорость доступа к диску. Если при создании раздела не соблюсти кратность сектора, то контроллер будет чаще обращаться к ячейкам, а значит увеличится и время доступа к данным. В данном случае, минимальный разрешённый сектор 2048s (секторов).
>Дополнительно тут: https://wiki.archlinux.org/title/Parted_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#%D0%92%D1%8B%D1%80%D0%B0%D0%B2%D0%BD%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5

>[!NOTE]
>Ещё интересная вещь, это указание размера разделов в процентах. Она очень удобна, когда нужно указать раздел от начала 0% или до конца 100%

**Назначить флаги для разделов (необязательно, но пусть будет):**
```bash
parted /dev/nvme0n1 set 1 esp on && \
parted /dev/nvme0n1 set 2 swap on
```
**Форматирование раздела под efi:**
```bash
mkfs.fat -F32 /dev/nvme0n1p1
```
## LUKS шифрование разделов:
LUKS шифрование даёт раздел, который полностью закрыт для просмотра, делая из раздела, по сути один большой файл. Его структура похожа на структуру обычного диска с разметкой диска, только вместо разметки диска находится заголовок LUKS и ещё есть отдельный раздел для хранения ключей, за счёт чего в LUKS  можно удобно менять пароли (в отличии от того же dm-decrypt, где ключ выбирается один на все файлы)
Подробнее об используемом варианте шифрования можно почитать тут:
https://wiki.archlinux.org/title/Dm-crypt/Encrypting_an_entire_system#LVM_on_LUKS
**Проверить модули на работоспособность:**
```bash
modprobe dm-crypt && \
modprobe dm-mod
```
**Зашифровать swap раздел в A 512:**
```bash
cryptsetup --verbose luksFormat --key-size 512 --hash sha512 /dev/nvme0n1p2
```
**Зашифровать root раздел в A 512:**
```bash
cryptsetup --verbose luksFormat --key-size 512 --hash sha512 /dev/nvme0n1p3
```
**Открыть зашифрованные разделы:**
```bash
cryptsetup luksOpen /dev/nvme0n1p2 swap && \
cryptsetup --allow-discards luksOpen /dev/nvme0n1p3 root
```
**Экспортировать UUID дисков в переменные:**
```bash
export NVME0N1P1=$(lsblk -dno UUID /dev/nvme0n1p1) \
NVME0N1P2=$(lsblk -dno UUID /dev/nvme0n1p2) \
NVME0N1P3=$(lsblk -dno UUID /dev/nvme0n1p3)
```
**Экспортировать адреса зашифрованных контейнеров:**
```bash
export ROOT=/dev/mapper/root \
SWAP=/dev/mapper/swap
```
## Создание файловых систем в томах:
**Создать файловую систему swap:**
```bash
mkswap -L swap $SWAP
```
**Создать файловую систему f2fs:**
```bash
mkfs.f2fs -l "Arch Linux" -O extra_attr,inode_checksum,sb_checksum,compression  $ROOT
```
>[!NOTE]
>Для подробностей нужно идти на Archwiki, но тут, как минимум включена полезная компрессия
>Подробнее тут: https://wiki.archlinux.org/title/F2FS#Compression
>
## Монтирование разделов:
**Обновление информации о дисках:**
```bash
systemctl daemon-reload
```
**Монтирование корневого раздела:**
```bash
mount -o compress_algorithm=zstd:6,compress_chksum,atgc,gc_merge,lazytime $ROOT /mnt
```
>[!NOTE]
>Раздел смонтирован с рекомендуемыми Archwiki параметрами
>Подбробнее тут: https://wiki.archlinux.org/title/F2FS#Recommended_mount_options

**Монтирование swap:**
```bash
swapon $SWAP
```
**Монтирование efi раздела:**
```bash
mount --mkdir -o uid=0,gid=0,fmask=0137,dmask=0027  /dev/nvme0n1p1 /mnt/efi
```
>[!NOTE]
>Сделать маску 0077, ради того, чтобы из под обычного пользователя не было доступа к этому разделу. Собственно, systemd-boot при установке про это и говорит
>``` bash
>!Mount point '/boot' which backs the random seed file is world accessible, which is a security hole! !
>! Random seed file '/boot/loader/random-seed' is world accessible, which is a security hole! !
>```

**Подключить дополнительный диск:**
```bash
mount --mkdir /dev/sdb /mnt/mnt/sdb
```
# Часть 3. Установка до подмены корневого раздела:

**Обновить зеркала:**
Зачастую, стандартный подбор зеркал является неоптимальным. Поэтому с помощью reflector зеркала отсортируем по скорости и типу и сохраним их
```bash
reflector --verbose -l 5 -p https --sort rate --save /etc/pacman.d/mirrorlist
```
**Установить базовые пакеты:**
```bash
pacstrap -K /mnt base base-devel git vi neovim mkinitcpio reflector
```
**Сгенерировать fstab:**
```bash
genfstab -U /mnt > /mnt/etc/fstab
```
**Перейти в chroot:**
```bash
arch-chroot /mnt
```
# Часть 4. Настройка в подменённом корневом разделе:
### Установка времени:
**Установить часовой пояс:**
```bash
ln -sf /usr/share/zoneinfo/Europe/Kaliningrad /etc/localtime
```
>[!NOTE]
>Здесь выбрать собственный часовой пояс
**Синхронизировать:**
```bash
hwclock --systohc
```
### Установка локалей:
**Включить en локаль:**
```bash
sed '/en_US.UTF-8 UTF-8/s/^#//' -i /etc/locale.gen
```
**Включить ru локаль:**
```bash
sed '/ru_RU.UTF-8 UTF-8/s/^#//' -i /etc/locale.gen
```
**Сгенерировать:**
```bash
locale-gen
```
**Установить язык по умолчанию:**
```bash
echo LANG=ru_RU.UTF-8 >> /etc/locale.conf
```
**Установить шрифты:**
```bash
cat << _EOF_ > /etc/vconsole.conf
KEYMAP=ruwin_alt_sh-UTF-8
FONT=ter-v16n
_EOF_
```
>[!NOTE]
>ruwin_alt_sh-UTF-8 раскладка, в отличии от раскладки, предлагаемой в "Installation guide" даёт возможность в режиме терминала менять раскладку через alt + shift
>ter-v16n обычно, находиться внутри самого ядра. Есть проблема с тем, что после `splash` не загружаются внешние шрифты, поэтому выбрал из ядра тот, который поддерживает utf-8.
#### Создание хоста:
**Создать имя хоста:**
```bash
echo "vlad-arch" >> /etc/hostname
```
**Добавить локальное разрешение имени:**
```bash
cat << _EOF_ >> /etc/hosts
127.0.1.1 vlad-arch.localdomain vlad-arch
_EOF_
```
>[!NOTE]
>`ArchLinux` — неудачное имя по умолчанию: если в локальной сети уже есть устройство с таким именем, Avahi/mDNS переименует хост в `ArchLinux-2`, `ArchLinux-3` и т.д. В результате `hostname.local` перестаёт быть предсказуемым, а KDE Connect и другие сервисы discovery могут работать нестабильно. Имя должно быть уникальным.
>
>Avahi публикует имя в зоне `.local`. Домен `.lan` он не обслуживает: для `homeserver.lan` нужен локальный DNS (dnsmasq, роутер, systemd-resolved) или запись в `/etc/hosts`.

### Создание пользователя:
**Создать пароль для root:**
```bash
passwd
```
**Добавить пользователя:**
```bash
useradd -mG wheel vlad
```
**Сделать бэкап файла:**
```bash
cp /etc/sudoers /etc/sudoers.backup
```
**Отредактировать sudoers:**
```bash
sed '/\%wheel ALL=(ALL:ALL) ALL/s/^# //' -i /etc/sudoers
```
**Проверить на правильность:**
```bash
visudo -c /etc/sudoers
```
**Удалить резервную копию:**
```bash
rm /etc/sudoers.backup
```
**Добавить пароль для пользователя:**
```bash
passwd vlad
```

## Настройка компилятора и пакетного менеджера:
**Переназначить флаги GCC для пользователя:**
```bash
runuser -u vlad bash -c 'cat << _EOF_ > /home/vlad/.makepkg.conf
CFLAGS="-march=native -mtune=native -O2 -pipe -fno-plt -fexceptions \\
-Wp,-D_FORTIFY_SOURCE=3 -Wformat -Werror=format-security \\
-fstack-clash-protection -fcf-protection"
CXXFLAGS="$CFLAGS -Wp,-D_GLIBCXX_ASSERTIONS"
RUSTFLAGS="-C opt-level=3 -C target-cpu=native -C link-arg=-z -C link-arg=pack-relative-relocs"
MAKEFLAGS="-j$(nproc) -l$(nproc)"
_EOF_'
```
>[!NOTE]
>Все эти флаги взяты отсюда:
>https://ventureo.codeberg.page/source/build.html#makepkg-conf

### PARU:
Отличительной особенностью PARU является одновременно и то что он написан на Rust и то что он позволяет достаточно удобно работать с PKGBUILD
**Скачать PARU и войти в его каталог:**
```bash
runuser -u vlad git clone https://aur.archlinux.org/paru.git /home/vlad/bin/paru
```
**Создать пакет, установить его и перейти обратно в корень**
```bash
(cd /home/vlad/bin/paru/ && runuser -u vlad makepkg -si)
```

**Добавить возможность редактирования в paru:**
```bash
sed '/\[bin\]/s/^#//' -i /etc/paru.conf && \
sed '/FileManager/s/^#//' -i /etc/paru.conf && \
sed '/FileManager/s/vifm$/nvim/' -i /etc/paru.conf
```
**Настроить SudoLoop в paru:**
```bash
sed '/SudoLoop/s/^#//' -i /etc/paru.conf
```
**Удалять сборочные зависимости после установки:**
```bash
sed '/RemoveMake/s/^#//' -i /etc/paru.conf
```
>[!NOTE]
>Без `RemoveMake` paru оставляет после сборок AUR `makedepends` (`cmake`, `rust`, `go`, `swig` и т.п.). Они помечаются как зависимости, но после установки пакета уже никому не нужны и копятся как сироты (`pacman -Qtdq`).

>[!NOTE]
>Пакеты из репозиториев (не AUR) можно устанавливать и напрямую через `pacman -S` от root. `runuser -u vlad paru` используется для единообразия — сначала `paru` проверяет репозитории, затем AUR.

### Добавление своего стека репозиториев:
**Сделать копию pacman.conf:**
```bash
cp /etc/pacman.conf /etc/pacman.conf.backup
```
**Раскомментировать multilib в pacman.conf:**
```bash
sed '/\[multilib\]/{s/^#//;n;s/^#//;}' -i /etc/pacman.conf && \
sed '/\[core-testing\]/i\
\
# Default repositories\
' -i /etc/pacman.conf
```
**Раскомментировать параллельные загрузки и цветной вывод:**
```bash
sed '/ParallelDownloads =/s/^#//' -i /etc/pacman.conf && \
sed '/Color/s/^#//' -i /etc/pacman.conf
```
>[!WARNING]
>CachyOS-директива `PrettyProgressBar` в `pacman.conf` не понимается alpm-бэкендом PackageKit (`Failed to initialize alpm: unrecognised directive`), из-за чего Discover/PackageKit могут падать. Если нужен Discover — закомментировать `PrettyProgressBar`; цена — пропадёт цветной прогресс-бар pacman.

**Добавить репозитории:**
Объявление через комментарий о участке со своими репозиториями
```bash
sed -i "/# after the header, and they will be used before the default mirrors./{
n
n
a\\
#Custom\ repositories\n
}" -i /etc/pacman.conf
```
CachyOS репозитории (Репозитории скомпилированный под 86-64-v3 архитектуру)
Обязательно! Перед добавлением в pacman.conf добавить ключи с их сайта:
```bash
pacman-key --recv-keys F3B607488DB35A47 --keyserver keyserver.ubuntu.com && \
pacman-key --lsign-key F3B607488DB35A47
```
Установить необходимые пакеты:
```bash
sudo pacman -U \
    'https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-keyring-20240331-1-any.pkg.tar.zst' \
    'https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-mirrorlist-27-1-any.pkg.tar.zst' \
    'https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-v3-mirrorlist-27-1-any.pkg.tar.zst' \
    'https://mirror.cachyos.org/repo/x86_64/cachyos/pacman-7.1.0.r9.g54d9411-4-x86_64.pkg.tar.zst'
```

Уже репозитории добавить в pacman.conf:
```bash
sed '/# Default repositories/i\
\# cachyos repos\
\[cachyos-v3\]\
Include = /etc/pacman.d/cachyos-v3-mirrorlist\
\
\[cachyos-extra-v3\]\
Include = /etc/pacman.d/cachyos-v3-mirrorlist\
\
\[cachyos\]\
Include = /etc/pacman.d/cachyos-mirrorlist\
' -i /etc/pacman.conf
```

>[!NOTE]
>Репозитории написаны в порядке приоритета. С каждым новым вводом, следующий репозиторий будет записываться в конец списка

>[!NOTE]
>Следить за очерёдностью репозиториев. Репозитории расположенные вверху имеют приоритет перед нижними

### Обновление ключей и репозиториев:
Обновить зеркала по скорости уже в chroot:
```bash
reflector --verbose -l 5 -p https --sort rate --save /etc/pacman.d/mirrorlist
```
**Инициализация:**
```bash
runuser -u vlad paru -Sy archlinux-keyring && runuser -u vlad paru -Su
```
### Добавление пакетов:
**Установить микрокод, f2fs, сеть:**
```bash
runuser -u vlad paru -S --needed wget man f2fs-tools amd-ucode \
efibootmgr networkmanager bluez pipewire  \
lib32-pipewire noto-fonts-cjk ttf-hannom \
wl-clipboard terminus-font xdg-utils mailcap
```

```bash
runuser -u vlad paru -S --asdeps --needed bat devtools lib32-dbus pipewire-pulse pipewire-jack lib32-pipewire-jack lib32-libavtp lib32-libsamplerate lib32-libpulse lib32-speexdsp lib32-pipewire-v4l2 pipewire-alsa gst-plugin-pipewire pipewire-onnx
```
## Первоначальная настройка:
### Включение и настройка сети и bluetooth:
>[!NOTE]
> Если не включить экспериментальные функции для bluetooth, в journald будут предупреждения о отсутствии поддержки некоторых плагинов:
> ```bash
> src/plugin.c:plugin_init() System does not support micp plugin
> src/plugin.c:plugin_init() System does not support vcp plugin
> src/plugin.c:plugin_init() System does not support mcp plugin
> src/plugin.c:plugin_init() System does not support bass plugin
> src/plugin.c:plugin_init() System does not support bap plugin
>```
> Проблем от отсутствия поддержки плагинов не замечено, поэтому настройка необязательна.

**Включить экспериментальные функции bluetooth:**
```bash
sed '/Enables D-Bus experimental interfaces/{n;n;s/^#//;s/false/true/;}' -i /etc/bluetooth/main.conf
sed '/Enables D-Bus testing interfaces/{n;n;s/^#//;s/false/true/;}' -i /etc/bluetooth/main.conf
sed '/KernelExperimental/{s/^#//;s/false/true/;}' -i /etc/bluetooth/main.conf
```
**Включить службы сети и bluetooth:**
```bash
systemctl enable NetworkManager.service && \
systemctl enable bluetooth.service
```
### Ananicy CPP и готовые правила
**Установить:**
```bash
runuser -u vlad paru -S --needed ananicy-cpp cachyos-ananicy-rules
```
**Запустить:**
```bash
systemctl enable ananicy-cpp.service
```

### systemd-oomd
**Запустить:**
```bash
systemctl enable systemd-oomd.service
```

### ccache
**Установить:**
```bash
runuser -u vlad paru -S ccache
```
**Отредактировать makepkg.conf:**
```bash
runuser -u vlad bash -c 'cat << _EOF_ >> /home/vlad/.makepkg.conf
BUILDENV=(!distcc color ccache check !sign)
_EOF_'
```
## Установка и запуск планировщика, если ядро с sched-ext
```bash
runuser -u vlad paru -Sy scx-scheds && \
systemctl enable scx
```

## Настойка подкачки отключения упреждённого чтения:
```bash
sudo bash -c "cat << __EOF__ > /etc/sysctl.d/99-sysctl.conf
vm.swappiness=100
vm.page-cluster=1 #Для HDD 2, для SSD 1, для ZRAM 0
__EOF__"
```

## Настройка кэша VFS:
```bash
sudo bash -c "cat << __EOF__ > /etc/sysctl.d/99-vfs.conf
vm.vfs_cache_pressure=50
__EOF__"
```

### Отключение многоступенчатого включения дисков
```bash
cat << _EOF_ > /etc/modprobe.d/30-ahci-disable-sss.conf
options libahci ignore_sss=1
_EOF_
```

### I/O планировщики для разного типа устройств хранения
```bash
cat << '_EOF_' > /etc/udev/rules.d/60-ioschedulers.rules
# HDD
ACTION=="add|change", KERNEL=="sd[a-z]*", ATTR{queue/rotational}=="1", \
    ATTR{queue/scheduler}="bfq"

# SSD
ACTION=="add|change", KERNEL=="sd[a-z]*|mmcblk[0-9]*", ATTR{queue/rotational}=="0", \
    ATTR{queue/scheduler}="adios"

# NVMe SSD
ACTION=="add|change", KERNEL=="nvme[0-9]*", ATTR{queue/rotational}=="0", \
    ATTR{queue/scheduler}="adios"
_EOF_
```

### Улучшить производительность для приложенний использующие tmalloc
```bash
cat << _EOF_ > /etc/tmpfiles.d/thp.conf
# Improve performance for applications that use tcmalloc
# https://github.com/google/tcmalloc/blob/master/docs/tuning.md#system-level-optimizations
w! /sys/kernel/mm/transparent_hugepage/defrag - - - - defer+madvise
_EOF_
```
### Добавить настройки для записи грязных битов
```bash
cat << _EOF_ > /etc/sysctl.d/99-dirty-bytes.conf
vm.dirty_bytes = 268435456
vm.dirty_background_bytes = 67108864
vm.dirty_writeback_centisecs = 1500
_EOF
```

### Отключить watchdog
Отключить watchdog:
```bash
echo kernel.nmi_watchdog = 0 > /etc/sysctl.d/99-disable-watchdog.conf
```

Отключить устройство watchdog:
```bash
cat << _EOF_ > /etc/modprobe.d/disable-watchdog.conf
# Blacklist the AMD SP5100 TCO Watchdog/Timer module (Required for Ryzen cpus)
blacklist sp5100_tco
_EOF_
```
### Включить загрузку ntsync:
echo ntsync > /etc/modules-load.d/ntsync.conf

### Редактирование MKINITCPIO:
**Скопировать mkinitcpio.conf в mkinitcpio.conf.d:**
```bash
cp /etc/mkinitcpio.conf /etc/mkinitcpio.conf.d/mkinitcpio.conf
```

**Отредактировать hook mkinitcpio, включить туда модули systemd и после block хуки sd encrypt. Изменить сжатие:**
```bash
sed -i '/^#COMPRESSION="zstd"/s/^#//' /etc/mkinitcpio.conf.d/mkinitcpio.conf && \
sed -i '/^HOOKS=/ s/keymap consolefont/sd-vconsole/' /etc/mkinitcpio.conf.d/mkinitcpio.conf && \
sed -i "/^HOOKS=/ s/\(block\)\(.*\)$/\1 sd-encrypt\2/" /etc/mkinitcpio.conf.d/mkinitcpio.conf
```

>[!NOTE]
>Используется `zstd` — дефолт mkinitcpio с ядра 5.9: лучшее сжатие чем у lz4 при быстрой распаковке. `lz4` с `COMPRESSION_OPTIONS=(-9)` может дать образ, который ядро не распаковывает (`Initramfs unpacking failed: Decoding failed`). `COMPRESSION_OPTIONS` оставить закомментированными: Arch Wiki не рекомендует использовать эту опцию.

>[!NOTE]
>Когда есть systemd, хук resume не нужен
>https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Configure_the_initramfs
>
>Про шифрование https://ventureo.codeberg.page/source/boot.html#initramfs

**Создать /etc/crypttab:**
>[!NOTE]
>Начиная с systemd 255 отдельный `/etc/crypttab.initramfs` не используется. Устройства для разблокировки в initramfs указываются в `/etc/crypttab` с опцией `x-initrd.attach`.
>После любого изменения записей с `x-initrd.attach` обязательно пересобрать initramfs: `mkinitcpio -P`.

```bash
cat << _EOF_ > /etc/crypttab
# Configuration for encrypted block devices.
# See crypttab(5) for details.

# <name>  <device>  <password>  <options>

# Mount /dev/mapper/swap re-encrypting it with a fresh key each reboot
swap UUID=$NVME0N1P2 none x-initrd.attach,timeout=180,tpm2-device=auto
# Mount /dev/mapper/root with the key from TPM
root UUID=$NVME0N1P3 none x-initrd.attach,timeout=180,tpm2-device=auto,discard
_EOF_
```
>[!WARNING]
>В `/etc/kernel/cmdline` не должно быть параметров `rd.luks.name` или `rd.luks.uuid` — иначе активируются только указанные там устройства, а записи из crypttab игнорируются с ошибкой `Not creating device ... because it was not specified on the kernel command line`.

>[!NOTE]
>Опция `none` в поле пароля обязательна, иначе TPM2 не будет использован и система запросит ввод пароля.
### Установка SECURE BOOT:
```bash
runuser -u vlad paru -S  sbctl
```
**Проверить, что secure boot в setup mode: Enabled (нужно удалить старые ключи из биоса):**
```bash
sbctl status
```
**Создать свои ключи:**
```bash
sbctl create-keys
```
**Добавить ключи Microsoft:**
```bash
sbctl enroll-keys --microsoft
```
>[!NOTE]
>Ключи Microsoft добавляются для поддержки загрузки Windows и встроенных устройств UEFI на некоторых материнских платах.

>[!NOTE]
>Если secure boot не очищенный, UEFI не даст накатить ключи. Если до этого Secure boot был забыт, можно пока пропустить этот шаг. При перезагрузке удалить ключи и уже потом накатывать
## Ядра:
### Установка UKI:

**Добавить опции основного ядра в cmdline:**
```bash
cat << _EOF_ > /etc/kernel/cmdline
page_alloc.shuffle=1 root=$ROOT rootflags=atgc resume=$SWAP rw
_EOF_
```
**Добавить опции для fallback ядра:**
```bash
cat << _EOF_ > /etc/kernel/cmdline-base
page_alloc.shuffle=1 root=$ROOT rootflags=atgc rw
_EOF_
```
>[!NOTE]
>**page_alloc.shuffle=1** - Этот параметр рандомизирует свободные списки
> распределителя страниц. Улучшает производительность при работе с ОЗУ с очень быстрыми накопителями (NVMe, Optane). Подробнее [тут](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e900a918b0984ec8f2eb150b8477a47b75d17692).
>Доп. информация здесь: https://ventureo.codeberg.page/source/kernel-parameters.html
>
>В `/etc/kernel/cmdline` должен быть только список параметров. Слово `options` — синтаксис modprobe.d, в cmdline оно попадает мусорным аргументом ядра.
>
>**root=** - опция, указывающая какой раздел грузить как root (в данном случае это логический диск)
>resume= -опция, показывающий системе swap раздел, необходимый при сне.
>
>**rootflags=atgc** - опцию, которая не расшифрована, но тут написано зачем оно:https://wiki.archlinux.org/title/F2FS#Remounting_impossible_with_some_options
>
>**rw** - разрешение на чтение запись раздела

> [!NOTE]
> Раньше был параметр `resume=$SWAP` для пробуждения из гибернизации, но компоненты systemd научились работать без этого указателя.
>
> Если стоит busybox, необходимо вернуть этот параметр.

>[!NOTE]
>`module_blacklist` — это переключатель режима, а не общий параметр. В `/etc/kernel/cmdline` (Nouveau) блокируется `nvidia`, в `/etc/kernel/cmdline-nvidia` — `nouveau`. Не добавлять оба blacklist'а в один cmdline: тогда не загрузится ни один драйвер.

**Добавить в переменные нужные ядра:**
```bash
export MAIN_KERNEL=linux-cachyos
```

**Добавить пресеты для разных UKI:**
```bash
cat << _EOF_ > /etc/mkinitcpio.d/$MAIN_KERNEL.preset
# mkinitcpio preset file for the '$MAIN_KERNEL' package

ALL_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-$MAIN_KERNEL"

PRESETS=('default' 'fallback')

#default_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
#default_image="/boot/initramfs-$MAIN_KERNEL.img"
default_uki="/efi/EFI/Linux/arch-$MAIN_KERNEL.efi"
default_options="--cmdline /etc/kernel/cmdline"

#fallback_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
#fallback_image="/boot/initramfs-$MAIN_KERNEL-fallback.img"
fallback_uki="/efi/EFI/Linux/arch-$MAIN_KERNEL-fallback.efi"
fallback_options="--cmdline /etc/kernel/cmdline-base"
_EOF_
```

Перед установкой, возможно, захочется не компилировать некоторые ядра, а поставить нужный репозиторий:

[Linux-mainline](/Ядра/Репозитории%20ядер.md#Linux-mainline)

[Linux-lqx](/Ядра/Репозитории%20ядер.md#Linux-lqx)

[Linux-cachyos](/Ядра/Репозитории%20ядер.md#Linux-cachyos)

**Создать директории в efi, если их нет**
```bash
mkdir -p /efi/EFI && \
mkdir -p /efi/EFI/LINUX
```

**Установить ядро и нужные компоненты:**
```bash
runuser -u vlad paru -S --needed $MAIN_KERNEL  $MAIN_KERNEL-headers mkinitcpio-firmware systemd-ukify
```

```bash
runuser -u vlad paru -S --needed --asdeps wireless-regdb linux-firmware  modprobed-db cachyos-ksm-settings
```

> [!NOTE]
>Для того, чтобы mkinitcpio не делал предупреждений о отсутствующих модулях, можно поставить
>этот пакет(Но это не обязательно т.к. оно ни на что не влияет):
>https://wiki.archlinux.org/title/Mkinitcpio#Possibly_missing_firmware_for_module_XXXX

## **Настройки для видеокарты NVIDIA:**
Если видеокарта не имеет type-c, чтобы избавиться от ошибок можно его замутить
**Добавить в modprobe.d:**
```bash
cat << _EOF_ > /etc/modprobe.d/blacklist_i2c.conf
blacklist i2c_nvidia_gpu
#
# If the video card does not have type-c, and support is included in the drivers, then you can mute it
_EOF_
```
### [NVIDIA](/Драйвера/NVIDIA.md)
### [Nouveau](/Драйвера/Nouveau.md)

## Загрузчики:
### [Systemd-boot](/Загрузчики/Systemd-boot.md)
### [GRUB](/Загрузчики/GRUB.md)
### [Запись UKI в UEFI](/Загрузчики/Запись-UKI-в-UEFI.md)
## Пересобираем ядра уже в EFI:
```bash
mkinitcpio -P
```
>[!NOTE]
>`WARNING: Possibly missing firmware for module: 'qat_6xxx'` можно игнорировать: Intel ещё не выложила эту прошивку в linux-firmware, а железа QuickAssist в обычных системах нет. Аналогично безвредны предупреждения про `qat_420xx`, `qat_402xx` и другие крипто-модули.

>[!NOTE]
>При использовании UKI файлы `/boot/initramfs-*.img` не используются (systemd-boot грузит образы из `/efi/EFI/Linux`). Их можно удалить, чтобы не путали: `rm -f /boot/initramfs-*.img`.

>[!NOTE]
>`Initramfs unpacking failed: Decoding failed` не всегда означает повреждение initramfs. Сообщение зависит от компрессии: при другом сжатии (например, `zstd` вместо `lz4`/`xz`) оно может исчезнуть. Реагировать нужно, только если система не загрузилась или не смонтировала root; при успешной загрузке это диагностический шум.

#### Автоматическая пересборка UKI при изменении cmdline
>[!NOTE]
>Пакетный хук `90-mkinitcpio-install.hook` пересобирает initramfs/UKI при обновлении ядра, `mkinitcpio` или прошивок, но не при ручном изменении `/etc/kernel/cmdline*`. Чтобы не забывать `mkinitcpio -P`, можно добавить systemd path unit.

**Создать unit для пересборки:**
```bash
cat << _EOF_ > /etc/systemd/system/uki-rebuild.service
[Unit]
Description=Rebuild UKI after kernel cmdline change
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/bin/mkinitcpio -P
_EOF_
```
**Создать path unit:**
```bash
cat << _EOF_ > /etc/systemd/system/uki-rebuild.path
[Unit]
Description=Watch kernel cmdline changes

[Path]
PathChanged=/etc/kernel/cmdline
PathChanged=/etc/kernel/cmdline-nvidia
Unit=uki-rebuild.service

[Install]
WantedBy=paths.target
_EOF_
```
**Включить:**
```bash
systemctl daemon-reload
systemctl enable --now uki-rebuild.path
```

### Подпись файлов efi созданными ключами:
**Подписать Windows файлы:**
```bash
sbctl sign -s /efi/EFI/Boot/bootx64.efi
```

## UEFI приложения:
### memtest86:
**Установить:**
```bash
runuser -u vlad paru -S memtest86-efi
```
**Запустить скрипт установки и следуем инструкциям:**
```bash
memtest86-efi --install
```
**Подписать:**
```bash
sbctl sign -s /efi/EFI/memtest86/memtestx64.efi
```
**Добавлляем папку pacman.d/hooks**
```bash
mkdir -p /etc/pacman.d/hooks
```

**Добавить триггер для подписи memtest86 при его обновлении:**
```bash
cat << _EOF_ >> /etc/pacman.d/hooks/sign-memtest86-secureboot.hook
[Trigger]
Operation = Install
Operation = Upgrade
Type = Path
Target = /efi/EFI/memtest86/memtestx64.efi

[Action]
When = PostTransaction
Exec = /usr/bin/sbctl sign-all
Depends = sbctl
_EOF_
```
### fwupd:
**Установить:**
```bash
runuser -u vlad paru -S --needed fwupd
```
**Подписать:**
```bash
sbctl sign -s /usr/lib/fwupd/efi/fwupdx64.efi
```
**Добавить триггер для подписи fwupd при его обновлении:**
```bash
cat << _EOF_ >> /etc/pacman.d/hooks/sign-fwupd-secureboot.hook
[Trigger]
Operation = Install
Operation = Upgrade
Type = Path
Target = /usr/lib/fwupd/efi/fwupdx64.efi

[Action]
When = PostTransaction
Exec = /usr/bin/sbctl sign-all
Depends = sbctl
_EOF_
```
## Постзагрузка:
>[!WARNING]
>Часть инструкций ломает внешние шрифты. Пока не добавлять при установке
### Plymouth:
**В cmdline добавить:**
```bash
sed -i -e 's/$/ splash quiet loglevel=3 systemd.show_status=auto rd.udev.log_level=3 vt.global_cursor_default=0/' /etc/kernel/cmdline
```
**В hook в mkinitcpio после udev вставить plymouth:**
```bash
sed -i "/^HOOKS=/ s/\(systemd\)\(.*\)$/\1 plymouth\2/" /etc/mkinitcpio.conf.d/mkinitcpio.conf
```
> [!NOTE]
> У nvidia plymouth появляется довольно поздно и это нормально.
> Всё из-за поздней загрузки kms
### Настройка plymouth:
**Установка пакета:**
```bash
runuser -u vlad paru -S --needed plymouth
```
**Выбрать встроенную тему Arch (spinner):**
```
plymouth-set-default-theme -R spinner
```
>[!NOTE]
>Отдельный пакет `plymouth-theme-arch-bgrt` из AUR больше не нужен: он заброшен с 2023 года, а встроенная тема `spinner` уже содержит логотип Arch. Тема `bgrt` тоже входит в `plymouth` — она использует логотип из прошивки (BGRT): `plymouth-set-default-theme -R bgrt`.

**Установить тему Breeze для KDE (опционально):**
```bash
runuser -u vlad paru -S --asdeps --needed breeze-plymouth
```
>[!NOTE]
>Тема выбирается в System Settings → Appearance → Splash Screen (Plymouth KCM) или командой `plymouth-set-default-theme -R breeze`; после смены темы пересобрать initramfs: `mkinitcpio -P`.
## Начало настройки рабочего окружения:

#### Украшаем окно приветствия:
```bash
cat << _EOF_ >> /etc/issue
 \e[H\e[2J
           \e[1;36m.
          \e[1;36m/#\
         \e[1;36m/###\      \e[1;37m               #     \e[1;36m| *
        \e[1;36m/p^###\     \e[1;37m a##e #%" a#"e 6##%  \e[1;36m| | |-^-. |   | \ /
       \e[1;36m/##P^q##\    \e[1;37m.oOo# #   #    #  #  \e[1;36m| | |   | |   |  X
      \e[1;36m/##(   )##\   \e[1;37m%OoO# #   %#e" #  #  \e[1;36m| | |   | ^._.| / \ \e[0;37mTM
     \e[1;36m/###P   q#,^\
    \e[1;36m/P^         ^q\ \e[0;37mTM
_EOF_
```
### Avahi

>[!NOTE]
>Компонент тоже важный. Avahi устанавливается неявно вместе с pipewire, поэтому отметить его отдельно, чтобы не потерялся.
>Что это: Avahi is a free Zero-configuration networking (zeroconf) implementation, including a system for multicast DNS/DNS-SD service discovery. It allows programs to publish and discover services and hosts running on a local network with no specific configuration. For example you can plug into a network and instantly find printers to print to, files to look at and people to talk to. It is licensed under the GNU Lesser General Public License (LGPL).

>[!Что он делает:]
>Avahi provides local hostname resolution using a "hostname.local" naming scheme.

**Установить:**
```bash
runuser -u vlad paru -S --needed avahi nss-mdns
```

**Опционально — веб-список Zeroconf-сервисов:**
```bash
runuser -u vlad paru -S --asdeps --needed avahi-bookmarks
```
>[!NOTE]
>`avahi-bookmarks` запускает веб-страницу на `http://localhost:8080` со списком обнаруженных mDNS-сервисов; нужен запущенный `avahi-daemon`.

**Включить avahi-daemon.service:**
```bash
systemctl enable avahi-daemon.service
```

>[!NOTE]
>Systemd-resolved конфликтует с Avahi в mDNS, поэтому отключить у systemd-resolved mDNS

```bash
cat << _EOF_ >> /etc/systemd/resolved.conf.d/disable-mDNS.conf
[Resolve]
MulticastDNS=false
_EOF_
```

>[!NOTE]
>Если будет sing-box, для предотвращения петли нужно выключить DNSOverTLS. systemd-resolved шлёт DNS на 853 порт, который sing-box не обрабатывает как DNS и обрабатывает как обычное соединение и начинает зря через себя гонять DNS трафик.
```bash
cat << _EOF_ >> /etc/systemd/resolved.conf.d/disable-DNSOverTLS.conf
[Resolve]
DNSOverTLS=false
_EOF_
```

### AppArmor
**Установить сам apparmor (audit тоже качает ):**
```bash
runuser -u vlad paru -S apparmor
```
**Запустить юнит apparmor:**
```bash
systemctl enable apparmor.service
```
>[!NOTE]
Прежде всего нужно убедиться, что ядро поддерживает apparmor

**Прописываем параметры ядра:**
```bash
sed -i -e 's/$/ lsm=landlock,lockdown,yama,integrity,apparmor,bpf audit=1 audit_backlog_limit=8192/' /etc/kernel/cmdline
```
>[!INFO]
>`audit=1` включает ядерную подсистему аудита. Она пишет события в audit netlink; если `auditd` не запущен, часть уходит в printk/journald. `lsm=...` включает AppArmor и другие LSM, а их отказы тоже идут через audit.
>
>`audit=1` полезен для разбора отказов AppArmor, контроля входов и изменений файлов, а также для требований совместимости. Цена — дополнительный объём логов и небольшие накладные расходы. `audit_backlog_limit=8192` увеличивает очередь, чтобы при всплеске событий не было `audit: kauditd hold queue overflow`.
>
>`kauditd_printk_skb: N callbacks suppressed` — это rate-limit вывода в printk, а не ошибка: audit-события не успевают печататься в journald. Смотреть их лучше через `ausearch`/`aureport`, если запущен `auditd`.

**Пример правила для отслеживания изменений `/etc/passwd`:**
```bash
auditctl -w /etc/passwd -p wa -k passwd_changes
```
**Проверить события:**
```bash
ausearch -k passwd_changes
```
>[!NOTE]
>Правило выше действует до перезагрузки. Для постоянного хранения добавить его в файл в `/etc/audit/rules.d/` и перезапустить `auditd`.

**Обновить и подписать ядро:**
```bash
mkinitcpio -P
```
#### Для работы уведомлений от Apparmor нужно:
**Установить пакеты:**
```bash
runuser -u vlad paru -S --asdeps --needed python-notify2 python-psutil
```
**Создать группу аудита:**
```bash
groupadd --system audit
```
**Добавить юзера в группу аудита:**
```bash
usermod vlad -aG audit
```
**Добавить группу аудита в конфига аудита:**
```bash
sed '/log_group = root/s/root/audit/' -i /etc/audit/auditd.conf
```
**Чтобы systemd-tmpfiles не сбрасывал права `/var/log/audit` (Arch Wiki):**
```bash
cat << _EOF_ > /etc/tmpfiles.d/audit.conf
z /var/log/audit 750 root audit - -
_EOF_
```
**Создать папку автостарт, если нет:**
```bash
runuser -u vlad mkdir -p /home/vlad/.config/autostart
```
**Добавить .desktop файл для уведомления:**
```bash
runuser -u vlad bash -c 'cat << _EOF_ >> /home/vlad/.config/autostart/apparmor-notify.desktop
[Desktop Entry]
Type=Application
Name=AppArmor Notify
Comment=Receive on screen notifications of AppArmor denials
TryExec=aa-notify
Exec=aa-notify -p -s 1 -w 60 -f /var/log/audit/audit.log
StartupNotify=false
NoDisplay=true
_EOF_'
```
**Запустить аудита:**
```bash
systemctl enable auditd.service
```

**Создать файл syslog, если его нет:**
```
touch /var/log/syslog
```
**Сниманием комментарий с write-cahe:**
```bash
sed '/write-cache/s/^#//' -i /etc/apparmor/parser.conf
```
## Графические окружения:
> [!NOTE]
> На этом этапе можно начинать устанавливать графическое окружение желательно выбрать одно из окружений, т.к. при параллельном использовании одно окружение может влиять на другое

[Gnome](/Среды%20рабочего%20стола/Gnome.md)

[KDE](/Среды%20рабочего%20стола/KDE.md)
## XDG-USER-DIRS
Множество программ используют спецификацию XDG, и для таких программ, как файловый менеджер можно прямо указать расположение типовых каталогов (изображения,  документы и т.п.) Это неплохая альтернатива мягким ссылкам

**Установить:**
```bash
runuser -u vlad paru -S --needed xdg-user-dirs
```

**Указать папки для типовых каталогов:**
```bash
runuser -u vlad mkdir -p /home/vlad/.config && \
runuser -u vlad bash -c 'cat << _EOF_ > /home/vlad/.config/user-dirs.dirs
# This file is written by xdg-user-dirs-update
# If you want to change or add directories, just edit the line you are
# interested in. All local changes will be retained on the next run.
# Format is XDG_xxx_DIR="$HOME/yyy", where yyy is a shell-escaped
# homedir-relative path, or XDG_xxx_DIR="/yyy", where /yyy is an
# absolute path. No other format is supported.
#
XDG_DESKTOP_DIR="/mnt/sdb/Рабочий стол"
XDG_DOWNLOAD_DIR="/mnt/sdb/Загрузки"
XDG_TEMPLATES_DIR="$HOME/Шаблоны"
XDG_PUBLICSHARE_DIR="$HOME/Общедоступные"
XDG_DOCUMENTS_DIR="/mnt/sdb/YandexDisk/Компьютер SURFACE-BOOK/Документы"
XDG_MUSIC_DIR="/mnt/sdb/Музыка"
XDG_PICTURES_DIR="/mnt/sdb/YandexDisk/Компьютер SURFACE-BOOK/Изображения"
XDG_VIDEOS_DIR="/mnt/sdb/Видео"
_EOF_'
```

### Шрифты:
```bash
runuser -u vlad paru -S --needed ttf-ubuntu-nerd ttf-space-mono-nerd ttf-meslo-nerd-font-powerlevel10k
```
>[!NOTE]
>Пакета `ttf-spacemono` больше нет в AUR. Актуальная замена — `ttf-space-mono-nerd` из `extra` (тот же Space Mono с патчем Nerd Font). Если нужен шрифт без патча — `ttf-space-mono` из AUR.

### Trim:
#### Непрерывный Trim:
В F2FS по умолчанию включён f2fs, который ведёт себя как непрерывный со своими особенностями

#### Периодический Trim:
**В /etc/fstab добавить nodiscard:**
```bash
genfstab -U / >> /etc/fstab
```
**Включение, старт и вывод периодического Trim:**
```bash
systemctl enable fstrim.service && \
systemctl start fstrim.service && \
systemctl status fstrim.service
```
> [!NOTE]
> Естественно, если стоит f2fs, то включать периодический Trim не стоит. У f2fs есть свой Trim

### ssh
**Установка**:
```bash
runuser -u vlad paru -S --needed openssh
```
%%
TODO: надо сюда добавить настройки по безопасности
%%

**Включить юнит:**
```bash
systemctl enable sshd.service
```
### Перезагрузиться
> [!NOTE]
>Обязательно проверить, что UKI файлы на 100% собраны и без ошибок.
>Так как в этап создания initramfs теперь подвязаны драйвера nvidia и подпись файлов для secure boot,
>то теперь (а логичней сделать отдельный хук для этого) нужно чтобы хуки от nvidia и подписи срабатывали.
>Нужно в конце сгенерировать mkinitcpio и подписать ядра:

```bash
mkinitcpio -P
```
**Выйти из chroot:**
```bash
exit
```
**Отмонтировать все тома и диски если LVM:**
```bash
umount -Rv /mnt &&\
swapoff /dev/mapper/swap &&\
cryptsetup close /dev/mapper/root && \
cryptsetup close /dev/mapper/swap
```

**Перезагрузиться:**
```bash
reboot
```

>[!WARNING]
>Включить secure boot и TPMtrusted compute в UEFI

---
# Всё что ниже нужно делать уже после перезагрузки системы
___
# Часть 5. Настройка после загрузки со своего ядра:
## Повторное подключение по ssh:

**На машине-клиент снова узнать ip его локальный ip (будет примерно 192.168.1.111):**
```bash
ip -br a
```
**Далее на машине-настройщике подключиться по ssh к машине-клиенту:**
```bash
ssh vlad@<ip машины-клиента, который указан выше>
```
## Переменные:
>[!NOTE]
>Пригодятся

**Экспортировать UUID дисков в переменные:**
```bash
export NVME0N1P1=$(lsblk -dno UUID /dev/nvme0n1p1) \
NVME0N1P2=$(lsblk -dno UUID /dev/nvme0n1p2) \
NVME0N1P3=$(lsblk -dno UUID /dev/nvme0n1p3) \
ROOT=/dev/mapper/root \
SWAP=/dev/mapper/swap
```
### Проверка Apparmor:
**Проверить, работает ли aa-notify (должно быть хоть одно выполнение команды):**
```bash
pgrep -ax aa-notify
```

## Настройка LUKS ЧЕРЕЗ TPMtrusted compute
>[!NOTE]
>Помимо systemd-cryptenroll есть ещё Clevis, но он в итоге себя показал намного быстрее при загрузке
### Systemd-cryptenroll:
**Установить необходимые пакеты:**
```bash
paru -S --needed tpm2-tss tpm2-tools
```
**Проверить распознавание TPM:**
```bash
test -c /dev/tpm0 && echo OK || echo FAIL
```
> [!NOTE]
**Проверить включён ли TPM в UEFI:**

**Создать копию заголовка (Её лучше сразу на какую-то флешку перекинуть):**
```bash
sudo cryptsetup luksHeaderBackup /dev/nvme0n1p3 --header-backup-file /mnt/sdb/header-nvme0n1p3.img
```
%%
!!! Проверить просто sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 . Должно теперь работать без указания устройства
%%
**Привязать LUKS к TPM:**
```bash
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 /dev/nvme0n1p2
```
```bash
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 /dev/nvme0n1p3
```
**Проверить запись ключа:**
```bash
sudo cryptsetup luksDump /dev/nvme0n1p3
```
**Обновить ядра:**
```bash
sudo mkinitcpio -P
```

## Переменные для wayland

> [!NOTE]
> Все подробности можно посмотреть на том же nvidia-tweaks

```bash
sudo bash -c 'mkdir -p /etc/environment.d && \
cat << _EOF_ > /etc/environment.d/10-wayland.conf
CLUTTER_BACKEND=wayland
MOZ_DBUS_REMOTE=1
#_JAVA_AWT_WM_NONREPARENTING=1 #use only with on-reparenting window manager
ELECTRON_OZONE_PLATFORM_HINT=auto
GTK_USE_PORTAL=1
PROTON_ENABLE_WAYLAND=1
_EOF_'
```
>[!NOTE]
>`GTK_USE_PORTAL=1` заставляет GTK3/GTK4-приложения и Firefox отдавать файловые диалоги порталу, и в KDE-сессии они открывают KDE-диалог, а не свой GTK-диалог.

>[!NOTE]
>`PROTON_ENABLE_WAYLAND=1` запускает Proton-игры нативно на Wayland. NTSync в Proton-CachyOS включён по умолчанию; отключается `PROTON_NO_NTSYNC=1`.

>[!WARNING]
>Не задавать глобально `SDL_VIDEODRIVER=wayland` — ломает часть игр; SDL2 сам выбирает Wayland. `QT_QPA_PLATFORM=wayland;xcb` тоже не нужен: Qt5 и Qt6 выбирают Wayland автоматически в Wayland-сессии.

>[!NOTE]
>Приложения, запускаемые через `pkexec` (например Ventoy, WoeUSB), теряют `WAYLAND_DISPLAY` и `XDG_RUNTIME_DIR` и уходят в XWayland. Обход: `pkexec env WAYLAND_DISPLAY=$WAYLAND_DISPLAY XDG_RUNTIME_DIR=/run/user/$(id -u) <команда>`.

>[!NOTE]
>Логичней использовать окружения не сессий или пользователей, а сессии графических сред. Поэтому установить не в переменные оболочки или environment, а в переменные окружения wayland

>[!WARNING]
>Не каждое окружение самостоятельно использует это расположение
>Для тайловых оконных менеджеров логичней использовать переменные внутри конфигов эти файлов

## Брандмауер:
**Установить:**
```bash
paru -S --needed ufw
```
**Стандартные настройки:**
```bash
sudo ufw default deny && \
sudo ufw allow ssh && \
sudo ufw allow Bonjour
```

**Разрешение LLMNR:**

```bash
sudo ufw allow LLMNR
```

**Разрешение ReadyMedia:**
Создание правила:
```bash
cat << _EOF_ > /etc/ufw/applications.d/ufw-readymedia
[ReadyMedia]
title=Ready Media
description=Allow DLNA
ports=8200/tcp|1900/udp
_EOF_
```
Разрешение правила:
```bash
sudo ufw allow ReadyMedia
```

>[!NOTE]
>Если IPTV-плейлист использует multicast (`udp://@239.x.x.x:port` или `rtp://...`), входящий multicast блокируется UFW. Для одного клиента и HTTP/HLS-плейлиста (`http://homeserver.lan/...`) multicast не нужен — достаточно разрешить TCP-порт. Для multicast нужен IGMP/мультикаст-роутинг на пути и отдельное правило UFW.

**Включение ufw:**
```bash
sudo ufw enable && \
sudo systemctl enable --now ufw
```

## Дополнительная безопасность:
### [ClamAV](/Программы%20и%20игры/ClamAV.md)

### [Timeshift](/Программы%20и%20игры/Timeshift.md)

### [UsbGuard](/Программы%20и%20игры/Usbguard.md)

### [Антивирус maldet](/Программы%20и%20игры/Антивирус%20maldet.md)

### Разрешения для важных файлов:
```bash
sudo chmod 600 /etc/cron.deny &&\
sudo chmod 644 /etc/group &&\
sudo chmod 644 /etc/group- &&\
sudo chmod 644 /etc/issue &&\
sudo chmod 644 /etc/passwd &&\
sudo chmod 644 /etc/passwd- &&\
sudo chmod 600 /etc/ssh/sshd_config &&\
sudo chmod 700 /root/.ssh &&\
sudo chmod 700 /etc/cron.d &&\
sudo chmod 700 /etc/cron.daily &&\
sudo chmod 700 /etc/cron.hourly &&\
sudo chmod 700 /etc/cron.weekly &&\
sudo chmod 700 /etc/cron.monthly &&\
sudo chmod 600 /etc/cron.deny &&\
sudo chmod 644 /etc/group &&\
sudo chmod 644 /etc/group- &&\
sudo chmod 644 /etc/issue &&\
sudo chmod 644 /etc/passwd &&\
sudo chmod 644 /etc/passwd- &&\
sudo chmod 600 /etc/ssh/sshd_config &&\
sudo chmod 700 /root/.ssh &&\
sudo chmod 700 /etc/cron.d &&\
sudo chmod 700 /etc/cron.daily &&\
sudo chmod 700 /etc/cron.hourly &&\
sudo chmod 700 /etc/cron.weekly &&\
sudo chmod 700 /etc/cron.monthly
```
### pam_pwquality
pam_pwquality предоставляет защиту от перебора по словарю и помогает настроить политики паролей для всей системы.
**Установить:**
```bash
sudo pacman -S --needed libpwquality
```
Добавление политики:
```bash
sudo bash -c 'cat << _EOF_ > "/etc/pam.d/passwd"
#%PAM-1.0
password required pam_pwquality.so retry=2 minlen=8 difok=6 dcredit=-1 ucredit=-1 lcredit=-1 [badwords=myservice mydomain] enforce_for_root
password required pam_unix.so use_authtok sha512 shadow
_EOF_'
```
>[!NOTE]
>При следующем изменении пароля, нужно будет создать пароль со следующими условиями:
>- запрашивать пароль 2 дополнительных раза в случае ошибки (параметр retry);
>- длина пароля не менее 8 символов (параметр minlen);
>- новый пароль должен отличаться от старого не менее чем шестью символами (параметр difok);
>- не менее 1 цифры (параметр dcredit);
>- не менее 1 буквы в верхнем регистре (параметр ucredit);
>- не менее 1 буквы в нижнем регистре (параметр lcredit);
>- не менее 1 другого символа (параметр ocredit);
>- не содержит слов "myservice" и "mydomain";
>- работает в том числе и для пользователя root.
>Подробнее тут: https://wiki.archlinux.org/title/Security_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#%D0%A2%D1%80%D0%B5%D0%B1%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F_%D0%BA_%D0%BF%D0%B0%D1%80%D0%BE%D0%BB%D1%8E_%D1%81_pam_pwquality

## Настройка графического окружения:
>[!NOTE]
>Продолжаем установку DE

### [KDE](/Среды%20рабочего%20стола/KDE.md#kde-настройка-после-перезагрузки)

### [Gnome](/Среды%20рабочего%20стола/Gnome.md#Gnome-настройка-после-перезагрузки)

### En и Ру словари для aspell и huspell checkers:

```bash
sudo pacman -S aspell-ru hunspell-ru aspell-en hunspell-en_US
```

>[!NOTE]
>Это словари, которые необходимы системе для подчёркивания неправильных слов

## Далее будут личные настройки программы, которые можно установить уже после:

### [Flatpak](/Программы%20и%20игры/Flatpak.md)

### [ZSH](/Программы%20и%20игры/ZSH.md)

### [Neovim](/Программы%20и%20игры/Neovim.md)

### [Bottles и настройка программ](/Программы%20и%20игры/Bottles%20и%20настройка%20программ.md)

### [OpenRGB](/Программы%20и%20игры/OpenRGB.md)
### [Elder Scrools Online](/Программы%20и%20игры/Elder%20Scrools%20Online.md)


### Отключить ssh, если не нужен:
```bash
sudo systemctl disable sshd.service
```

### Готово!
