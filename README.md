## Author: Joseph Phelps

## Structure:

## Setup:

### Create envrionment: 
conda env create -f environment.yml
conda activate phd_venv

### Register Jupyter kernel:
Python: python -m ipykernel install --user --name phd-venv --display-name "Python (phd-venv)"

R: IRkernel::installspec(name="r-phd-venv", displayname="R (phd-venv)")

## Mediaflux

Docs: https://rcs-knowledge-hub.atlassian.net/wiki/spaces/KB/pages/5474270/Unimelb+command-line+clients

Mediaflux main project path: /projects/proj-6600_phelps_data-1128.4.1369

Mediaflux transfer process:

  - From working folder: sftp -P 22 -o User=student:phelps mediaflux.researchsoftware.unimelb.edu.au
  - Enter mediaflux password
  - OR
  - sftp -P 22 -o User=token:{TOKEN} mediaflux.researchsoftware.unimelb.edu.au
  - cd Volumes/proj-6600_phelps_data-1128.4.1369/destination_folder
  - Upload to mf: put (-r) /path/to/file(folder)
  - Download from mf: get (-r) /path/in/mediaflux/file(folder) /path/to/dest

## DATA

