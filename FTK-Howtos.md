=========FtkConfig 
Introduction
The config options in FTK

Config options:
statusbar enable=?
control if enable statusbar.
cursor enable=?
control if enale cursor.
theme name=?
set the name of theme.
data_dir value=?
set the data directory.
test_data_dir value=?
set the test data directory.
Load Order
Initialize with default values.
Load FTK_CNF
Load ftk.cnf in current working directory.
Example:
<statusbar enable="1">
</statusbar>
<cursor enable="0">
</cursor>
<theme name="default">
</theme>
<data_dir value="./data">
</data_dir>
<test_data_dir value="./testdata">
</test_data_dir>

==========FTK交叉编译/运行的步骤 
Introduction
FTK交叉编译/运行的步骤

Details
假设FTK所在目录为 ~/work/ftk/
1. 将~/work/ftk/tools/cross-build目录中cross.mk env.sh makedist.sh几个文件拷贝到ftk的上级目录（即~/work/）下
2. 编辑env.sh 内的编译器名和编译器所在目录
3. source env.sh 此步将设置环境变量
4. make -f cross.mk
5. 编译开始将会自动下载相应的包并自动解开编译----请保持网络连接或者请在ftk同级目录下手工创建
 packages目录(即~/work/packages)并按cross.mk内指定的包下载相应的包到packages目录下
6. 编译完成后，在~/work/下运行./makedist.sh生成发布包ftk-dist.tar.gz。
7.把ftk-dist.tar.gz解压到目标板的根目录下，然后运行/opt/ftk-arm/bin/desktop。(arm换成实际的ARCH)
注：

 1.请在确保编译的用户可以读写/opt目录。
 2.如果有的软件包链接失效了，请手工下载到packages目录下，或者修改cross.mk
 
 
 =========BuildFtkUnderUbuntu  
Build FTK under ubuntu 10.04

Introduction
Build FTK under ubuntu 10.04

Details

apt-get install automake
apt-get install autoconf
apt-get install libtool
apt-get install libpng-dev
apt-get install libjpeg-dev
apt-get install libx11-dev
apt-get install libXext-dev
apt-get install gtk-doc-tools
if you got a problem like this:"warning: macro `AM_GLIB_GNU_GETTEXT' not found in library"

please :# apt-get install libglib2.0-dev
but you should do "make distclean; ./autogen.sh" before you do "./configure..." again

==========BuildingAndroidPort  
How to build the android port with android ndk and sdk.

Introduction

How to build the android port with android ndk and sdk.

Details
Build instructions:

1.download android sdk, ndk and eclipse, and then install them.

2.cd to the root directory of android ndk, and then run "./ndk-build -C FTK_ROOT/src/compiler/android".

3.using eclipse to open the android project of ftk.(FTK_ROOT/src/compiler/android)

NOTE: FTK_ROOT is the root directory of ftk source codes.


==============BuildFromSvn  
How to build ftk from svn source code? 

Introduction
How to build ftk from svn source code?

Details
download:

 svn checkout http://ftk.googlecode.com/svn/trunk/ ftk-read-only
 
configure:
 cd ftk-read-only
 ./autogen.sh
 ./configure --with-backend=linux-x11:320x480
 
build:
 make && make install
 
run:
 desktop
 
更多编译选项和运行参数，请参考doc下的文档。

===========BuildFTKonWindows  
How to build FTK on Windows 

Introduction

How to build FTK on Windows

Details
It is easy to build FTK on windows:

Use Visual C++ 2008 (Express Edition) open ftk\src\compiler\vs2008\ftk\ftk.sln
Build All

============= BuildRTTandFTK  

Howto Compile RT-Thread && FTK for QEMU/mini2440

1.Get RT-Thread && FTK source code

Get RT-Thread source code from SVN server
Get FTK source code
Make sure you have read readme.txtand get FTK source code
2. Install scons build system

Make sure you have installed python 2.5.x and scons 1.x or 2.x, belowing is the download URL of the software for windows users:
http://www.rt-thread.org/download/python-2.5.2.msi
http://www.rt-thread.org/download/scons-2.0.1.win32.exe
3. Install compiler

You can choose to GNU GCC or armcc as compiler.
If using gcc compiler, CodeSourcery ARM EABI toolchai n is one of the choice.
4. Edit "bsp\mini2440\rtconfig.py" to configure devlopement environment

set EXEC_PATH to your toolchains' install path, for example, my EXEC_PATH = E:/Program Files/CodeSourcery/Sourcery G++ Lite/bin
      CROSS_TOOL      = 'gcc'

      if  CROSS_TOOL == 'gcc':
              PLATFORM        = 'gcc'
              EXEC_PATH       = 'E:/Program Files/CodeSourcery/Sourcery G++ Lite/bin'
5. Edit "bsp\mini2440\rtconfig.h" to configure building components

Open Macro
    #define RT_USING_NEWLIB
    #define RT_USING_PTHREADS
    #define RT_USING_DFS_DEVFS
    #define RT_USING_FTK
    #define DFS_USING_WORKDIR
Close Macro
    /* #define RT_USING_RTGUI */
6. Compile RT-Thread && FTK

open command line console, suppose your source is under d:\rt-thread, and install Python 2.5 in C:\Python25:
      cd rt-thread\bsp\mini2440
      set PATH=C:\python25\scripts;%PATH%
      scons
rtthread-mini2440.axf and rtthread-mini2440.bin would be created in "bsp/mini2440" direcotry when compiling successfully
7. Run in QEMU/mini2440 emulator

make sure rtthread-mini2440.axf have been created in "bsp/mini2440" direcotry
unzip SDCARD.z i p file which located in "tools" directory to current directory
run run-mini2440-sdcard.bat and RT-Thread && FTK would be run

============= HowToChangeTheLogLevel  
How to change the log level without modify code

Introduction
How to change the log level without modify code.

Details
The are two ways to change log level

Command line: --log-level=V|D|I|W|E
Config: log-level=V|D|I|W|E
V show all message >= FTK_LOG_V
D show all message >= FTK_LOG_D
I show all message >= FTK_LOG_I
W show all message >= FTK_LOG_W
E show all message >= FTK_LOG_E

======= BuildFtkUnderFedora  
Build Ftk Under Fedora 

Introduction
How to Build Ftk Under Fedora12

Should install these Packages :

automake autoconf sysconftool libtool libjpeg-devel libpng-devel libX11-devel libXext-devel gtk-doc
Use the following command to install these packages:
'sudo yum install automake autoconf sysconftool libtool libjpeg-devel libpng-devel libX11-devel libXext-devel gtk-doc '
If you got a error like this: configure.in:197: warning: macro `AM_GLIB_GNU_GETTEXT' not found in library please yum install glib2-devel.i686
