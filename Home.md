Welcome to the AndroidMining wiki!

-  This small project is to share how  i successfully started  mining XMR/RVN w$
- download termux on to your **android** phone from the google play store
- create a monero wallet. here is MyMonero [https://mymonero.com]. this app all$
- open the termux app
- **Install required packages**
- pkg install cmake git libuv1 openssl unstable-repo -y
- pkg install libmicrohttpd

- clone xmrig [XMRig](https://github.com/xmrig/xmrig) https://github.com/xmrig/$
- big thanks to @xmrig for their FOSS project.
- cd xmrig-6.14.0
-  mkdir build && cd build
- **prepare the project**
- cmake .. -DWITH_HWLOC=OFF -DCMAKE_BUILD_TYPE=Release -DARM_TARGET=8 -DWITH_OP$
- build the project make -j$(nproc)
