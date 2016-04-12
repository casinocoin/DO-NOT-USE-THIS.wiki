To be able to build the windows wallet you need to setup and configure a C++ development environment first. The wallet is developed with Qt and uses the MinGW compiler on windows.

## Install MSYS2
The following description comes from https://wiki.qt.io/MSYS2:  
1. download and install msys2 from: https://msys2.github.io/  
2. execute commands to install the necesarry packages:  
```
pacman -Sy
pacman --needed -S bash pacman pacman-mirrors msys2-runtime
```
[exit] -> Close the msys2 terminal window instead of using the exit command  
`pacman -Su`  
[exit] -> Close the msys2 terminal window instead of using the exit command
```
pacman -S base-devel git mercurial cvs wget p7zip
pacman -S perl ruby python2 mingw-w64-i686-toolchain mingw-w64-x86_64-toolchain
```

## Install Qt 5 32 and 64 bit versions
`pacman -S mingw-w64-i686-qt-creator mingw-w64-x86_64-qt-creator`  

Change the minimum windows version from XP to Vista or higher else Boost 1.60 will not compile  
edit: C:\msys64\mingw32\i686-w64-mingw32\include\_mingw.h
```
	change:
		#define _WIN32_WINNT 0x502
	to:
		#define _WIN32_WINNT 0x600
```

Create a symbolic link for icudt56.dll because it is needed by windeployqt
```
ln -s /mingw32/bin/libicudt56.dll /mingw32/bin/icudt56.dll
```
## Dependencies  
Start MSYS32 shell  
```
mkdir /usr/src/deps32
cd /usr/src/deps32
```
### OpenSSL
```
wget https://www.openssl.org/source/openssl-1.0.2g.tar.gz
tar xvfz openssl-1.0.2g.tar.gz
cd openssl-1.0.2g
./Configure no-zlib no-dso no-krb5 no-camellia no-capieng no-cast no-dtls1 no-gost no-gmp no-heartbeats no-idea no-jpake no-md2 no-mdc2 no-rc5 no-rdrand no-rfc3779 no-rsax no-sctp no-seed no-whirlpool mingw
make depend
make
cd ..
```
### Berkeley DB
```
wget http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar xvfz db-4.8.30.NC.tar.gz
cd db-4.8.30.NC/build_unix 
../dist/configure --enable-mingw --enable-cxx --disable-shared --disable-replication
make
cd ..
```
### Boost
```
wget -O boost_1_60_0.7z http://downloads.sourceforge.net/project/boost/boost/1.60.0/boost_1_60_0.7z?r=&ts=1460357067&use_mirror=liquidtelecom
7z x boost_1_60_0.7z
```
(From windows CMD shell)
```
cd \msys64\home\[username]\deps32\boost_1_60_0\tools\build\src\engine
PATH=c:\msys64\mingw32\bin;%PATH%
.\build.bat gcc
copy bin.ntx86\*.exe ..\..\..\..
```
(From MSYS32 shell)  
```
cd boost_1_60_0
vim project-config.jam
	import option ;  
	using gcc ;  
	option.set keep-going : false ;  
./b2 --layout=tagged --build-type=minimal variant=release link=shared define=BOOST_USE_WINAPI_VERSION=0x0600 --with-chrono --with-date_time --with-filesystem --with-program_options --with-serialization --with-system --with-thread
cd ..
``` 
### MiniUPNP
```
wget -O miniupnpc-1.9.tar.gz http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.tar.gz
tar xvfz miniupnpc-1.9.tar.gz
cd miniupnpc-1.9
vim Makefile.mingw
	change: wingenminiupnpcstrings $< $@  
	to: ./wingenminiupnpcstrings.exe $< $@  
make -f Makefile.mingw
mkdir -p include/miniupnpc
cp *.h include/miniupnpc
cd ..
```

### QREncode
```
wget http://fukuchi.org/works/qrencode/qrencode-3.4.4.tar.gz
tar xvzf qrencode-3.4.4.tar.gz
cd qrencode-3.4.4
./configure --enable-static --enable-shared --without-tools
make  
cd ..
```
### Build Binaries
```
cd $HOME
git clone https://github.com/casinocoin/casinocoin.git
cd casinocoin
qmake casinocoin-qt-windows.pro -r -spec win32-g++ "CONFIG+=release" USE_UPNP=0 USE_QRCODE=1 USE_IPV6=1
make clean
cd src/leveldb
make TARGET_OS=OS_WINDOWS_CROSSCOMPILE clean
make TARGET_OS=OS_WINDOWS_CROSSCOMPILE libleveldb.a libmemenv.a
cd ../..
make release
```

### Create deployment
```
cd release
rm qrc_bitcoin.cpp
windeployqt casinocoin-qt.exe
cp /usr/src/deps32/boost_1_60_0/stage/lib/libboost*.dll .
cp /mingw32/bin/libpcre16-0.dll /mingw32/bin/zlib1.dll /mingw32/bin/libharfbuzz-0.dll /mingw32/bin/libpng16-16.dll /mingw32/bin/libicudt56.dll /mingw32/bin/libfreetype-6.dll .
cp /mingw32/bin/libglib-2.0-0.dll /mingw32/bin/libbz2-1.dll /mingw32/bin/libintl-8.dll /mingw32/bin/libpcre-1.dll /mingw32/bin/libiconv-2.dll .
```