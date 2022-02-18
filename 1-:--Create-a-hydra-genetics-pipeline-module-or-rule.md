# Initial setup

## Setup libraries
Start with installing hydra-gentics tools, which will be used to create a module/pipeline according to our best practices.
```bash
# Setup virtualenv
virtualenv -p python3.9 venv
source venv/bin/activate
pip install hydra-genetics
```
## Add a module or pipeline to hydra-genetics
```bash
# -n Pipeline / module name 
# -d Pipeline / module description 
# -a Author name 
# -e e-mail 
# -g git user
hydra-genetics create-module -n simple_pipeline \
    -d 'My simple pipeline description' \
    -a 'Patrik Smed' \
    -e 'patrik.smeds@mail.se' \
    -g Smeds
```
This will create a new module called simple_pipeline with the following folder structure
```bash
├── .github # github specific configuration, as workflows, CODEOWNERS, Templates
├── .gitignore
├── README.md
├── LICENSE.md
├── .tests
│   ├── integration
│   └── unit
├── images # store images that visualize the module / pipeline
│   └── rulegraph.svg
├── workflow
│   ├── rules 
|   │   ├── common.smk
│   ├── envs
|   │   ├── dummy.yaml
│   ├── scripts
|   │   ├── dummy.py
|   │   └── test_dummy.py
│   ├── notebooks
│   ├── schemas
|   │   └── config.schema.yaml
|   │   └── resources.schema.yaml
|   │   └── samples.schema.yaml
|   │   └── units.schema.yaml
|   └── Snakefile
├── config
│   ├── config.yaml
│   └── samples.tsv
│   └── resources.tsv
│   └── units.tsv
```
### workflow
Snakefile is used for:
- importing rules and modules, and overriding input and output values for modules.
- create  "rule all"
#### rules
Folder that will store all rules belonging to workflow/module. First rule created is common.smk, the rule that will be used for code (more advanced functions than lambda functions) and import of libraries. It will import and validate all config files, i.e config.yaml, resources.yaml, samples.tsv and units.tsv
#### envs
All rules (except common.smk) need to have a corresponding conda environment. dummy.yaml can be renamed or removed, it's only created to provide an example.
#### scripts
All scripts, and hopefully included units tests, used by your project will be stored in this folder.
#### notebooks
Any Jupyter notebook will be stored in this folder
#### schemas
To make it easier for the user to setup config files, to know what can and what must be configured, schemas should be setup up for all config options. 
These schemas are used by common.smk to automatically validate input configuration files



## Add a rule to pipeline/module
```bash
# -n rule name
# -m module/pipeline name
# -a Author name 
# -o output dir, must be the folder that contains module/pipeline 
cd simple_pipeline
hydra-genetics create-rule -n bwa \
    -m simple_pipeline \
    -a "Patrik Smeds" \
    -e patrik.smeds@mail.se -o ../
```
This will:
- create a new smk file in simple_pipeline/workflow/rule/
- create a new conda environment file in simple_pipeline/workflow/envs/
- add a include statement in simple_pipeline/workflow/Snakefile
