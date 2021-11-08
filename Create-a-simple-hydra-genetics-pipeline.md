# Initial setup

## Setup libraries
Start with installing hydra-gentics tools, which will be used to create a project according to our best practices.
```bash
# Setup virtualenv
virtualenv -p python3.9 venv
source venv/bin/active
pip install hydra-genetics
```
## Create project
```bash
" hydra-genetics create-module
# -n Pipeline name 
# -d Pipeline description 
# -a Author name 
# -e e-mail 
# -g git user
hydra-genetics create-module -n simple_pipeline \
    -d 'My simple pipeline description' \
    -a 'Patrik Smed' \
    -e 'patrik.smeds@mail.se' \
    -g Smeds
```
This will create a new project called simple_pipeline with the following folder structure


