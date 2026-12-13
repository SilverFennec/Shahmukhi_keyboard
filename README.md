# Shahmukhi_keyboard

Adds the Saraiki letters **ٻ ڳ ڄ ݙ ݨ** to the Pakistani Urdu keyboard layouts on Linux. Each one goes on <kbd>AltGr</kbd> plus the key of the letter it is built from

![Keyboard Layout](./layout.png)

## Install

Download `pk` run this from the folder that contains `pk`:

```bash
mkdir -p ~/.config/xkb/symbols
cp pk ~/.config/xkb/symbols/pk
```

Log out and back in, switch to your Urdu layout, and press <kbd>AltGr</kbd> + <kbd>ب</kbd>. You should get ٻ.
