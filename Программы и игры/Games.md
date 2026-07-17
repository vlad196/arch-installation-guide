## Установка игровой среды из cachyos
Установка мета-пакетов с компонентами и инструментами для игр:
```bash
paru -S cachyos-gaming-meta cachyos-gaming-applications
```

### НастройкаProton-Cachyos

Вся настройка Proton-Cachyos: https://wiki.cachyos.org/ru/configuration/gaming/#umu-launcher-setup

### Старая установка, без репозитория cachyos
**Установить Lutris**
```bash
paru -S lutris
```
Установка опциональных зависимостей:
```bash
paru -S --asdep --needed gvfs innoextract lib32-gamemode lib32-vkd3d vkd3d xorg-xgamma
```
Установка wine:
```bash
paru -S wine
```
Установка опциональных зависимостей:
```bash
paru -S --asdep --needed wine-mono wine-gecko  dosbox lib32-gnutls \
gst-plugins-ugly lib32-gst-plugins-base lib32-gst-plugins-base-libs lib32-gst-plugins-good \
lib32-libpulse lib32-libxcomposite lib32-libxinerama lib32-pcsclite lib32-sdl2 lib32-v4l-utils lib32-pipewire
```
Установка steam:
```bash
paru -S wine
```
Установка опциональных зависимостей:
```bash
paru -S --asdep --needed wine-mono wine-gecko  dosbox lib32-gnutls \
gst-plugins-ugly lib32-gst-plugins-base lib32-gst-plugins-base-libs lib32-gst-plugins-good \
lib32-libpulse lib32-libxcomposite lib32-libxinerama lib32-pcsclite lib32-sdl2 lib32-v4l-utils lib32-pipewire
```
