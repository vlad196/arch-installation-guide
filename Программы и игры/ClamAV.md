**Установить ClamAV и ClamTk:**
```bash
paru -S clamav clamtk
```

**Закомментировать заблокированное зеркало и добавить новое:**
```bash
sudo bash -c "sed '/DatabaseMirror database.clamav.net/s/^/#/' -i /etc/clamav/freshclam.conf"  &&\
sudo bash -c "sed '/DatabaseMirror /a DatabaseMirror https://pivotal-clamav-mirror.s3.amazonaws.com' -i /etc/clamav/freshclam.conf"
```

**Включить службу clamav:**
```bash
sudo systemctl enable --now clamav-daemon.service
```
>[!NOTE]
>Информация взята отсюда:
>https://interface31.ru/tech_it/2022/06/nastraivaem-antivirusnuyu-zashhitu-v-real-nom-vremeni-na-osnove.html
