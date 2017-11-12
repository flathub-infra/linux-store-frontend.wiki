# LinuxStore install instructions


## Introduction

LinuxStore has 4 components:
* **linux-store-frontend**:
    * web frontend developed in Angular 4. In summary is a bunch of html+javascript files served by nginx
    * Deployed as a NGINX docker container

* **linux-store-backend**:
    * backend server providing a simple REST api for the frontend (list of apps and info about them)
    * Developed in Java using the Spring Boot framework
    * Deployed as a docker container

* **PotsgreSQL database**:
    * Stores the information about apps, repos, ...
    * Deployed also as a docker container

* **appstream-extractor**:
    * Simple script that regulary downloads flathub's appstream data and extracts it to a local folder
    * The script is executed regulary with a cron task
    * linux-store-backend reads the extracted data regulary (some minutes after the cron task) and 
   adds the information to the database

## LinuxStore installation

Requirements:
- Ubuntu Linux 16.04 or any other distro with docker support
- Minimum requirements: 1GB RAM + 2 GB swap

Install steps for Ubuntu 16.04:

1. Install docker-ce and docker-compose following this links:
- https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/
- https://docs.docker.com/compose/install/#install-compose

2. Install flatpak and other requirements

    ```
    add-apt-repository ppa:alexlarsson/flatpak
    apt update
    apt install flatpak ostree tar unzip
    ```

3.  Add Flathub repo

    ```
    flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
    flatpak remote-ls flathub
    ```

4. Install appstream-extractor

    ```
    cd /usr/local/bin
    wget https://raw.githubusercontent.com/jgarciao/linux-store-backend/master/appstream-extractor/appstream-extractor.sh
    chmod u+x appstream-extractor.sh

    ./appstream-extractor.sh 
    This script requires to create this folder /var/lib/appstream-extractor
    Do you want to continue?
    1) Yes
    2) No
    #? 1
    ```

5. Run the extractor every 2 hours adding a task at root's cron:

    ```
    # Edit root's crontab
    crontab -e
    ```

    ```
    # Add this line to execute the script every 2 hours at XX:07
    07 */2 * * * /usr/local/bin/appstream-extractor.sh
    ```

6. Create linux-store-frontend required folders

    ```
    mkdir -p /var/www/main-store/apps
    mkdir -p /var/www/main-store/icons
    ```

