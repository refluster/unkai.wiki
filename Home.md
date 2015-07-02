## Unkai lib

Unkai lib is the software for Unkai prototype. Unkai lib consists of server software and web application. Server software is designed for raspberry pi stored in Unkai. It responsibles for supplying ideal conditions for plants by learning the status and supplying necessities. Web application helps you to get status from Unkai and control it by PC or mobile.

## Installing

Get a raspberry pi, install Linux and set up network connection.

Connect to raspberry pi via SSH, install the following software with package manager.

    base-devel / sudo / git / opencv / v4l-utils / nodejs

Install nodejs modules with global mode (with -g option).

```bash
npm install express -g
npm install ejs -g
npm install socket.io -g
npm install date-utils -gbase-devel
```

Install wiringPi library.

```bash
git clone git://git.drogon.net/wiringPi
cd wiringPi
./build
```

Build Unkai lib.

```bash
git clone https://github.com/refluster/unkai
cd unkai
make
```

## Using

Run the server software.

```bash
cd nodejs/001.ejs/
sh start-server.sh
```

Connect to the server from PC or mobile.

    URL: http://[RPi's ip address]:3000/