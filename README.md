# superD

Меняем `Super + D` с «показать рабочий стол» на переключение между окнами (аналог `Alt + Tab`).

## GNOME (Ubuntu, Debian, Fedora, Arch)

```bash
# Super + D — переключение вперёд
gsettings set org.gnome.desktop.wm.keybindings switch-windows "['<Super>d']"

# Super + Shift + D — переключение назад
gsettings set org.gnome.desktop.wm.keybindings switch-windows-backward "['<Shift><Super>d']"

# (опционально) вернуть Super + D для «показать рабочий стол»
gsettings set org.gnome.desktop.wm.keybindings show-desktop "['<Super>s']"
```

Или через `dconf-editor`: `/org/gnome/desktop/wm/keybindings/switch-windows`.

Чтобы вернуть как было:
```bash
gsettings reset org.gnome.desktop.wm.keybindings switch-windows
gsettings reset org.gnome.desktop.wm.keybindings switch-windows-backward
```

## Hyprland

```conf
bind = SUPER, D, exec, hyprctl dispatch workspace $(($(hyprctl activeworkspace -j | jq '.id') + 1))
```

## KDE Plasma

Настройки → Оборудование → Клавиатура → Сочетания клавиш → KWin → Переключение окон.

## i3 / sway

```conf
bindsym $mod+d exec $rofi_cmd  # если хочешь оставить rofi/wofi
# или
bindsym $mod+d focus next
```

## XFCE

Настройки → Клавиатура → Сочетания клавиш → Приложения → Переключение окон.
