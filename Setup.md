NOTE: The following instructions require Arch to be installed!

## Script

Choose one of the below options and run it in your terminal to start the installscript and follow the instructions.

| Method | Command |
| ------ | --------|
| **curl** | `sh -c "$(curl -fsSL https://raw.githubusercontent.com/INeido/dots/master/install.sh)"` |
| **wget** | `sh -c "$(wget -O- https://raw.githubusercontent.com/INeido/dots/master/install.sh)"` |
| **fetch** | `sh -c "$(fetch -o - https://raw.githubusercontent.com/INeido/dots/master/install.sh)"` |

### Possible Errors
### Possible Errors

>:: awesome-git and awesome are in conflict

If you have `awesome` already installed, deinstall it using `sudo pacman -R awesome`. These configs require awesome-git.

## Manual

Clone the package and run the installscript.

```bash
git clone https://github.com/INeido/dots
sh -c "$(cat ./dots/install.sh)" 
```

## Tips & Tricks

1. Installing yay.
    ```bash
    git clone https://aur.archlinux.org/yay.git
    cd yay
    makepkg -si
    ```

2. Enable auto-login using systemd.
    Create a new service by creatign the following file:
    ```bash
    sudo nano /etc/systemd/system/getty@tty1.service.d/autologin.conf
    ```

    Paste this text, with your Username, into the file
    ```
    [Service]
    ExecStart=
    ExecStart=-/sbin/agetty -o '-p -f -- \\u' --noclear --autologin <Username> %I $TERM
    ```

    Retart the daemon
    ```bash
    sudo systemctl daemon-reload
    ```

3. Set your screen DPI.
    First, go to [dpi.lv](https://dpi.lv/) and figure out your DPI.
    You can then enter this DPI in the following file to set it system-wide:
    ```bash
    nano .Xresources
    ```

    Enter ```Xft.dpi: <your DPI>``` and save.