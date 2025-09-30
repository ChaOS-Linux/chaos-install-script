# Packages

This is a list of packages that need to be installed on Arch.

## Framework Specific Packages
// Ask if on a framework laptop. If yes ask if AMD or Intel and install the appropriate packages.
### General:
tuned
tuned-ppd
#### Fingerprint Reader:
fprintd
libfprint
### AMD Specific:
amd-ucode
mesa 
vulkan-radeon
libva-mesa-driver
mesa-vdpau
### Intel Specific:
intel-ucode
thermald

## Desktop AMD Packages:
// If no to laptop, assume AMD Desktop and install these packages.
amd-ucode
mesa 
vulkan-radeon
libva-mesa-driver
mesa-vdpau

## Generic Packages:
### Mandatory:
base
linux
linux-firmware
linux-headers
zram-generator
networkmanager
dosfstools
e2fsprogs
btrfs-progs
exfatprogs
ntfs-3g
iwd
sudo
xdg-user-dirs
wl-clipboard
fwupd
### Window Manager:
#### Hyprland:
hyprland
hyprpaper
hyprpicker
hypridle
hyprlock
xdg-desktop-portal-hyprland
xdg-desktop-portal
hyprsysteminfo
hyprsunset
hyprpolkitagent
hyprland-qt-support
hyprqt6engine
hyprcursor
hyprutils
hyprlang
hyprwayland-scanner
hyprgraphics
hyprland-qtutils
aquamarine
qt5-wayland
qt6-wayland
##### Status Bars:
ags-hyprpanel-git   // AUR Install
###### HyprPanel Dependencies:
pacman-contrib
power-profiles-daemon
grimblast
##### Login Manager:
sddm
##### App Launchers:
wofi
##### Screenshot:
### Terminal Utilities:
nano
btop
bash-completion
#### Terminal Sessions:
// Default Ghostty
ghostty
kitty
### Audio:
// If yes to audio, install all audio
pipewire
pipewire-alsa
pipewire-pulse
pipewire-jack
wireplumber
sof-firmware
alsa-utils
### Bluetooth:
// If yes to Bluetooth, install all Bluetooth
bluez
bluez-utils
blueman
### File Manager:
// Choose one. Default thunar.
dolphin     // KDE
nautilus    // Gnome
thunar      // XFCE
#### Automatically Mount Disks:
udiskie
udisks2
### Printers:
cups
### Developer:
git
wget
openssh
### System Utilities:
btop
amdgpu_top
fdisk
man-db
man-pages
texinfo
flatpak
gvfs
p7zip
unrar
yay // For installing AUR packages.
### Gaming:
### Media Player:
vlc
### Fonts:


## Flatpaks
### Web Browsers:
io.github.zen_browser.zen
### Utilities:
io.missioncenter.MissionCenter
bazzar // Flatpak GUI for browsing, searching for, and installing Flatpaks
flatseal
bitwarden
proton vpn
embellish // Install and manage nerd fonts.
flatseal
#### Framework Laptop Optional:
yafi // Yet Another Framework Interface
### Developer:
vscodium
GitKraken
GitButler
### Gaming:
vesktop
steam
heroic