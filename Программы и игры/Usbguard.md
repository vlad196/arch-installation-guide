**Установить:**
```bash
paru -S usbguard
```
**Разрешить все подключенные устройства:**
```bash
sudo bash -c "usbguard generate-policy > /etc/usbguard/rules.conf"
```
**Включить usbguard:**
```bash
sudo groupadd --system usbguard || \
sudo usermod $USER -aG usbguard
```
**Включить IPC-группу usbguard:**
```bash
sudo bash -c "sed '/IPCAllowedGroups=/s/\$/usbguard/' -i /etc/usbguard/usbguard-daemon.conf"
```
 >[!NOTE]
>В вики arch описана работа с wheel группой, но для единообразия сделана отдельная группа по подобию отдельной группы audit.

**Включить dbus-версию юнита:**
```bash
sudo systemctl enable --now usbguard-dbus.service
```
>[!NOTE]
>Если нужен чисто CLI клиент, то достаточно usbguard.service

#### Usbguard qt апплет:
**Установить usbguard-qt:**
```bash
paru -S usbguard-qt
```
