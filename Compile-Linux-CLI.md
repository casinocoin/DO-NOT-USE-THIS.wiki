## Configure Ubuntu 14  
```
sudo apt-get install build-essential p7zip-full git
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-5 g++-5
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5
mkdir $HOME/deps
cd deps
```
## Configure Ubuntu 16  
```
sudo apt-get install build-essential p7zip-full git
sudo apt-get install software-properties-common
mkdir $HOME/deps
cd deps
```
## Dependencies  
### OpenSSL
```
wget https://www.openssl.org/source/openssl-1.0.2g.tar.gz
tar xvfz openssl-1.0.2g.tar.gz
cd openssl-1.0.2g
./Configure no-zlib no-dso no-krb5 no-camellia no-capieng no-cast no-dtls1 no-gost no-gmp no-heartbeats no-idea no-jpake no-md2 no-mdc2 no-rc5 no-rdrand no-rfc3779 no-rsax no-sctp no-seed no-whirlpool linux-x86_64
make depend
make
cd ..
```
### Berkeley DB
```
wget http://download.oracle.com/berkeley-db/db-5.1.29.NC.tar.gz
tar xvfz db-5.1.29.NC.tar.gz
cd db-5.1.29.NC/build_unix 
../dist/configure --enable-cxx --disable-shared --disable-replication --disable-atomicsupport
make
cd ../..
```
### Boost
```
wget -O boost_1_60_0.7z http://downloads.sourceforge.net/project/boost/boost/1.60.0/boost_1_60_0.7z?r=&ts=1460357067&use_mirror=liquidtelecom
7z x boost_1_60_0.7z
cd boost_1_60_0
./bootstrap.sh
./b2 --layout=tagged --build-type=minimal variant=release link=static --with-chrono --with-date_time --with-filesystem --with-program_options --with-serialization --with-system --with-thread
cd ..
``` 
### MiniUPNP
```
wget -O miniupnpc-1.9.tar.gz http://miniupnp.free.fr/files/download.php?file=miniupnpc-1.9.tar.gz
tar xvfz miniupnpc-1.9.tar.gz
cd miniupnpc-1.9
make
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
### Build Binary
```
cd $HOME
git clone https://github.com/casinocoin/casinocoin.git
cd casinocoin/src/leveldb
make libleveldb.a libmemenv.a
cd ..
export DEPS_PATH=/home/ubuntu/deps (change this to your own used deps folder path)
export BOOST_LIB_SUFFIX=-mt
make -f makefile.unix
strip casinocoind