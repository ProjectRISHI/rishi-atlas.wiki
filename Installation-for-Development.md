Installation instructions for Anaconda. Please create dev environment accordingly.

Environment
---
### 1. Set up Environment Variable for Anaconda
    
    $ cd /home/jsmith/anaconda3/envs/analytics
    $ mkdir -p ./etc/conda/activate.d
    $ mkdir -p ./etc/conda/deactivate.d
    $ touch ./etc/conda/activate.d/env_vars.sh
    $ touch ./etc/conda/deactivate.d/env_vars.sh

### 2. Edit `./etc/conda/activate.d/env_vars.sh`

    #!/bin/sh
    export MYSQL_HOST=""
    export MYSQL_USER=""
    export MYSQL_PASSWORD=""
    export MYSQL_DB=""
    export PASSWORD_AUTH=""
    export MYSQL_PORT=3306

### 3. Edit `./etc/conda/deactivate.d/env_vars.sh`
    
    #!/bin/sh
    unset HOST
    unset USER 
    unset PASSWORD 
    unset DB 
    unset PASSWORD_AUTH 
    unset PORT

Installation
---
### 1. Get It
    
    $ git clone https://github.com/ProjectRISHI/rishi-atlas.git

### 2. Run It

    $ python app.py

### 3. Review it

Visit `http://127.0.0.1:5000/` on your browser to see the functional webapp.
