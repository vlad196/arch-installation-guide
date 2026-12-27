### ZSH
**Установить:**
```bash
paru -S zsh zsh-completions awesome-terminal-fonts
```
**Опциональные зависимости и плагины:**
```bash
paru -S --asdeps --needed zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search git-zsh-completion zsh-doc zshdb grml-zsh-config zsh-lovers
```
>[!NOTE]
>`grml-zsh-config` устанавливает глобальный `/etc/zsh/zshrc`; при использовании oh-my-zsh и powerlevel10k проверить, что он не конфликтует (при проблемах удалить пакет).
**Подключить подсветку синтаксиса и поиск по истории в `~/.zshrc`:**
```bash
echo 'source /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh' >> ~/.zshrc
echo 'source /usr/share/zsh/plugins/zsh-history-substring-search/zsh-history-substring-search.zsh' >> ~/.zshrc
```
**Установить oh-my-zsh:**
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
**Установить тему для zsh:**
```bash
paru -S zsh-theme-powerlevel10k
```
>[!NOTE]
>Пакет `zsh-theme-powerlevel10k-git` заброшен (upstream с 2024 года на «life support», AUR-пакет помечен устаревшим). Официальный `zsh-theme-powerlevel10k` ставит тему по тому же пути, поэтому строка ниже не меняется.

```bash
echo 'source /usr/share/zsh-theme-powerlevel10k/powerlevel10k.zsh-theme' >>~/.zshrc
```

```
zsh
```
**Сменить дефолтный Shell на zsh:**
```bash
chsh -s /bin/zsh
```