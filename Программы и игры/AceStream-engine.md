### Установка
```bash
paru -S acestream-engine
```
### Запуск
```bash
sudo systemctl start acestream-engine
```
### Настройка ufw для acesttream-engine
Создание правила:
```bash
cat << _EOF_ > /etc/ufw/applications.d/ufw-acestream-engine
[AceStream Engine]
title=Ace Stream HTTP Proxy
description=Allows access to HTTP stream via proxy port
ports=6878/tcp
_EOF_
```
Разрешение правила:
```bash
sudo ufw enable "AceStream Engine"
```
