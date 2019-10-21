# Installation instructions for B2SHARE development setup on RHEL 7

## Installing dependencies and setting up the system environment
1. Install Docker from RHEL7 Extras repo, disable Red Hat's blocking of the docker.io repository, and enable the Docker daemon.
    ```console
    [root@server]# subscription-manager repos --enable=rhel-7-server-extras-rpms
    [root@server]# yum install docker && sed -i /BLOCK_REGISTRY/d /etc/sysconfig/docker && \
    systemctl enable --now docker
    ```
2. Install `docker-compose` from EPEL-7.
   ```console
   [root@server]# yum install \
   https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
   [root@server]# yum install docker-compose
   ```
   The installation of `docker-compose` will pull in Python 3 as part of its dependencies.
3. Install Python 3.5 from Red Hat Software Collections (Python >3.5 is unsupported at time of writing).
   ```console
   [root@server]# subscription-manager repos --enable=rhel-server-rhscl-7-rpms
   [root@server]# yum install rh-python35 rh-python35-python-devel \
   rh-python35-python-pip
   ```
4. Install `pip` for Python 2.
    ```console
    [root@server]# yum install python2-pip
    ```
5. Install B2SHARE system dependencies.
   ```console
   [root@server]# yum groupinstall "Development Tools" 
   [root@server]# yum install redhat-rpm-config gcc libffi-devel \
   python-devel openssl-devel libxml2 libxml2-devel libxslt \
   libxslt-devel git postgresql-devel
   ```
6. Create a system user for B2SHARE.
    ```console
    [root@server]# useradd --system --user-group \
    --create-home --shell /sbin/nologin b2share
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
    [b2share@server]$ git clone \
    https://github.com/secureb2share/secureb2share-b2share \
    ~/b2share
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
    [b2share@server]$ curl -o- \
    https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
    [b2share@server]$ source ~/.bashrc
    [b2share@server]$ nvm install --lts
    [b2share@server]$ nvm use --lts
    ```
16. Install and build B2SHARE `public-license-selector`.
    ```console
    [b2share@server]$ git clone \
    https://github.com/EUDAT-B2SHARE/public-license-selector.git \
    ~/b2share/public-license-selector
    [b2share@server]$ npm --prefix ~/b2share/public-license-selector \
    install ~/b2share/public-license-selector
    [b2share@server]$ cd ~/b2share/public-license-selector && npm run build
    [b2share@server]$ mkdir -p ~/b2share/webui/app/vendors && \
    cp -v dist/license-selector.* ~/b2share/webui/app/vendors/
    ```

17. Install the B2SHARE Web UI.
    ```console
    [b2share@server]$ cd ~/b2share/webui && npm install --unsafe-perm
    ```

### Install and configure support services to run using Docker
18. Clone the Secure B2SHARE dockerize repository's dev branch.
    ```console
    [b2share@server]$ git clone --branch secure-b2share-dev \
    https://github.com/secureb2share/dockerize ~/dockerize
    ```

### Create B2ACCESS credentials
19. You will need to set up two accounts, one for OAuth and one for the login user.  
    Use the B2ACCESS staging instance located at the following URL:  
        https://unity.eudat-aai.fz-juelich.de/home 
    1.  Create OAuth credentials.
        - Register a new account → OAuth 2.0 Client Registration Form
        - The username (email address) and password you register here will be the values to set for
          environment variables `B2ACCESS_CONSUMER_KEY` and `B2ACCESS_SECRET_KEY`, respectively.
        - "OAuth client return URL" should be set to the following:
          * `https://$YOUR_FQDN/api/oauth/authorized/b2access/` (replace `$YOUR_FQDN` with your domain name).
          * Alternatively also add an entry for `http://` (click the blue plus icon).
    2. Create a staff user for login.
        - Register a new account -> EUDAT Staff
        - Create a username and password to use for logging into the B2SHARE instance through B2ACCESS.

### Set environment variables for configuring the B2SHARE software stack
Create an environment variables setup file with configuration bits to be sources when starting the containerized
support services and when starting the B2SHARE backend.

20. Copy the following into `~/b2share_devenvrc` and adapt the values to fit your credentials and environment:
    ```bash
    export B2ACCESS_CONSUMER_KEY=b2access_username
    export B2ACCESS_SECRET_KEY=b2access_password
    # Key that is used for encrypting e.g. secure cookies.
    export B2SHARE_SECRET_KEY=1234567890zxcvbnm
    # This needs to be the domain where your B2SHARE deployment
    # can be accessed.
    export B2SHARE_JSONSCHEMAS_HOST=your_host_fqdn_or_ip
    # Point this to folder where you want / can store data from
    # support services.
    export B2SHARE_DATADIR=$HOME/b2share-data
    # Location of B2SHARE WebUI files.
    export B2SHARE_UI_PATH=$HOME/b2share/webui/app

    # Controls which B2ACCESS site to user. When '1' the development instance is used. (https://unity.eudat-aai.fz-juelich.de/)
    # Access UI of development instance at https://unity.eudat-aai.fz-juelich.de/home
    export USE_STAGING_B2ACCESS=1
    ## Configuration for support services
    export B2SHARE_RABBITMQ_USER=user
    export B2SHARE_RABBITMQ_PASS=pass

    export B2SHARE_POSTGRESQL_DBNAME=dbname
    export B2SHARE_POSTGRESQL_USER=user
    export B2SHARE_POSTGRESQL_PASSWORD=password

    export B2SHARE_PREFERRED_URL_SCHEME=http
    export B2SHARE_SQLALCHEMY_DATABASE_URI="postgresql+psycopg2://${B2SHARE_POSTGRESQL_USER}:${B2SHARE_POSTGRESQL_PASSWORD}@localhost:5432/${B2SHARE_POSTGRESQL_DBNAME}"
    export B2SHARE_CACHE_REDIS_HOST='redis'
    export B2SHARE_CACHE_REDIS_URL='redis://localhost:6379/0'
    export B2SHARE_ACCOUNTS_SESSION_REDIS_URL='redis://localhost:6379/1'
    export B2SHARE_BROKER_URL="amqp://${B2SHARE_RABBITMQ_USER}:${B2SHARE_RABBITMQ_PASS}@localhost:5672/"
    export B2SHARE_CELERY_BROKER_URL="amqp://${B2SHARE_RABBITMQ_USER}:${B2SHARE_RABBITMQ_PASS}@localhost:5672/"
    export B2SHARE_CELERY_RESULT_BACKEND='redis://localhost:6379/2'
    export B2SHARE_SEARCH_ELASTIC_HOSTS='localhost'

    export SECURE_B2SHARE_NGINX_CONFIG="$B2SHARE_DATADIR/nginx/config"
    export SECURE_B2SHARE_NGINX_CERT="$B2SHARE_DATADIR/nginx/cert"
    export SECURE_B2SHARE_NGINX_CERT_KEY="$B2SHARE_DATADIR/nginx/key"
    export SECURE_B2SHARE_NGINX_TRUSTED_CERT="$B2SHARE_DATADIR/nginx/trusted_cert"
    export SECURE_B2SHARE_NGINX_DHPARAM="$B2SHARE_DATADIR/nginx/dhparam"
    ```

21. Source the previously created environment variable file.
    ```console
    [b2share@server]$ source ~/b2share_devenvrc
    ```

22. Create the directory for nginx related files.
    ```console
    [b2share@server]$ mkdir $B2SHARE_DATADIR/nginx
    ```
    Copy your configuration file here.
    
    If you are going to use TLS for your installation:
    1. Also copy your certificate/key/trusted certificate to this location.
    2. Create Diffie-Hellman parameters in the following way:
        ```console
        [b2share@server]$ openssl dhparam -out $B2SHARE_DATADIR/nginx/dhparam 4096 
        ```

23. Become root, add firewall exceptions for nginx (since it's using the host network we don't get this automatically done by docker),
    and start the containers with docker-compose.
    ```console
    [root@server]# source /home/b2share/b2share_devenvrc
    [root@server]# firewall-cmd --zone=public --permanent --add-service=http
    [root@server]# firewall-cmd --zone=public --permanent --add-service=https
    [root@server]# firewall-cmd --reload
    [root@server]# cd /home/b2share/dockerize
    [root@server]# docker-compose -f /home/b2share/dockerize/docker-compose.yml up -d
    ```

24. Initialize B2SHARE's database.
    ```console
    [root@server]# su - b2share -s /bin/bash
    [b2share@server]$ workon b2share-dev
    (b2share-dev) [b2share@server]$ source b2share_devenvrc
    (b2share-dev) [b2share@server]$ b2share demo load_config
    (b2share-dev) [b2share@server]$ b2share db init
    (b2share-dev) [b2share@server]$ b2share upgrade run -v
    ```

25. Load B2SHARE demo data.
    ```console
    (b2share-dev) [b2share@server]$ b2share demo load_data
    ```

26. Start serving the B2SHARE backend.
    ```console
    (b2share-dev) [b2share@server]$ b2share run -h 127.0.0.1 -p 5000 --reload &
    (b2share-dev) [b2share@server]$ cd ~/b2share/webui && \
    node_modules/webpack/bin/webpack.js --config webpack.config.devel.js -dw
    ```
