# Installation instructions for B2SHARE development setup on RHEL 7

## Installing dependencies and setting up the system environment
1. Install Docker from RHEL7 Extras repo.
    ```console
    [root@server]# subscription-manager repos --enable=rhel-7-server-extras-rpms
    [root@server]# yum install docker
    ```
2. Install `docker-compose` from EPEL-7.
   ```console
   [root@server]# yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
   [root@server]# yum install docker-compose
   ```
   The installation of `docker-compose` will pull in Python 3 as part of its dependencies.
3. Install Python 3.5 from Red Hat Software Collections (Python >3.5 is unsupported at time of writing).
   ```console
   [root@server]# subscription-manager repos --enable=rhel-server-rhscl-7-rpms
   [root@server]# yum install rh-python35 rh-python35-python-devel rh-python35-python-pip
   ```
4. Install `pip` for Python 2.
    ```console
    [root@server]# yum install python2-pip
    ```
5. Install B2SHARE system dependencies.
   ```console
   [root@server]# yum groupinstall "Development Tools" 
   [root@server]# yum install redhat-rpm-config gcc libffi-devel python-devel openssl-devel libxml2 libxml2-devel libxslt libxslt-devel git postgresql-devel
   ```
6. Create a system user for B2SHARE.
    ```console
    [root@server]# useradd --system --user-group --create-home --shell /sbin/nologin b2share
    ```
7. Switch shell to the newly created system user.
   ```console
   [root@server]# su - b2share -s /bin/bash
   ```
8. Install `virtualenvwrapper` for Python 3.
    ```console
    [b2share@server]$ scl enable rh-python35 bash
    [b2share@server]$ pip3 install --user virtualenvwrapper
    ```
9.  Configure the system user's `~/.bashrc` and source it.
    ```console
    cat <<EOT >> ~/.bashrc
    export WORKON_HOME=$HOME/.virtualenv
    export PROJECT_HOME=$HOME/dev
    source scl_source enable rh-python35
    source `which virtualenvwrapper.sh`
    EOT
    source ~/.bashrc
    ```
10. Create a virtual environment for B2SHARE with `mkvirtualenv`.
    ```console
    [b2share@server]$ scl enable rh-python35 bash
    [b2share@server]$ mkvirtualenv b2share-dev --python=python3.5
    ```
    To activate the virtual environment later, use the `workon` command:
    ```console
    [b2share@server]$ workon b2share-dev
    ```

## Installing B2SHARE and supporting services

### Installation of the B2SHARE backend
11. Clone the B2SHARE repository from GitHub:
    ```console
    [b2share@server]$ git clone https://github.com/secureb2share/secureb2share-b2share ~/b2share
    ```
12. With the `b2share-dev` virtual environment active (see **step 10.**), install B2SHARE's requirements.
    ```console
    (b2share-dev) [b2share@server]$ pip install --upgrade pip
    (b2share-dev) [b2share@server]$ pip install -r ~/b2share/requirements.txt
    ```
13. With the `b2share-dev` virtual environment active (see **step 10.**), install B2SHARE in editable mode.
    ```console
    (b2share-dev) [b2share@server]$ pip install -e ~/b2share
    ```
14. With the `b2share-dev` virtual environment active (see **step 10.**), install B2SHARE demo records and communities.
    **Note:**
    - In order to create records in B2SHARE, there needs to be at least one community present.
      - The B2SHARE demo package includes some demo communities.
    - One can create communities from the B2SHARE CLI as well, but using the B2SHARE demo package is easier.
    ```console
    (b2share-dev) [b2share@server]$ pip install -e ~/b2share/demo
    ```

### Installation of the B2SHARE Web UI
15. Install `nvm` (**N**ode **v**ersion **m**anager), and use it to install latest NodeJS LTS release.
    ```console
    [b2share@server]$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
    [b2share@server]$ source ~/.bashrc
    [b2share@server]$ nvm install --lts
    [b2share@server]$ nvm use --lts
    ```
16. Install and build B2SHARE `public-license-selector`.
    ```console
    [b2share@server]$ git clone https://github.com/EUDAT-B2SHARE/public-license-selector.git ~/b2share/public-license-selector
    [b2share@server]$ npm --prefix ~/b2share/public-license-selector install ~/b2share/public-license-selector
    [b2share@server]$ cd ~/b2share/public-license-selector && npm run build
    [b2share@server]$ mkdir -p ~/b2share/webui/app/vendors && cp -v dist/license-selector.* ~/b2share/webui/app/vendors/
    ```

17. Install the B2SHARE Web UI.
    ```console
    [b2share@server]$ cd ~/b2share/webui && npm install --unsafe-perm
    ```

### Install and configure support services to run using Docker
18. Clone the Secure B2SHARE dockerize repository's dev branch.
    ```console
    [b2share@server]$ git clone --branch secure-b2share-dev https://github.com/secureb2share/dockerize ~/dockerize
    ```

### Create B2ACCESS credentials
24. You will need to set up two accounts, one for OAuth and one for the login user.  
    Use the B2ACCESS staging instance located at the following URL:  
        https://unity.eudat-aai.fz-juelich.de/home 
    1.  Create OAuth credentials.
        - Register a new account → OAuth 2.0 Client Registration Form
        - The username (email address) and password you register here will be the values to set for
          environment variables `B2ACCESS_CONSUMER_KEY` and `B2ACCESS_SECRET_KEY`, respectively.
    2. Create a staff user for login.
        - Register a new account -> EUDAT Staff
        - Create a username and password to use for logging into the B2SHARE instance through B2ACCESS.

### Set environment variables for configuring the B2SHARE software stack
Create an environment variables setup file with configuration bits to be sources when starting the containerized
support services and when starting the B2SHARE backend.

TODO