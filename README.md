# hotkeys-osd

Overlay с шпаргалкой горячих клавиш для XFCE. Вызывается по `Super+.`.

## Установка

```bash
cp bin/hotkeys-osd ~/bin/
chmod +x ~/bin/hotkeys-osd
mkdir -p ~/.config/hotkeys-osd
cp config/hotkeys.conf ~/.config/hotkeys-osd/
```

Привязать к `Super+.` в XFCE:
```
Настройки → Клавиатура → Комбинации клавиш → ~/bin/hotkeys-osd
```

## Зависимости

```bash
sudo pacman -S python-gobject gtk3
```

## Конфиг

`~/.config/hotkeys-osd/hotkeys.conf` — формат:

```
[Секция]
Клавиша | Описание
```
