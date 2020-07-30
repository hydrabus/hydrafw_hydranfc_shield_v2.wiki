## Getting Started with HydraBus and STM32CubeIDE 

The aim of this page is to explain How to Build / Flash and Debug HydraBus firmware with STM32CubeIDE on Windows & Linux.

## 1) Hardware requirements
  * [HydraBus v1](https://hydrabus.com/hydrabus-1-0-specifications)
  * [HydraNFC Shield v2](https://hydrabus.com/hydranfc-shield-v2-specifications)
  * [STLINK-V3SET (Programmer/Debugger)](https://www.st.com/en/development-tools/stlink-v3set.html#sample-buy)
  * 10x high quality Dupont Wire 2.54mm female to female with min length 8cm (do not exceed 10cm if possible especially to reach maximum speed with SWD 24MHz...)
    * Only 9x "Dupont Wire 2.54mm female to female" are required but it is always better to have more/spare ...

## 2) Connect STLINK-V3SET (Programmer/Debugger) to HydraBus v1 / HydraNFC Shield v2

### 2-1) Connect STLINK-V3SET SWD to HydraBus v1 SWD (for basic debugging):
  ![Connect STLINK-V3SET SWD to HydraBus v1 SWD](HydraBus_v1_HydraNFC_Shield_v2_Debug_SWD_STLINK-V3SET.jpg)

### 2-2) Connect STLINK-V3SET SWD / SWO & USART1(TX/RX) to HydraBus v1 (for advanced debugging/traces):
  ![Connect STLINK-V3SET SWD/SWO/USART to HydraBus v1](HydraBus_v1_HydraNFC_Shield_v2_Debug_SWD_SWO_VCD_USART1_STLINK-V3SET.jpg)

## 3) Software requirements
### 3-1) Install STM32CubeIDE v1.4 or more
* Download and install [STM32CubeIDE v1.4 or more for Linux or Windows](https://my.st.com/content/my_st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-ides/stm32cubeide.html#get-software)
  * Note1: STM32CubeIDE is free but it requires a registration on ST website to download it
  * Note2: All steps in this page have been validated with STM32CubeIDE v1.4.0 and using firmware https://github.com/hydrabus/hydrafw_hydranfc_shield_v2/commit/4638274402310b327aa2df5df8ccb05e2bc68964

### 3-2) Install developer tools and clone project repository

* Official compiler for hydrafw [v0.8beta release](https://github.com/hydrabus/hydrafw/tree/v0.8-beta) is [GCC ARM 4.9 2015q3(GNU_ARM_4_9_2015q3)](https://launchpad.net/gcc-arm-embedded/+milestone/4.9-2015-q3-update)
* WARNING: GCC ARM 4.8.x & [GCC ARM 5.0/5-2016-q1](https://bugs.launchpad.net/gcc-arm-embedded/+bug/1570613) shall be avoided as they crash during link of chibios ...
  * This issue shall be fixed with https://launchpad.net/gcc-arm-embedded/+milestone/8-2018-q4-major or more to be confirmed
* Since [8600bd92a5ed083174e0867355f65a743dcfb9df](https://github.com/hydrabus/hydrafw/commit/8600bd92a5ed083174e0867355f65a743dcfb9df), it is possible to use GCC 8.1 and newer to compile hydrafw

	#### 3-2-1) For Windows
    ##### 3-2-1-1) Prerequisites for Windows
    * Install GCC toolchain GNU_ARM_4_9_2015q3 from https://launchpad.net/gcc-arm-embedded/+milestone/4.9-2015-q3-update
      * At end of Installation Install wizard Complete choose only Add path to environment variable
    * Install git from http://msysgit.github.io
    * Install Python 3.x see https://www.python.org/downloads/windows
    *  Default Install Example: `C:\Python3\`
    *  Add in environment variable `PATH` the path to Default Install: `C:\Python3\`
    * Open a Command Prompt window (`cmd.exe`) and type following commands:
    ```
    git clone https://github.com/hydrabus/hydrafw_hydranfc_shield_v2.git hydrafw_hydranfc_shield_v2
    cd hydrafw_hydranfc_shield_v2/
    git submodule init
    git submodule update
    cd ./scripts
    python get-pip.py
    python -m pip install GitPython --upgrade
    python -m pip install intelhex --upgrade
    ```
    ```
    Note: 
    For get-pip.py if you need a proxy for internet access set following variables before to launch
    python get-pip.py:
    set http_proxy=http://proxy.myproxy.com
    set https_proxy=https://proxy.myproxy.com
    ```

	#### 3-2-1) For Linux
    ##### 3-2-1-1) Prerequisites for Linux
    ```
    cd ~
    sudo apt-get install git dfu-util python putty
    wget https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update/+download/gcc-arm-none-eabi-4_9-2015q3-20150921-linux.tar.bz2
    tar xjf gcc-arm-none-eabi-4_9-2015q3-20150921-linux.tar.bz2
    echo 'PATH=$PATH:~/gcc-arm-none-eabi-4_9-2015q3/bin' >> ~/.bashrc
    source ~/.bashrc
    git clone https://github.com/hydrabus/hydrafw_hydranfc_shield_v2.git hydrafw_hydranfc_shield_v2
    cd ~/hydrafw_hydranfc_shield_v2
    git submodule init
    git submodule update
    cd ./scripts
    sudo python get-pip.py
    sudo python -m pip install GitPython --upgrade
    sudo python -m pip install intelhex --allow-external intelhex --allow-unverified intelhex
    cd ..
    ```

    * For Debian / Ubuntu on 64bits/amd64 system see https://wiki.debian.org/Multiarch/HOWTO in order to enable multi architecture for i386 support.
    * When multiarch is enabled you shall also install libc6-i686:i386 (Debian) or libc6:i386 (Ubuntu)

    ```
    Note: 
    For get-pip.py if you need a proxy for internet access set following variables before to launch
    python get-pip.py:
    export http_proxy=http://proxy.myproxy.com
    export https_proxy=https://proxy.myproxy.com
    sudo -E python get-pip.py
    ```

## 4) Start STM32CubeIDE v1.4 and Import project

### 4-1) Start STM32CubeIDE v1.4
  ![Start STM32CubeIDE](Start_STM32CubeIDE.jpg)


### 4-2) Import the project
* Select menu `File -> Import...`
  * Select `General -> Existing Projects into Workspace`
  * Click on `Next`
  ![Import ExistingProjects](Import_ExistingProjects.jpg)

  * Click on `Deselet All`
  * Select only `hydrafw_hydranfc_shield_v2` project
  * Click on `Finish`
  ![Import Project hydrafw_hydranfc_shield_v2](Import_Project_hydrafw_hydranfc_shield_v2.jpg)

## 5) Clean the project
  * Select `hydrafw_hydranfc_shield_v2` project (click on project with right mouse button)
    * A contextual menu appears, select `Clean Project`
    ![Clean Project Contextual Menu](Clean_Project_ContextualMenu.jpg)

    * Clean shall display in Console `Build Finished. 0 errors, 0 warnings.`
    ![Clean Project OK](Clean_Project_OK.jpg)

## 6) Build the project
  * Select `hydrafw_hydranfc_shield_v2` project (click on project with right mouse button)
    * A contextual menu appears, select `Build Project`
    * Build shall display in Console `Build Finished. 0 errors`
    ![Build Project OK](Build_Project_OK.jpg)

## 7) Flash & Debug the project
  * Select `hydrafw_hydranfc_shield_v2` project (click on project with right mouse button)
    * A contextual menu appears, select `Debug As -> Debug Configurations...`
    ![Debug As Debug Configurations Contextual Menu](Debug_As_Debug_Configurations_ContextualMenu.jpg)
    * Debug Configuration view appears, double click on `STM32 Cortex-M C/C++ Application`
        * The entry `hydrafw_hydranfc_shield_v2 Debug` is automatically created
        ![Debug hydrafw_hydranfc_shield_v2 entry](Debug_hydrafw_hydranfc_shield_v2_entry.jpg)
  * Select `Debugger` Tab and configure it like in picture
    * When all is configured click on `Debug` button
        ![Debug hydrafw_hydranfc_shield_v2 Debugger](Debug_hydrafw_hydranfc_shield_v2_Debugger.jpg)
  * Debug session is started and program is stopped in start of main() code  (you can click on `Resume (F8)` to resume execution of code)
        ![Debug hydrafw_hydranfc_shield_v2 start session](Debug_hydrafw_hydranfc_shield_v2.jpg)

## 8) Advanced debugging with SWO and STM32CubeIDE Serial Wire Viewer(SWV)
  * Select menu `Window -> Show View -> SVW` to add all different Serial Wire Viewer features
    ![Debug Advanced SWO Serial_Wire_Viewer menu](Debug_Advanced_SWO_Serial_Wire_Viewer_Menu.jpg)
    * Add `SWV TraceLog`, `SWV ITM Data Console` and `SWV Data Trace Timeline Graph`
    * Then select `SWV TraceLog` and click on `Configure trace` icon to configure SWV
      ![Debug Advanced SWO Serial_Wire_Viewer config](Debug_Advanced_SWO_Serial_Wire_Viewer_Config.jpg)
    * Interesting things to configure are mainly to enable `Timestamps` and `ITM Sitmulus Ports 0` (for SWO/SWV ITM Data Console especially for debug trace and crash/exception details)
      ![Debug Advanced SWO Serial_Wire_Viewer configure ITM](Debug_Advanced_SWO_Serial_Wire_Viewer_configure_ITM.jpg)
    * Then click on `OK` button
    * Last step is to start the Trace(using Serial Wire Viewer settings) by clicking on `Start Trace` button and finally click on `Resume (F8)` button to see the trace and data in live
  ![Debug Advanced SWO Serial_Wire_Viewer Start Trace / Resume execution](Debug_Advanced_SWO_Serial_Wire_Viewer_start_trace_resume.jpg)

We can see in real-time the different trace and console data during execution of code
  ![Debug Advanced SWO Serial_Wire_Viewer Trace Console](Debug_Advanced_SWO_Serial_Wire_Viewer_ITM_traces_console.jpg)

