# Vivado

We prefer version 2018.3. The newer ones are 2-3 times larger in size, but the new features don't really make a difference for us.
The installers can be downloaded [here](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/archive.html).

Make sure to download `Vivado Design Suite - HLx Editions - 2018.3  Full Product Installation` and NOT `Vivado Design Suite - HLx Editions Update 1 - 2018.3`

Here's some info on what's compatible with what, and some known fixes.

| Version |     Windows 10     |    Ubuntu 18.04    |  Ubuntu 20.04                       |
|:-------:|:------------------:|:------------------:|:----------------------------------:|
|  2018.3 | :heavy_check_mark: | :heavy_check_mark: |                                                              :question:                                                             |
|  2019.2 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark:  <br> [Fix Vitis breaking other programs](https://forums.xilinx.com/t5/Vitis-Acceleration-SDAccel-SDSoC/Vitis-LD-LIBRARY-PATH-is-causing-errors-in-other-programs/td-p/1047177) <br> Some workaround needed for simulation (TBD)   |
|  2020.1 | :heavy_check_mark: |     :question:     | :heavy_check_mark:  <br> [Fix installer](https://forums.xilinx.com/t5/Installation-and-Licensing/Xilinx-Unified-Installer-2020-1-Exception-in-thread-quot-SPLASH/m-p/1114416) <br> [Fix libtinfo error](https://forums.xilinx.com/t5/Design-Entry/libtinfo-so-6-instead-of-libtinfo-so-5/td-p/1000106)|

### Installation
#### 2018.3

Select the _HL WebPACK_ option (this is the free one) and configure the installer like this:

<img src="images/vivadoinstall20183.png" width="80%">

#### 2019.2+ 

Select the _Vitis_ option and configure the installer like this:

<img src="images/vivadoinstall20192.png" width="80%">

#### Additional steps on Linux
You should run the provided setup script before running the applications. This sets the `PATH` variable and does some other stuff too. I guess the best way to do it is adding this line to your `.bashrc`:

`source <Vivado install dir>/Vivado/<version>/settings64.sh`

### Add PYNQ board files

Download the board files [here](https://github.com/xupsh/pynq-supported-board-file). 
Copy them to:
```
<Vivado install dir>/Vivado/<version>/data/boards/board_files
```

# Git

### Windows

Download it from [here](https://git-scm.com/downloads). It includes Git BASH, Git Gui, and gitk.

### Linux

I guess you know what to do. 

If not:
```
sudo apt install git gitk git-cola
```
Or use your favorite package manager instead of `apt`. `gitk` is a simple git tree viewer. I also like to use `git-cola` to stage things. It's very similar to Git Gui on Windows.

### Configuration
Start Git BASH in Windows or open a terminal in Linux. Set your username and email address with these two commands:
```
git config --global user.name "myusername"
git config --global user.email "myemail@gmail.com"
```
These will be visible in your commits. It doesn't have to be the same one that you use on GitHub, but it's better to do that, because your commits will be linked to your user profile.

