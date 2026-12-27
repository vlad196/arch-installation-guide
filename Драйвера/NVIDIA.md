## NVIDIA:
>[!NOTE]
>Указываем актуальное ядро, если ещё не указали:
>```bash
>export MAIN_KERNEL=linux-cachyos-sched-ext
>```


**Скопировать cmdline для основного ядра:**
```bash
cp /etc/kernel/cmdline /etc/kernel/cmdline-nvidia
```
**Добавить module_blacklist для nvidia:**
```bash
sed -i -e 's/$/ module_blacklist=nvidia,nvidia_modeset,nvidia_uvm,nvidia_drm/' /etc/kernel/cmdline
```
**Добавить module_blacklist для nouveau:**
```bash
sed -i -e 's/$/ module_blacklist=nouveau/' /etc/kernel/cmdline-nvidia
```
**Скопировать mkinitcpio.conf:**
```bash
cp /etc/mkinitcpio.conf.d/mkinitcpio.conf /etc/mkinitcpio.conf.d/mkinitcpio-nvidia.conf
```

**Изменить preset для основного ядра:**
```bash
cat << _EOF_ > /etc/mkinitcpio.d/$MAIN_KERNEL.preset
# mkinitcpio preset file for the '$MAIN_KERNEL' package

ALL_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-$MAIN_KERNEL"

PRESETS=('default' 'fallback' 'nvidia')

#default_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
#default_image="/boot/initramfs-$MAIN_KERNEL.img"
default_uki="/efi/EFI/Linux/arch-$MAIN_KERNEL.efi"
default_options="--cmdline /etc/kernel/cmdline"

#fallback_config="/etc/mkinitcpio.conf.d/mkinitcpio.conf"
#fallback_image="/boot/initramfs-$MAIN_KERNEL-fallback.img"
fallback_uki="/efi/EFI/Linux/arch-$MAIN_KERNEL-fallback.efi"
fallback_options="-S autodetect"

nvidia_config="/etc/mkinitcpio.conf.d/mkinitcpio-nvidia.conf"
nvidia_uki="/efi/EFI/Linux/arch-$MAIN_KERNEL-nvidia.efi"
nvidia_options="--cmdline /etc/kernel/cmdline-nvidia"
_EOF_
```

**Добавить модули NVIDIA в mkinitcpio:**
```bash
sed -e 's/\(MODULES=(\)/\1nvidia nvidia_modeset nvidia_uvm nvidia_drm/' -i /etc/mkinitcpio.conf.d/mkinitcpio-nvidia.conf
```
**Установить пакеты:**
```bash
pacman -Sy --needed nvidia-dkms lib32-nvidia-utils
```
>[!NOTE]
>nvidia-beta-dkms может ругаться на зависимости, если они тоже были явно установлены, поэтому вместо nvidia-beta-dkms nvidia-utils-beta и nvidia-settings-beta можно просто nvidia-beta-dkms

>[!NOTE]
>Если стоит cachyos репозиторий и его ядро, ставим одноимённый бинарник драйвера:
>```bash
>pacman -Sy ${MAIN_KERNEL}-nvidia lib32-nvidia-utils libva-mesa-driver
>```

```bash
pacman -S nvidia-settings opencl-nvidia
```

**Убираем module_blacklist в /dev/null, который появляется вместе с пакетом nvidia-utils:**
```bash
ln -s /dev/null /etc/modprobe.d/nvidia-utils.conf
```
**Убираем nvidia-no-freeze-session в /dev/null, который появляется вместе с пакетом nvidia-utils:**
```bash
mkdir -p /etc/systemd/system/systemd-homed.service.d && \
ln -s /dev/null /etc/systemd/system/systemd-homed.service.d/10-nvidia-no-freeze-session.conf && \
mkdir -p /etc/systemd/system/systemd-suspend.service.d && \
ln -s /dev/null /etc/systemd/system/systemd-suspend.service.d/10-nvidia-no-freeze-session.conf && \
mkdir -p /etc/systemd/system/systemd-suspend-then-hibernate.service.d && \
ln -s /dev/null /etc/systemd/system/systemd-suspend-then-hibernate.service.d/10-nvidia-no-freeze-session.conf && \
mkdir -p /etc/systemd/system/systemd-hibernate.service.d && \
ln -s /dev/null /etc/systemd/system/systemd-hibernate.service.d/10-nvidia-no-freeze-session.conf && \
mkdir -p /etc/systemd/system/systemd-hybrid-sleep.service.d && \
ln -s /dev/null /etc/systemd/system/systemd-hybrid-sleep.service.d/10-nvidia-no-freeze-session.conf
```

### NVIDIA TWEAKS
Множественные исправления, большую часть которых взял отсюда (https://github.com/ventureoo/nvidia-tweaks)
Исправляет следующее:
- добавляет поддержку PAT
- "потенциально" ускоряет производительность за счёт безопасности (Если выберите безопасность, то закомментируйте NVreg_InitializeSystemMemoryAllocations)
и т.п.
Всё расписано в самом конфиге, либо же, можно посмотреть на самом гитхабе выше.

Некоторые опции закомментированы, т.к. они либо не нужны, либо не поддерживаются, либо влекут за собой проблемы.
Закомментированы следующие:
- NVreg_EnableResizableBar т.к. устройство не поддерживает resizable bar
**Добавить в modprobe.d:**

```bash
cat << _EOF_ > /etc/modprobe.d/nvidia-tweaks.conf
# options nvidia NVreg_UsePageAttributeTable=1
#
# В open-модуле (615+) этого параметра больше нет: ядро выдаёт
# nvidia: unknown parameter 'NVreg_UsePageAttributeTable' ignored.
# Раскомментировать только для проприетарного nvidia-dkms, если параметр поддерживается.
#
# NVreg_UsePageAttributeTable=1 (Default 0) - Activating the better
# memory management method (PAT). The PAT method creates a partition type table
# at a specific address mapped inside the register and utilizes the memory architecture
# and instruction set more efficiently and faster.
# If your system can support this feature, it should improve CPU performance.

#options nvidia NVreg_InitializeSystemMemoryAllocations=0
#
# NVreg_InitializeSystemMemoryAllocations=0 (Default 1) - Disables
# clearing system memory allocation before using it for the GPU.
# Potentially improves performance, but at the cost of increased security risks.
# Write "options nvidia NVreg_InitializeSystemMemoryAllocations=1" in /etc/modprobe.d/nvidia.conf,
# if you want to return the default value.
# Note: It is possible to use more video memory (?)

options nvidia NVreg_EnableStreamMemOPs=1
#
# CUDA Stream Memory Operations in user-mode applications.


#options nvidia NVreg_RegistryDwords="EnableBrightnessControl=1 PowerMizerEnable=0x1;PerfLevelSrc=0x3322;PowerMizerDefaultAC=0x1"
#
# Power Setup (PowerMizer). Maximum performance.


options nvidia NVreg_DynamicPowerManagement=0x02
#
# Enable complete power management. From:
# file:///usr/share/doc/nvidia-driver/html/powermanagement.html

#options nvidia NVreg_EnableResizableBar=1
#
#https://www.nvidia.com/en-us/geforce/news/geforce-rtx-30-series-resizable-bar-support/
# Working just for RTX 3xxx series and CPU since amd ryzen 5xxx\ intel 10th gen
# So you can enable it, if you have it
#(also, you need enable resizable bar in the motherboard)

# options nvidia NVreg_EnableGpuFirmware=1
# Already default
# GSP (GPU System Processor) - this is a special chip which is present on NVIDIA video cards starting
# from Turing and above, which offloads GPU initialization and control tasks, which are usually
#performed on CPU. This should improve performance and reduce the load on the CPU.
#WARNING: I strongly suggest forcing the use of GSP firmware only on the most recent driver, as the first
#releases with its support may contain certain problems. Only starting from 530 you will have support
#for suspend and resume when using GSP firmware. This feature can also work badly on PRIME configurations,
#so please check dmesg logs for errors if you want to use this.

# options nvidia_drm fbdev=1
# Already default
# This options unlock new nvidia framebuffer
_EOF_
```
>[!NOTE]
>Проверить, что в `/etc/modprobe.d/nvidia-tweaks.conf` строка `NVreg_UsePageAttributeTable` закомментирована. Если файл остался от старой установки, при загрузке NVIDIA-режима ядро напишет `nvidia: unknown parameter 'NVreg_UsePageAttributeTable' ignored`.

**Сгенерировать initramfs:**
```bash
mkinitcpio -P
```
>[!NOTE]
>При ручном изменении `/etc/kernel/cmdline*` пакетный хук не пересоберёт UKI. Автоматизировать это можно systemd path unit — см. раздел «Автоматическая пересборка UKI при изменении cmdline» в `Установка Achlinux.md`.

**Добавить юнит для маскирования юнитов от nvidia, когда nouveau запущен**
```bash
cat << _EOF_ > /etc/systemd/system/mask-nvidia.service
[Unit]
Description=Mask NVIDIA services for Nouveau
ConditionPathIsDirectory=!/proc/driver/nvidia
ConditionPathExists=!/etc/systemd/system/nvidia-suspend.service
ConditionPathExists=!/etc/systemd/system/nvidia-hibernate.service
ConditionPathExists=!/etc/systemd/system/nvidia-resume.service

[Service]
Type=oneshot
ExecStart=/usr/bin/systemctl mask nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service

[Install]
WantedBy=multi-user.target
_EOF_
```

**Добавить юнит для снятия маски юнитов nvidia, если сейчас загружен проприетарный драйвер и до этого они были выключены:**
```bash
cat << _EOF_ > /etc/systemd/system/unmask-nvidia.service
[Unit]
Description=Unmask NVIDIA services
ConditionPathIsDirectory=/proc/driver/nvidia
ConditionPathExists=/etc/systemd/system/nvidia-suspend.service
ConditionPathExists=/etc/systemd/system/nvidia-hibernate.service
ConditionPathExists=/etc/systemd/system/nvidia-resume.service

[Service]
Type=oneshot
ExecStart=/usr/bin/systemctl unmask nvidia-suspend.service nvidia-hibernate.service nvidia-resume.service

[Install]
WantedBy=multi-user.target
_EOF_
```
**Добавить скрипт в /etc/profile.d/ для переназначения GL и Mesa библиотек в зависимости от загруженного драйвера**
```bash
cat << '_EOF_' > /etc/profile.d/gpu_env_switcher.sh
# /etc/profile.d/gpu_env_switcher.sh
__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json

if [[ -d /proc/driver/nvidia ]]; then
    # NVIDIA proprietary driver
    export MESA_LOADER_DRIVER_OVERRIDE=zink \
           GALLIUM_DRIVER=zink \
           __GLX_VENDOR_LIBRARY_NAME=mesa \
           PROTON_ENABLE_NGX_UPDATER=1 \
           DXVK_NVAPI_DRS_NGX_DLSS_RR_OVERRIDE=on \
           DXVK_NVAPI_DRS_NGX_DLSS_SR_OVERRIDE=on \
           DXVK_NVAPI_DRS_NGX_DLSS_FG_OVERRIDE=on \
           DXVK_NVAPI_DRS_NGX_DLSS_RR_OVERRIDE_RENDER_PRESET_SELECTION=render_preset_latest \
           DXVK_NVAPI_DRS_NGX_DLSS_SR_OVERRIDE_RENDER_PRESET_SELECTION=render_preset_latest \
           WEBKIT_DISABLE_DMABUF_RENDERER=1 \
           __GL_SHADER_DISK_CACHE_SIZE=12000000000 \
           VKD3D_CONFIG=dxr11,dxr \
           PROTON_ENABLE_NVAPI=1
else
    # Nouveau
    export VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nouveau_icd.json
fi
_EOF_
```
>[!WARNING]
>**Не указывать в `VK_DRIVER_FILES` пути вида `nouveau_icd.i686.json` / `nouveau_icd.x86_64.json`** — в репозитории Arch такого разделения нет, файл один: `/usr/share/vulkan/icd.d/nouveau_icd.json`.
>GL у nouveau в Mesa 26 рендерится через zink (GL on NVK/Vulkan), поэтому при неверном `VK_DRIVER_FILES` загрузчик Vulkan не находит ни одного ICD (`vkCreateInstance: Found no drivers!`), zink не инициализируется и всё падает в `llvmpipe`/`kms_swrast`.
>Явное указание одного файла заодно отсекает `nvidia_icd.json`, который продолжает лежать в `icd.d` от пакета `nvidia-utils`.
>Переменные вида `__GLX_VENDOR_LIBRARY_FILENAMES` и `MESA_VK_DEVICE_SELECT` в текущих Mesa/glvnd не используются (`MESA_VK_DEVICE_SELECT` вообще отсутствует в бинарниках Mesa) — они ничего не делают.
>Также `NOUVEAU_USE_ZINK` в Mesa 26 избыточен: zink у nouveau уже дефолтный.

**Активировать службы:**
```bash
systemctl enable mask-nvidia.service unmask-nvidia.service
```

**Добавить евенты для включения/выключения управления питания во время работы**

```bash
cat << '_EOF_' > /etc/udev/rules.d/71-nvidia.rules
# Enable runtime PM for NVIDIA VGA/3D controller devices on driver bind
ACTION=="add|bind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="auto"

# Disable runtime PM for NVIDIA VGA/3D controller devices on driver unbind
ACTION=="remove|unbind", SUBSYSTEM=="pci", DRIVERS=="nvidia", \
    ATTR{vendor}=="0x10de", ATTR{class}=="0x03[0-9]*", \
    TEST=="power/control", ATTR{power/control}="on"
_EOF_
```

TODO: проверить, актуально ли
#### Установка HOOK для драйверов:
**Hook для Пересборки модулей ядра с драйверами nvidia при обновлении ядра**
```bash
cat << _EOF_ > /etc/pacman.d/hooks/nvidia.hook
[Trigger]
Operation=Install
Operation=Upgrade
Operation=Remove
Type=Package
Target=nvidia-dkms*

[Action]
Description=Update NVIDIA module in initcpio
Depends=mkinitcpio
Depends=sbctl
When=PostTransaction
NeedsTargets
Exec=/bin/sh -c 'while read -r trg; do case \$trg in linux*) exit 0; esac; done; /usr/bin/mkinitcpio -P; /usr/bin/sbctl sign-all'
_EOF_
```
>[!NOTE]
>К сожалению, с AUR скриптами хуки не работают. Заработает если будет обычный пакет nvidia-dkms
