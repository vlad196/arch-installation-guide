### Установка Samba
```bash
sudo pacman -S samba
```

### Настройка

Глобальная настройка и медиа папка:
```bash
sudo bash -c 'cat << _EOF_ > /etc/samba/smb.conf
[global]
# Для UserShares
  usershare path = /var/lib/samba/usershares
  usershare max shares = 100
  usershare allow guests = yes
  usershare owner only = yes
  # Рабочая группа Windows
  workgroup = WORKGROUP
  server string = Samba
  server min protocol = SMB2_02
  server max protocol = SMB3_11
  #server smb encrypt = desired
  map to guest = Bad Password
  #security = user
  # Твики для Apple
  fruit:copyfile = yes
  vfs object = fruit streams_xattr
  #create mask = 0664
  hide dot files = yes
  # Твики для производительности
  server multi channel support = yes
  deadtime = 30
  use sendfile = yes
  min receivefile size = 16384
  aio read size = 1
  aio write size = 1
_EOF_`

Настройка UFW:
```bash
sudo ufw allow CIFS
```
### Samba пользователи

Samba использует Linux пользователей, но имеет собственную базу паролей.
Чтобы добавить пароль в Samba пользователю:
```bash
sudo smbpasswd -a <пользователь>
```
>[!INFO]
>Eсли вы хотите разрешить новому пользователю только доступ к Samba-ресурсам и запретить полноценный вход в систему, можно ограничить возможности входа:
>- отключить командную оболочку - `usermod --shell /usr/bin/nologin --lock _пользователь_samba_`
>- отключить вход по ssh- измените опцию `AllowUsers` в файле `/etc/ssh/sshd_config`

Просмотр списка пользователей:
```bash
sudo pdbedit -L -v
```
### Usershares

Это возможность, позволяющая обычным пользователям добавлять, изменять и удалять собственные ресурсы общего доступа.

1. Создать каталог, в котором будут храниться описания пользовательских общих ресурсов:
``` bash
sudo mkdir /var/lib/samba/usershares
```
2. Создать [группу](https://wiki.archlinux.org/title/Users_and_groups_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)#Управление_группами "Users and groups (Русский)") для пользователей, которые смогут создавать общие ресурсы:

```bash
sudo groupadd -r sambashare
```

3. Изменить владельца каталога на `root`, а группу на `sambashare`:

```bash
sudo chown root:sambashare /var/lib/samba/usershares
```

4. Изменить разрешения каталога `usershares`, чтобы только пользователи из группы `sambashare` могли создавать файлы. Эта команда также устанавливает [sticky bit](https://en.wikipedia.org/wiki/ru:Sticky_bit "wikipedia:ru:Sticky bit"), благодаря которому пользователи не смогут удалять чужие общие ресурсы:

```bash
sudo chmod 1770 /var/lib/samba/usershares
```

Задать эти переменные в конфигурационном файле (ранее это уже сделано):
```bash
[global]
usershare path = /var/lib/samba/usershares
usershare max shares = 100
usershare allow guests = yes
usershare owner only = yes
```

Добавить пользователя в группу sambashare. Заменить `имя_пользователя` на имя вашего linux-пользователя:

```bash
sudo gpasswd sambashare -a <имя_пользователя>
```

[Перезапустить](https://wiki.archlinux.org/title/%D0%9F%D0%B5%D1%80%D0%B5%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D1%82%D0%B8%D1%82%D0%B5 "Перезапустить") службы `smb.service`:
```bash
sudo systemctl restart smb
```
Завершить сеанс и войти снова, чтобы применилось добавление новой группы к пользователю.

Если вы хотите предоставить общий доступ к файлам, находящимся в вашем домашнем каталоге, не забудьте задать доступ как минимум на чтение другим пользователям (`chmod a+rX`).
