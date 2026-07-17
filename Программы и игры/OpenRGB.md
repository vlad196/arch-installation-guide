**Установить:**
```bash
paru -S --needed openrgb i2c-tools
```
**Включить i2c-dev, создать группу, если её нет, и войти туда:**
```bash
sudo modprobe i2c-dev || \
sudo groupadd --system i2c || \
sudo usermod $USER -aG i2c
```
**Создать правило для запуска:**
```bash
sudo bash -c 'echo "i2c-dev" >> /etc/modules-load.d/i2c.conf'
```
