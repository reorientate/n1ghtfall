<h1 align="center"> n1ghtfall (v3.0.2) </h1>

<h3 align="center"> oh-my-zsh inspired zsh terminal theme! </h3>

<img width="634" height="462" alt="Screenshot 2026-12-21 at 11 18 05 PM" src="https://github.com/user-attachments/assets/5ec5fc10-8bff-4fe3-9f27-71f284402aba" />

<img width="754" height="462" alt="Screenshot 2026-12-21 at 11 19 51 PM" src="https://github.com/user-attachments/assets/086715d1-b7a3-4912-83d6-a7dfa6be407a" />

<img width="634" height="462" alt="Screenshot 2026-12-21 at 11 26 27 PM" src="https://github.com/user-attachments/assets/1822ca4b-a839-4835-8e5e-d1d003c3fad0" />

> note: these previews are with some terminal settings modified to make it look better

> other note: "n1ghtfall" in "\[your_username@n1ghtfall\]" will be replaced with your computer's hostname, that was just for visuals

> [!IMPORTANT]
> Enable `xterm_256color` in your terminal settings!
> 
> <img width="455" height="301" alt="Screen Shot 2026-08-02 at 3 22 05 AM" src="https://github.com/user-attachments/assets/81b4732f-f9b9-472b-8ce0-c19cb6996e4f" />


If you want the best visual experience, you can [download the font i use in previews](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.4.0/IBMPlexMono.zip) (BlexMono Nerd Font)

## Table of Contents
- [Main stuff](#main-stuff)
- [Requirements](#requirements)
- [Installation](#installation)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Note](#note)
- [Contributing](#contributing)

## Main stuff

Features:
* 40+ useful command aliases
* Cool look
* fzf and zsh-autosuggestions support
* (Soon) Banner animation
* Auto-updates every 1 hour (configurable)
* Backups your original Zsh config
* Easily Uninstallable
* All in Zsh

.zshrc code can now be found [in the wiki!](https://github.com/reorientate/n1ghtfall/wiki/n1ghtfall-3.0.1-.zshrc-code)

(Recommended) If you want to remove the "last login (...) at ttys(...)", you can just create a file:
```zsh
touch ~/.hushlogin
```

The Zsh config is a dotfile that is stored in your home directory named ```.zshrc```, which n1ghtfall backs up at ```~/.n1ghtfall-backups```

You can modify the new n1ghtfall Zsh config with this command:
```zsh
nano ~/.zshrc
```
(nano is a usually builtin text editor for terminal)

When you download, your backup zsh will stored in ```zshbackup``` in your home directory

When you want to uninstall, you can run ```nf-uninstall``` to uninstall n1ghtfall

## Requirements

* macOS (other platforms are untested, see the [Note](#note) below)
* Zsh (a recent version of it)
* `git` and `curl` installed

## Installation

### First Option (Quickest Way)
Open your terminal and run this command:
```zsh
curl -fsSL 'raw.githubusercontent.com/reorientate/n1ghtfall/refs/heads/main/install.sh' | bash
```
This runs the installer script

> [!WARNING]
> As some of you may know, cURLing a script from the internet then piping to a shell interpreter (usually sh and bash) is a very bad practice, as you can unknowingly install malware onto your device without any security measures
>
> Consider checking out the install.sh script for the paranoid people!

### Second Option (for the people that dont like curling and piping to shell)

(make sure you are in home directory)

(recommended, but optional) backup your original .zshrc:
```zsh
mkdir -p zshbackup
```
```zsh
mv ~/.zshrc zshbackup 
```
now clone this repo:
```zsh
git clone https://github.com/reorientate/n1ghtfall n1ghtfall
```
then move n1ghtfall .zshrc to home directory
```zsh
mv n1ghtfall/.zshrc ~
```
One-liner for it all:
```zsh
mkdir -p zshbackup && mv ~/.zshrc zshbackup && git clone https://github.com/reorientate/n1ghtfall n1ghtfall && mv n1ghtfall/.zshrc ~ && clear && source ~/.zshrc
```

Restart terminal or ```source ~/.zshrc``` to load!

## Updating

n1ghtfall auto-updates every 1 hour by default (configurable). If you want to check for updates manually, you can re-run the installer or pull the latest changes if you cloned the repo directly

## Uninstalling

Run:
```zsh
nf-uninstall
```
This restores your original `.zshrc` from `~/.n1ghtfall-backups` (or `zshbackup`, depending on how you installed).

## Troubleshooting

* **Colors look washed out:** double check the macOS Terminal setting shown in the screenshot above is enabled.
* **"Last login" message won't go away:** run `touch ~/.hushlogin` as noted above.
* **Something looks broken on Linux/Windows:** see the [Note](#note) below — other platforms aren't officially supported yet.

## NOTE
this theme might not work or might not look that good on other platforms because im too lazy (and dont have that much storage space) to make virtual machines\

BUT, i do know that it somewhat runs ok on these OSes:\
&emsp;&emsp;Kali Linux\
<img width="400" height="225" alt="Screenshot_2026-08-10_21_58_12" src="https://github.com/user-attachments/assets/2fd31bdf-d06a-4f44-ab80-68bef54fd741" />\
&emsp;&emsp;antiX Linux (at least in ROXterm)\
<img width="400" height="225" alt="Screenshot_2026-08-30_13-52-59" src="https://github.com/user-attachments/assets/bbed8be3-4c88-4445-9a5e-2143b0c5e32d" />\
&emsp;&emsp;Debian 13 (Trixie) with TDE (Trinity Desktop Environment)\
&emsp;&emsp;Arch Linux (hyprland!)\
&emsp;&emsp;(MAYBE) Windows 10 with Git Bash

And of course, it works perfectly fine in macOS, at least in macOS 12.7.6 (Monterey) and macOS 15.7.9 (Sequoia)

## Contributing

Issues and pull requests are welcome! If you run into a bug or have an idea for a new alias or feature, feel free to open an issue!

made with love from reorientate!
