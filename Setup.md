## Setup

NOTE: The following instructions require Arch and AwesomeWM to be installed!

### Manual

1. Clone the package.
    ```bash
    git clone https://github.com/INeido/dots
    cd ./dots
    ```

2. Install the arch requirements.
    ```bash
    pacman -S --needed - < arch_requirements.txt
    ```

3. Don't forget the python requirements.
    ```bash
    # You may need to run...
    python -m ensurepip
    # before running...
    python -m pip install -r python_requirements.txt
    ```

4. Finally, the dots can be installed using dotdrop.
    ```bash
    dotdrop install --profile=PC0
    ```


<details close>
    <summary><samp><b>More Setup</b></samp></summary>

<br>

Optional requirements. For these you have to enable the 'multilib' repository in pacman.

    ```bash
    # Uncomment multilib
    sudo nano /etc/pacman.conf
    
    pacman -S --needed - < opt_requirements.txt
    ```

A few more things to watch out for.

1. Installing oh-my-zsh and plugins:
    ```bash
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended

    git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.config/oh-my-zsh/custom}/plugins/zsh-autosuggestions

    git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.config/oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
    ```

2. Network Manager service has to be enabled and started:
    ```bash
    sudo systemctl enable NetworkManager.service

    sudo systemctl start NetworkManager.service
    ```

</details>


### Tips & Tricks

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