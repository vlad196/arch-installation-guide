### libvirt
**Установить:**
```bash
runuser -u vlad paru -S --needed libvirt virt-manager
```
**Опциональные зависимости:**
```bash
runuser -u vlad paru -S --asdeps --needed swtpm qemu-user-static libappindicator
```
>[!NOTE]
>`swtpm` — эмулятор TPM 2.0 для виртуальных машин (нужен для Windows 11 и др.); `qemu-user-static` — статическая user-mode эмуляция других архитектур; `libappindicator` — иконка virt-manager в системном трее KDE. `openbsd-netcat`, `open-iscsi`, `radvd`, `libvirt-storage-gluster` и `libvirt-storage-iscsi-direct` для локальных VM не требуются.
**Включить legacy-демон:**
```bash
systemctl enable --now libvirtd.service
```
>[!NOTE]
>В Arch пакет libvirt может использовать модульные демоны (`virtqemud`, `virtnetworkd` и т.д.) вместо legacy `libvirtd`. Если они уже включены, отдельный `libvirtd.service` не нужен.

#### TPM и шифрование секретов
>[!WARNING]
>libvirtd использует `LoadCredentialEncrypted=secrets-encryption-key:/var/lib/libvirt/secrets/secrets-encryption-key`. Ключ привязан к TPM. После очистки TPM, смены прошивки или переноса диска на другую плату libvirtd падает с `TPM key integrity check failed` и `Failed at step CREDENTIALS`.
>
>Если VM с зашифрованными секретами нет, удалить старый ключ и пересоздать его.
>
>Если VM или секреты есть, сначала сделать backup и перешифровать секреты; удаление ключа сделает их недоступными.

**Пересоздать ключ, если зашифрованных секретов нет:**
```bash
systemctl stop libvirtd.service
rm /var/lib/libvirt/secrets/secrets-encryption-key
systemctl start virt-secret-init-encryption.service
systemctl start libvirtd.service
```
**Проверить состояние:**
```bash
systemctl status libvirtd.service
virsh secret-list
```
