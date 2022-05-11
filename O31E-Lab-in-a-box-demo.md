
## Infra for Dashboard ( Setting up Lighthouse)

This environment used to set up dashboard to preview the vulnerability assessment report as well as the patches available. 

### Dashboard Infra composition:

1. Substrate 

Single VM (OAH-BES-VM)

2. Ansible Roles: 

ansible role for Hygieia

ansible role for chrome

3. Environments: 

bes_O31E_lab_dashboard_ce

4. Playbook 

### TO DO List

* Confirmation and creation of substrate
* Identification of s/w to be bundled into the Dashboard environment
* Creation of ansible roles for the s/w to be installed in the Dashboard environment
* Identification of playbooks
* Creation of playbooks

## Infra for setting up Red teaming & Blue teaming

This environment used for installing tools necessary for red teaming and blue teaming activities.

### Red teaming & Blue teaming infra composition

1. Substrate 

Multiple VM (OAH-BES-VM)

2. Ansible Roles: 

ansible role for SonarQube

ansible role for chrome

3. Environments: 

bes_O31E_lab_secTest_ce

4. Playbook 

### TO DO List

* Confirmation and creation of substrate
* Identification of s/w to be bundled into the Dashboard environment
* Creation of ansible roles for the s/w to be installed in the Red teaming environment and Blue teaming environment
* Identification of playbooks
* Creation of playbooks


## Infra for open source Repo Scan 

Environment designed to install tools for performing repository scan and fuzzing.

### Open Source Repo Scan Infra composition:

1. Substrate 

Single VM (OAH-BES-VM)

2. Ansible Roles: 

ansible role for OSS-Fuzz

3. Environments: 

bes_O31E_lab_assessment_ce

4. Playbook 

### TO DO List

* Confirmation and creation of substrate
* Identification of s/w to be bundled into the Dashboard environment
* Creation of ansible roles for the s/w to be installed in the Red teaming environment and Blue teaming environment
* Identification of playbooks
* Creation of playbooks


## Infra for Reporting & Patches

Environment for automated preparation of Reports and publishing Patches to the dashboard

### Infra composition for Reporting & Patches :

1. Substrate 

Single VM (OAH-BES-VM)

2. Ansible Roles: 

TBD

3. Environments: 

bes_O31E_lab_report_ce

4. Playbook 

### TO DO List

* Identify the necessary playbooks
