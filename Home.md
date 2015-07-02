# Unkai lib

Unkai lib is the software for Unkai prototype. Unkai lib consists of server software and web application. Server software is designed for raspberry pi stored in Unkai. It responsible for supplying ideal conditions for plants by learning the status and supplying necessities. Web application helps you to get status from Unkai and control it via server software.

# Installing

1. get a raspberry pi, install Linux and set up network connection.
2. install the following software with package manager
   base-devel / sudo / git / opencv / v4l-utils / nodejs
3. install nodejs modules with global mode (with -g option)
   `# npm install express -g`
   `# npm install ejs -g`
   `# npm install socket.io -g`
   `# npm install date-utils -gbase-devel`
4. install wiringPi library
   # git clone git://git.drogon.net/wiringPi
   # cd wiringPi
   # ./build
5. build Unkai lib
   # git clone https://github.com/refluster/unkai
   # cd unkai
   # make

# Using

1. run the server software
   # cd nodejs/001.ejs/
   # sh start-server.sh
2. connect to the server from PC or mobile
   URL: http://[ip address]:3000/