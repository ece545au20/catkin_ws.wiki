# Working Environment and Tools

* Virtual Machine
* VSCode
* SSH
* Terminator & Tmux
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
![](https://www.google.com/imgres?imgurl=https%3A%2F%2F1.bp.blogspot.com%2F-pBBJoLyOUbs%2FTi9BfXqRu7I%2FAAAAAAAADUk%2FUw-4Zy9pAQU%2Fw1200-h630-p-k-no-nu%2F2008-08-17-terminator.png&imgrefurl=https%3A%2F%2Fgnometerminator.blogspot.com%2Fp%2Fintroduction.html&tbnid=e0fCJ60bulyvJM&vet=12ahUKEwihto2ri7jsAhUEx54KHUsJA5AQMygAegUIARCjAQ..i&docid=dMB5zPHzlPlpBM&w=1200&h=630&q=terminator%20linux&ved=2ahUKEwihto2ri7jsAhUEx54KHUsJA5AQMygAegUIARCjAQ)

## Teamviewer
https://www.teamviewer.com/en-us/