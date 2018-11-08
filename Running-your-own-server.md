Hermes is programmed using **node.js** and uses **Redis** as a database, so you need to have both of those installed before running your server. Furthermore, you should also install **git** to clone the source from this repo.

## INSTALLING DEPENDENCIES

## Windows
### Node.js
Download node [from the official website](https://nodejs.org) and install it. The version we have used is 10.x LTS, so it is recommended you use this version. 

### Redis
There is no official build of Redis for Windows, but there are some unofficial ports for Windows. Therefore, Windows should be used mainly for testing and not for running the actual server. You can find the port [here](https://github.com/MicrosoftArchive/redis/releases).

### Git
You can download Git For Windows from [here](https://git-scm.com/download/win).

## Linux (Debian / Ubuntu)
### Node.js
Open a terminal and paste in / type the following commands:
```bash
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt update && sudo apt upgrade
sudo apt install -y build-essential nodejs 
```

### Redis
Installing Redis is very similar than installing Node. Paste this command into a terminal:
```bash
sudo apt install -y redis-server
```

### Git
You probably already know how to do this by now:
```bash
sudo apt install -y git
```

***

These commands can also be executed at the same time:
```bash
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt update && sudo apt upgrade
sudo apt install -y build-essential nodejs redis-server git
```

## INSTALLING HERMES

First of all, clone the source to your device. To do this, open a terminal to the folder where you want to download it and paste in these commands:
```
git clone https://github.com/HermesMessenger/Hermes.git
cd Hermes
```
Then, before running the server, you have to initialize it by installing the modules needed for the server. Run these commands:
```
npm install
npm start
```

Open http://localhost:8080 in a browser. You should have your own Hermes server running locally. 