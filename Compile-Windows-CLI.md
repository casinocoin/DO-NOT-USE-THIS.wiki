## Dependencies
Install the windows development environment and compile the dependencies as indicated in 'Setup CSC Windows Development Environment'  
Start MSYS32 shell  

### Build Static boost libraries
```
cd /usr/src/deps32/boost_1_60_0
./b2 --layout=tagged --build-type=minimal variant=release link=static define=BOOST_USE_WINAPI_VERSION=0x0600 --with-chrono --with-date_time --with-filesystem --with-program_options --with-serialization --with-system --with-thread
```

### Build Binary
```
cd $HOME
git clone https://github.com/casinocoin/casinocoin.git
cd casinocoin/src/leveldb
make TARGET_OS=OS_WINDOWS_CROSSCOMPILE clean
make TARGET_OS=OS_WINDOWS_CROSSCOMPILE libleveldb.a libmemenv.a
cd ..
make -f makefile.mingw
strip casinocoind.exe
```