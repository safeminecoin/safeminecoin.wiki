This document can help you to use Safeminecoin
### Build Node ([Doc](https://github.com/safeminecoin/safeminecoin/tree/master/doc))
  * [Mac OS X Build Instructions](https://github.com/safeminecoin/safeminecoin/blob/master/doc/build-osx.md)
  * [Unix / Linux Build Instructions](https://github.com/safeminecoin/safeminecoin/blob/master/doc/build-unix.md)
  * [Windows Build Instructions](https://github.com/safeminecoin/safeminecoin/blob/master/doc/build-windows.md)
### Step by step SafeMineCoin Mining : 
1. Download Wallet on https://www.safeminecoin.org
2. Install SafeMineCoin-Qt
3. sync to the network (or waiting for automatic sync)
4. Get your Address ( click on File --> Receiving Addresses
4. Download your miner on (ex : https://luckydogpool.com/site/miners)
5. Setting your miner
6. Started mining

### Step by step SafeMineCoin Staking :
1. Download Wallet on https://www.safeminecoin.org
2. Install SafeMineCoin-Qt
3. sync to the network (or waiting for automatic sync)
4. Encrypt your wallet (click Settings --> Encrypt Wallet) keep it in a safe place
5. Get your Address ( click on File --> Receiving Addresses
6. Staking Started (click Settings --> Unlock Wallet)
7. Your wallet must remain open to receive the prize. 1 Block = 20 SMCN

### Ubuntu 18.04

cd ~

sudo -i

sudo apt-get update && sudo apt-get upgrade -y 

libboost-all-dev libboost-program-options-dev libminiupnpc-dev libzmq3-dev libprotobuf-dev protobuf-compiler unzip software-properties-common cmake -y

sudo apt-get install libminiupnpc-dev -y

sudo apt-get install libzmq3-dev -y

sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler -y

sudo apt-get install libqrencode-dev -y 

sudo add-apt-repository ppa:bitcoin/bitcoin #enter 

sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev -y

swapoff -a
fallocate -l 4G /swapfile  
chown root:root /swapfile  
chmod 0600 /swapfile  
sudo bash -c "echo 'vm.swappiness = 10' >> /etc/sysctl.conf"  
mkswap /swapfile  
swapon /swapfile    
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -m 
df -h
sudo reboot

git clone https://github.com/safeminecoin/safeminecoin.git

./contrib/install_db4.sh 'pwd'

./autogen.sh

export BDB_PREFIX='/db4'

./configure BDB_LIBS="-L${BDB_PREFIX}/lib -ldb_cxx-4.8" BDB_CFLAGS="-I${BDB_PREFIX}/include"

make

sudo make install


* use file on contrib folder. install.db4.sh in [here](https://github.com/safeminecoin/safeminecoin/blob/master/contrib/install_db4.sh)
