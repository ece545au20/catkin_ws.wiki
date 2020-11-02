# Working Environment and Tools

* Virtual Machine
* VSCode
* SSH
* Terminator & Tmux (multiple re-sizable terminal panels in single window)
* TeamViewer

## Virtual Machine

We will be working with [ROS](http://wiki.ros.org) under the Ubuntu Linux operating system. We recommend running Ubuntu, with our pre-installed MuSHR car simulation environment, as a virtual machine. We have pre-installed and configured the software for you.  Here are instructions on how to install the virtual machine client and the class virtual machine.

- Download and install the VMware client. All UW students can download the VMware client software for free from [here](https://e5.onthehub.com/WebStore/ProductsByMajorVersionList.aspx?ws=a4fce2bc-ac2d-de11-a497-0030485a8df0&vsro=8).  For Mac users, download VMware Fusion 12 Player.  For Windows users, download VMware Workstation 16 Player.

- Download the class VM Instance. We recommend that you use our pre-configured virtual machine (download MuSHR_Student.ova file from [here](https://drive.google.com/file/d/1k3B6DSLTFJueBLJN0EINJfWLYdPLrJJk/view?usp=sharing)). Since the development environments, ROS, and robot simulation software are set up correctly in this virtual machine. And you will be able to enjoy the fun of robotics without going through a lot of trouble.

- Install & run the VM Start the VMware client. Import and run the .ova file you downloaded.

- Log in to the Ubuntu Guest OS Use the login information below to sign in to Ubuntu.

``` bash
User name: robot
Password: prl_robot
```

## WSL on Windows

Thanks for Miller’s contribution of this [WSL ROS Mushur Setup tutorial](https://github.com/msakmar/UW_EEP545-AU20_WSL2-ROS-Mushr-Setup)

## VSCode
Code Editor We recommend using [VSCode](https://code.visualstudio.com/).
### Useful extension.
  - [Material Theme](https://marketplace.visualstudio.com/items?itemName=Equinusocio.vsc-material-theme)
  - [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)
  - [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh)
  - [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
  - [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)
  - [Bracket Pair Colorizer 2](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer-2)
  - [highlight-icemode](https://marketplace.visualstudio.com/items?itemName=iceliu.highlight-icemode)
  - [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow)
  - [CMake](https://marketplace.visualstudio.com/items?itemName=twxs.cmake)

## SSH
To SSH into a server, run:

``` bash
ssh username@HostIP
```

Typing in your password may get tiresome. To set up passwordless authentication, generate a pair of SSH keys and copy them to your server:

``` bash
ssh-keygen # Press Enter to accept defaults, password is optional
ssh-copy-id username@HostIP
```

Even without having to type your password, it may be annoying to open multiple SSH windows. You can use tools like [tmux](https://github.com/hcrlab/wiki/wiki/Development-Environment%3A-tmux) to maintain multiple virtual terminals within a single SSH session.

- [More documentation on SSH](https://github.com/hcrlab/wiki/wiki/Development-Environment%3A-SSH)

Note that using SSH, you will not be able to access any GUIs.

## Terminator & Tmux
### Terminator
- [Installation & Usage](https://www.2daygeek.com/terminator-linux-terminal-emulator-supports-multiple-terminals-in-one-window/)
![](https://community.linuxmint.com/img/screenshots/terminator.png)
### Tmux
- [How I Use tmux For Local Development](https://deliciousbrains.com/tmux-for-local-development/)
- [HCR Lab tmux tutorial](https://github.com/hcrlab/wiki/wiki/Development-Environment%3A-tmux)
![](https://cdn.deliciousbrains.com/content/uploads/2019/09/25080159/remote-tmux-with-second-window-1.png)
## Teamviewer
https://www.teamviewer.com/en-us/
