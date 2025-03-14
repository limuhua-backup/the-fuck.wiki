# Generic way

You need to install requirements:
- pip
- python
- python-dev (or python-devel on some distros: Fedora, CentOS)

And then install `thefuck` with `pip`:

```bash
pip install --user thefuck
```

> After installation, you may want to [add an alias](https://github.com/nvbn/thefuck/wiki/Shell-aliases) for `fuck`.

# OS X

```bash
brew install thefuck
```

or

```bash
sudo easy_install thefuck
```
or

```bash
sudo port install thefuck
```

# Ubuntu

:exclamation: Do not use `sudo easy_install pip`, it does not work on Ubuntu.

Apt (easier):
```bash
sudo apt install thefuck
```

Python (latest version):
```bash
sudo apt install python3-dev python3-pip python3-setuptools
sudo pip3 install thefuck
```

# Arch

```bash
sudo pacman -S thefuck
```

# Fedora

```bash
sudo dnf install thefuck
# or to get the newest version
sudo dnf install python-pip python-devel
sudo pip install thefuck
```

# Gentoo

```bash
sudo emerge --ask app-shells/thefuck
```
# OpenSUSE

```bash
sudo zypper in python3 python3-devel
sudo pip install thefuck
```

# Void Linux
```bash
sudo xbps-install thefuck
```

# nixOS
- my config is made with intended file `configuration.nix`
- this config is without flakes
```nix
# ...
  environment.systemPackages [
    # ...
    # tba
    thefuck # app which corrects your previous console command
    ];

  programs.thefuck = {     
		enable = true;     
		alias = "fuck";        
		};   
```