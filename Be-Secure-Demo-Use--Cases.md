## Demo On Setting up of a O31E lab in a Box a.k.a BeS Lab Box ( Community Edition)

### Infra for Dashboard (Setting up Lighthouse).
**Objective:** 

Set up a dashboard of the projects

**Assumption:** 
     
1. Dashboard is created using, third party open source application eg, DefectDojo and Hygieia. 
2. Json data is available in the private repository under Be-Secure.
3. Name of the environment is, besman-BeSLabBox-visualiazation 

**TODOS**

* Set up environment to bring up the application. 
* Configure application to visualize data
* Prepare json data necessary for visualization. 

### Infra for Red teaming & Blue teaming ( Pen testing/Security testing, Threat Modelling)

**Objective:** 

Set up BeSman environments for Red teaming and Blue teaming activities.

**Assumption:** 

1. Red Team:
* Environment will have tools for red teaming activities. 
* Environment will be used for identifying vulnerabilities and exploiting them.

2. Blue Team:
* Environment will have tools for blue teaming activities. 
* Environment will be used for remediating the vulnerabilities and patching it. 

3. A VM will be created for handling both red team and blue team applications. 
4. Ansible roles for this application will be installed along with the respective VMs.
5. VM will be installed using BeSman wrapper functions over OAH. 

**TODOS**

1. Develop environment for Red teaming
* Identify the tools necessary for red teaming.
* Develop ansible roles for corresponding tools. 

2. Develop environment for Blue teaming
* Identify the tools necessary for blue teaming.
* Develop ansible roles for corresponding tools. 

### Infra for open source Repo Scan (Github ) / periodic Assessments/Fuzzing/Sigstore etc.

> Infra for Reporting & Patches. (Automated preparation of Reports & publishing Patches )