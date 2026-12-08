# torlink-on-Arch-Linux

**1. Install (pick one)**

With yay:
```bash
yay -S torlink
```

With paru:
```bash
paru -S torlink
```

Or a manual build:
```bash
sudo pacman -S --needed base-devel git npm
git clone https://aur.archlinux.org/torlink.git
cd torlink
makepkg -si
```

**2. Run it**
```bash
torlnk
```
