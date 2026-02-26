Production Habitica runs on Ubuntu Linux, so these instructions are for similar environments, i.e., Debian-based Linux distros. Running Habitica on other architectures, like Windows, may require additional setup not documented here.

## Initial Setup

1. Install system packages: `sudo apt install -y curl git libkrb5-dev make g++`
2. install libssl-1.1:
    * `wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb`
    * `sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb`
3. Install [Node Version Manager](https://github.com/nvm-sh/nvm?tab=readme-ov-file#install--update-script): `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash`
4. Restart your terminal session, then `nvm install 20`
5. Clone the Habitica repository and install dependencies: 
    * `git clone https://github.com/HabitRPG/habitica`
    * `cd habitica`
    * `npm i`
    * `cp config.json.example config.json`
6. Install [Docker Engine](https://docs.docker.com/engine/install/) if you don't already have it. 

## Starting the Server

There are two methods for running the three components of a Habitica install (database, server, and web client). The first runs everything in Docker, to get you running with a single command. The second runs only MongoDB in Docker, with the server and web client in NodeJS processes outside of Docker. This requires more command line juggling to get a session running, but gives you finer control over starting and stopping individual components if that's useful to your workflow.

**All-in-One Docker**: `npm run docker:aio`

**Separate Commands**

Each in its own terminal session, run the following:
1. `npm run docker:mongo:dev`
2. `npm run client:dev`
3. `npm run start`
    * If the process silently halts, throws `EPIPE` errors, etc., your system may not have sufficient RAM. [Check your swap file size and increase it](https://linuxhandbook.com/increase-swap-ubuntu/) to at least 4 GB.
    * You may additionally need to increase the file watchers limit: `echo fs.inotify.max_user_watches=524288 | sudo tee /etc/sysctl.d/50-max-user-watches.conf && sudo sysctl --system`

Visit http://localhost:5173 in your browser and get started by setting up a Habitica account on your local site!

Most code changes will result in the process automatically restarting, such that a browser refresh will show your work live. Some files in `website/common`, notably `website/common/locales`, may require you to halt and restart the Express server (the `npm start` session).