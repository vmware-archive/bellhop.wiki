**# Welcome to the Bellhop wiki!**

One of the greatest barriers to adoption of NFV today is the ability to bring in the functionality of various Virtualized Network Functions (VNFs) in to the NFV architecture.  



# Pre-requisites:
  1.  System/VM with Ubuntu 16.04 
  2.  nodejs (4.8.7 – preferred) and npm (5.6.0 – preferred) are installed on the Ubuntu machine


# Bellhop VNF Onboarding Tool Installation Steps


## A. Download latest code base
1. On a Linux system make a directory
         e.g. mkdir bellhop
2. Navigate to that directory
3. Execute command ‘git init’
4. Execute command "git clone https://github.com/vmware/bellhop.git"
5. Change directory to "bellhop/" . Latest code should be available in "Gen\ 3"
6. Copy "Gen\ 3" contents to a directory where application will be deployed.

## B. Run “npm install” from “mwc-nfv-hackathon/wizard”
1. In case of problems you can try:

	  `nodejs node_modules/node-sass/scripts/install.js`

	  `npm rebuild node-sass`
2. In case , “npm install” fails with error

   “ npm ERR! No compatible version found: gulp@4.0.0-alpha.2 “

   Change gulp version in “mwc-nfv-hackathon/wizard/package.json” to 4.0.0

 
## C. Install Postgresql Database

1. sudo apt-get update
2. sudo apt-get install postgresql postgresql-contrib
	 
## D. Configure Database settings

1. Access a Postgres prompt

    $ sudo -u postgres psql postgres
               
2. Change Password for user "postgres"

          postgres=# \password

          Enter new password:

          Enter it again:

          postgres=#
                
## E. Configuration settings
   Update usere and password params in the “database.ini” file located at ‘mwc-nfv-hackathon/backend/
   database.ini file 
  
         [postgresql]
         host=localhost
         dbname=postgres
         user=
         password=
         [vnf_onboarding]
         dbname=vnf_onboarding_tool_db
         host=localhost
         user=
         password=
         [Details]
         table=vnf_onboarding_tool_users 
         [Email]
         enableSendEmail=
         mailfrom=
         EmailServer=
         username=
         password=
         port=
         
### E.1 Email Section param details
    1. enableSendEmail - set this param to 'True' to enable send email functionality. set this to 'False' to disable send 
       email functionality.          
    2. mailfrom - Value against this param will be a sender.
    3. EmailServer - IP address of the host where SMTP server is setup.
    4. username and password - authentication credentials of smtp server
    5. port - port no on which email server is running.(typically it is 587)

#### Note: 
     if “user” in [vnf_onboarding] section different than default postgres user then user needs to be created 
     manually.This new user should be granted 'CreateDB' privileges.

## F. Install Python requirements
    **Install requirements**
      pip install -r mwc-nfv-hackathon/req.txt
               

## G. Start Application 

1. chmod +x  "mwc-nfv-hackathon/run_wizard.sh"
2. sudo ./run_wizard.sh

## H. Start application through Linux service
### Steps to Load and Run VNFOnboarding Tool service
1. Open VnfOnboardingTool.service and verify WorkingDirectory path is not set and it should look like as below:
```
    [Service]
    WorkingDirectory=
```
2. Run the Create_VNFOnboardingService.sh script. It would load the run_wizard.sh and VnfOnboardingTool.service in appropriate directories and set the executable permissions.

3. Set the environment path variable with the directory path upto directory mwc-nfv-hackathon of the source code.
   e.g. If the source code directory structure is like 
       ` /home/vmware/Gen3/mwc-nfv-hackathon`
        Set the path as 
       ` PATH=$PATH:/home/vmware/Gen3`
           
4. Start the service with command 
   `systemctl start VnfOnboardingTool.service`

5. Enable the service at boot time with following command
   `systemctl enable VnfOnboardingTool.service`

6. You may check the service status with command 
   `systemctl status VnfOnboardingTool.service`

It would show the status as active (running) as below
e.g. 

```
 vmware@Ubuntu01:~/Gen3/mwc-nfv-hackathon/templates$ systemctl status VnfOnboardingTool.service
 VnfOnboardingTool.service - VNF Onboarding Tool
 Loaded: loaded (/etc/systemd/system/VnfOnboardingTool.service; enabled; vendor preset: enabled)
 **Active: active (running)** since Tue 2018-04-03 23:03:29 PDT; 3h 18min ago
 Main PID: 933 (run_wizard.sh)
 Tasks: 24
 Memory: 356.1M
 CPU: 20.494s
       …
 ```
***


   Alternative method to deploy the application that is useful for developers

## A. Start each component separately
### Backend 
	
	****Run backend service****
         cd mwc-nfv-hackathon/backend

         gunicorn -c python:gunicorn_config wsgi_gunicorn:vnf_onboarding_backend_app

	
### Frontend 

	`cd wizard`

	****Install requiremens****

	 You need to have npm and nodejs installed on your computer.

	****Install packages****

	  `npm install`

	  In case of problems you can try:

	  `nodejs node_modules/node-sass/scripts/install.js`

	  `npm rebuild node-sass`

	****Run the wizard****

	  `npm run serve`

	  Wizard is ready on `http://localhost:3000/`

# Configurations Instructions 

## Git Configuration Steps
Pre-requisites:
1.	To use the gitupload functionality ensure both mwc-nfv-hackathon/backend/git_config.sh and mwc-nfv-hackathon/backend/git_upload.sh files have executable permissions.
2.	Ensure the unzip is installed on the system
3.	Ensure the tool running on path does have any spaces in any of the directory names on that path.

4.	Configure the git as below:

        $ git config --global user.name "<user name>"

        $ git config --global user.email <user email id>
      

Update the config file - mwc-nfv-hackathon/backend/git_config.sh: 
1.	USER_NAME=user name to push the packages in git
2.	PASSWORD=git password of the user
3.	git_repository = repository name
4.	URL=  full https URL of repository 
5.	PUSH_URL = https://"$USER_NAME":"$PASSWORD"@github.com/\<git path\>

## Configuration steps for Flavors
For Cloudify the Flavor to be deployed  needs the Flavor ID in the generated blueprint. The existing Flavor ID
from production lab needs to be configured in the file - "/mwc-nfv-hackathon/wizards/src/app/config/flavors.json"
file. Manually change this file to include Flavor ID from lab and restart the application.

e.g.  {

  "dc1.1x2.20": "05a9e6d1-d29f-4e98-9eab-51c9a6beed44",

  "dc1.1x1.20": "8e6069a3-d8c6-4741-8e0d-6373b2ca38cc",

  "Custom ": "auto"

 }


# Tools Usage Instructions

## 1. Browser Support 
      a. Tools supports Google Chrome , Firefox and safari browsers and is tested on following versions.
         Crome Version 63.0.3239.132 (Official Build) (64-bit), version 66.0
         Firefox version 58.0.2 (64-bit),version 62.0
         Safari 12.0

      b. Connect to tool through browser using 
         http://<ip add of server where app is running>:<port>
         default port is 3000.
	
## 3. Listed below are the usage details regarding  each page
### A. Login Page
       Enter Username and Password in corresponding inputs and press "Login" Button if 
       user is already configured.
       To Register new user  press "Sign Up". 
       There is "Forget Password" link using which registered user can generate a new password
       in case he/she has forgotten the password.

### B. Sign Up Page
       This page has four text inputs

| Sr No | Input            | Type | Details               |
|-------|------------------|------|-----------------------|
| 1     | username         | Text | This has to be unique |
| 2     | emailaddress     | Text | This has to be unique |
| 3     | password         | Text | Text Input            |
| 4     | confirm password | Text | Should be same as 3   |

### C. Forget Password Page
On this page user needs to provide only one of the following inputs.

| Sr No | Input            | Type | Details               |
|-------|------------------|------|-----------------------|
| 1     | username         | Text | This has to be unique |
| 2     | emailaddress     | Text | This has to be unique |

#Note: Generated password will be mailed to the user. So having having a correctly configured SMTP server 
and email functionality working is important for 'Forget Password' feature.
In case if send email feature is disabled or email delivery fails, then tool will set the password to default
i.e. "password@123"


### D. VNF Definition Page

This page has six inputs. Inputs on these page are VNF parameters.

| Sr No | Input Name        | Input Type   | Details                                                                             |
|-------|-------------------|--------------|-------------------------------------------------------------------------------------|
| 1     | VIM Type          | Radio Button | Mandatory :VIM environment for which Blueprint will be generated. Default is vCloud Director |
| 2     | Orchestrator Type | Drop Down    | Mandatory :Orchestrator for the blueprint. For Ovf package, choose it as 'Ovf'                                           |
| 3     | VNF Type          | Drop Down    | Mandatory:Function of VNF                                                           |
| 4     | VNF Name          | Text Input   | VNF name should must be one word with no space or special characters. For Ovf, enter VApp name here.                                                               |
| 5     | VNF Description   | Text input   | Description of the VNF                                                              |
| 6     | Number Of VMs     | Text Input   | Number of VMs within a VNF.                               |
       
### E. Network Configurations Page

This page has details regarding networks VNF will be utilising. 
This page varies for each combination of VIM Type and Orchestrator. Details are given below.

#### 1. ( VCloud Director / OpenStack ) + OSM

| Sr No  | Input Name              | Input Type  |  Details                                |
|------- |------------------------ |-------------|-----------------------------------------|
| 1      | Management Network      |    Text     | Name of the Management Network for VNF  |
| 2      | Management Network Type |  Selection  | This is a selection box. ELAN or ELINE  |
| 3      | Additional Networks      |  Text       | No of additional networks this VNF will be using.  |
| 4      | Network Interface Name    |  Text       | Name of the network interface   |
| 5      |  Create New               |  Checkbox   | Checking this box means new network will be created in target  |
| 6      |   Network Type            |  Selection  | Type could be EXTERNAL or INTERNAL |
| 7      |  Ethernet Connectivity    |  Selection  | This could be ELAN or ELINE  |

#### 2. ( VCloud Director / OpenStack ) + Tosca

| Sr No  | Input Name              | Input Type  |  Details                                |
|------- |------------------------ |-------------|-----------------------------------------|
| 1      | Management Network      |    Text     | Name of the Management Network for VNF  |
| 2      | Additional Networks      |  Text       | No of additional networks this VNF will be using.  |
| 3      | Network Interfaces       |  Text       | Name of the Additional Network                     |


#### 3.  OpenStack + ( Cloudify / Heat )
    
| Sr No  | Input Name              | Input Type  |  Details                                |
|------- |------------------------ |-------------|-----------------------------------------|
| 1      | Additional Networks      |  Text       | No of additional networks this VNF will be using.  |
| 2      | Network Interfaces       |  Text       | Name of the Additional Network                     |
| 3      |  Create New             |    CheckBox | Checkbox indicates new network to be created in VIM. Leaving this unchecked means network exists in VIM  |
| 4      | Subnet cidr |  Text  | Subnet cidr for the new network  |

#### 4. Openstack + (Riftware)

| Sr No  | Input Name              | Input Type  |  Details                                |
|------- |------------------------ |-------------|-----------------------------------------|
| 1      | Management Network      |    Text     | Name of the Management Network for VNF  |
| 2      | Management Network Type |  Selection  | This is a selection box. ELAN or ELINE  |
| 3      | Additional Networks     |  Text       | No of additional networks this VNF will be using.  |
| 4      | Network Interface Name  |  Text       | Name of the network interface   |
| 5      | Create New              |  Checkbox   | Checking this box means new network will be created in target  |
| 6      | Network Type            |  Selection  | Type could be EXTERNAL or INTERNAL |
| 7      | Ethernet Connectivity   |  Selection  | This could be ELAN or ELINE  |

#### 5. VCloud Director + (Ovf)

| Sr No  | Input Name              | Input Type  |  Details                                |
|------- |------------------------ |-------------|-----------------------------------------|
| 1      | Additional Networks     |    Text     | No of additional networks this VApp will be have  |
| 2      | Network Interfaces      |  Selection  | Name of the network interface  |
| 3      | Network Type            |  Selection  | Type could be 'Direct', 'Routed', 'Isolated'.  |
| 4      | Parent network          |  Text       | Name of parent network for 'Routed' network type.   |
| 5      | Edge Gateway            |  Text       | Edge Gateway ip address of parent network, if network type is 'Routed' or Edge Gateway ip address for 'Isolated' network.  |
| 6      | Netmask                 |  Text       | Netmask ip address of parent network, if network type is 'Routed' or Netmask ip address for 'Isolated' network. |
| 7      | Start Static IP         |  Text       | Start ip range address of parent network, if network type is 'Routed' or Start ip range address for 'Isolated' network. |
| 7      | End   Static IP         |  Text       | End ip range address of parent network, if network type is 'Routed' or End ip range address for 'Isolated' network. |

### F. VNF Configurations Page

This page has following inputs related to VMs in a VNF. There would be as many collapsible windows appearing on the page
as number of VMs within a VNF. Expanding each window would present following VM inputs

| Sr No | Input Name        | Input Type   | Details                                          |
|-------|-------------------|--------------|--------------------------------------------------| 
| 6     | Image             | Text         | Mandatory: Valid Image that exists in the target |
| 7     | Flavor            | Drop Down    | Mandatory: Applicable only for Openstack         | 
| 8     | Flavor Name       | Text Input   | Name for the custom flavor                       |  
| 9     | vCPU              | Spin Button  | No of CPUs for VNF VM                            |                            | 10    | RAM               | Drop Down    | RAM for VNF                                     |    
| 11    | Disk              | Text Input   | Disk Storage for VNF. Default is 10                | 
| 12    | Number of Disk(s) | Spin Button  | Number of Disks per VM. Currently multiple disks are supported only in Ovf. Other Orchestrators have only single disk support. |
| 13    | VMDK File Name    | Text Input   | Enter VMDK file name with .vmdk extension for 'Ovf' package. | 
| 14    | Select Bus Type   | Drop Down    | Select Bus Type for Ovf' Package. | 
| 15    | Select Bus number | Drop Down    | Select Bus number for selected Bus type. | 
| 16    | Select Unit number| Drop Down    | Select Unit number for selected Bus type and Bus number combination. | 

### G. NICs Definition

This page has following inputs related to Network Interfaces of  VMs in a VNF. There would be as many collapsible windows appearing on the page as number of VMs within a VNF. Expanding each window would present following VM inputs



| Sr No | Input              | Input Type            | Details                                                                                       |
|-------|--------------------|-----------------------|-----------------------------------------------------------------------------------------------|
| 1     | Number of NICs     | DropDown              | No of NIC a VM. Maximum it could be 10.                                             |
| 2     | Network Name | Selection | Network to which NIC is connected. Dropdown will list networks entered on page 2 |
| 3     | NIC Type     | Selection | Type of this NIC. Details are given below |

Details of NIC Type supported. 

| Sr No | VIM Type            | Orchestrator         | NIC Type                                                                                      |
|-------|--------------------|-----------------------|-----------------------------------------------------------------------------------------------|
| 1     | OpenStack(vio - 4.1)     |  Heat             | Normal,direct,direct-physical,macvtap (not supported by vio)                                            |
| 2     | OpenStack | Cloudify | Normal, Direct, Macvtap |
| 3     | OpenStack     | OSM  | E1000,VIRTIO,SR-IOV,OM-MGMT,PCI-PASSTHROUGH |
| 4     | OpenStack     | Tosca | VIRTIO,E1000,SR-IOV, PCI-PASSTHROUGH |
| 5     | OpenStack  | Riftware | VIRTIO,VMXNET3,SR-IOV,PCI-PASSTHROUGH,E1000,RTP8139,PCNET,OM-MGMT |
| 6     | vCloud Director   | OSM  |  E1000,VIRTIO,SR-IOV,OM-MGMT,PCI-PASSTHROUGH |
| 7      | vCloud Director   | Tosca | E1000 |
| 8    |  vCloud Director   | Cloudify |  Default |
| 9    |  vCloud Director   | Ovf |  'Vmxnet3', 'E1000', 'VIRTIO','PCI-PASSTHROUGH','SR-IOV' |


### H. EPA Parameters Page

This page has following inputs related to EPA Parameters of  VMs in a VNF. There would be as many collapsible windows appearing on the page as number of VMs within a VNF. Expanding each window would present following VM inputs


| Sr No | Input Name          | Input Type   | Details                                       |
|-------|---------------------|--------------|-----------------------------------------------|
| 1     | Memory Reservation  | Radio Button | If checked it is mapped to Preferred Large    |
| 2     | latency sensitivity | Radio Button | Check  this button to set Latency Sensitivity |
| 3     | Numa Aware          | Radio Button | Check this button to set Numa Aware Attribute |
| 4     | No of Numa Nodes    | Select input | Select no of numa nodes                       |

Note: EPA settings for Cloudify are disabled. Reason being that Cloudify blueprint schema doesn't have any placeholder for EPA parameters. For vCD, vCloud plugin of Cloudify  needs to be updated to support EPA Parameters. For OpenStack the EPA parameters are supposed to be part of the Flavor as Extra-Specs. So user will take care of this while creating the Flavor. 

EPA Parameters for  VCD + (Ovf)

| Sr No | Input Name          | Input Type   | Details                                       |
|-------|---------------------|--------------|-----------------------------------------------|
| 1     | Memory Reservation  | Text Input   | Enter the value in MB. For SRIOV it takes 100% memory value.|
| 2     | latency sensitivity | Select input | Supports values 'Low' 'Normal', 'Medium' 'High' |
| 3     | Numa Aware          | Radio Button | Check this button to set Numa Aware Attribute |
| 4     | No of Numa Nodes    | Select input | Select no of numa nodes                       |
| 5     | Huge Pages          | Radio Button | Check this button to set Huge Page Attribute  |



### I. Upload Scripts Page

This page has following inputs related to scripts for   VMs in a VNF. There would be as many collapsible windows appearing on the page as number of VMs within a VNF. Expanding each window would present following VM inputs


| Sr No | Input Name       | Input Type        | Details                                                             |
|-------|------------------|-------------------|---------------------------------------------------------------------|
| 1     | Create Script    | Text & File Input | This is a VNF create script. For OSM ,Riftware and Heat orchestrator this is the only script to be uploaded. |
| 2     | Configure Script | Text & File Input | This is the VNF Configuration script                                |
| 3     | Delete Script    | Text & File Input | This is the VNF Deletion Script                                     |

Note: After choosing a file to upload , user should manullay type-in or copy+paste name of the file in the text box. This is a workaround for existing Framework limitiation. 
### J. Summary Page

This page summarizes all the inputs that user has provided. Here user can check and if needed can go back and alter
if he wants to.

### K. Generate Page

a.This page has a download button. Pressing this button would generate blueprint package and same will be downloaded locally. 
b. There is a checkbox for git upload. Checking it will upload blueprint package to Git repository "https://github.com/vanlittle/VNF-Blueprint-Library"
 To Create another blueprint , user will have to generate another flow by Clicking on "Crete New" Button.

# Architecture and Code Structure

## Architecture:

VNF Onboarding tool has three major components. 

**Frontend** : This is a Client side component written in angularjs. It serves wizard to the user in the browser. User is supposed to 
navigate through this wizard to provide relevant inputs for blueprint that describes VNF. Once all the mandatory and relevant
optional inputs are provided , frontend generates a data in the form of key/value pairs(json) which is sent across to backend
as HTTP POST request payload. 
Apart from facilitating, blueprint generation Frontend also provides Authentication and User Signup. Backend and Database 
component also come into play for "Authentication" and "User SignUp" . Frontend runs on port 3000.

**Backend**: This comprises of Web App writtn in Python Flask which is micro web framework. It handles various routes on which Frontend sends HTTP POST request and takes
appropriate action. Gunicorn which is a python WSGI HTTP server is an application server for backend web app. Inputs in the form of HTTP request are forwarded to buisness logic which processes  
inputs and generates the template. Logic to render template and generate blueprint is part of generate_blueprint.py.
Backend uses Jinja2 templating to render templates. 
Right now backend handles following requests
  a. Authentication
  b. User Signup
  c. ForgetPassword
  c. Upload Files
  d. Generate blueprint

**Database**: This is a postgres server. Database interfaces with application through module database.py. It is written using psycopg2 python package.As a part of user signup processing it creates a database, Schema and Table and perform Insert op. For authentication it queries the database. It refers to database.ini for configuration.



## Code Structure

### 1. Backend

  i. Comprises a web service written in Flask micro web framework. (mwc-nfv-hackathon/backend/backend.py)

  ii. Logic to process frontend inputs and generate blueprints (mwc-nfv-hackathon/backend/generate_blueprint.py)

  iii. WSGI entry point for gunicorn server (mwc-nfv-hackathon/backend/wsgi_gunicorn.py)

  iv. gunicorn configuration file (mwc-nfv-hackathon/backend/gunicorn_config.py)

  v. Database interaction for authentication and signup processing ( mwc-nfv-hackathon/backend/database.py)

  vi. Module that handles Configuration processing (mwc-nfv-hackathon/backend/config.py)

  vii. Configuration File for database (mwc-nfv-hackathon/backend/database.ini)

  viii. Shell script that handles git_upload (mwc-nfv-hackathon/backend/git_upload.sh)

  ix. Configuration script that sets variables necessary for git upload (mwc-nfv-hackathon/backend/config.sh)

  x. jinja templates to be rendered for blueprint generation (mwc-nfv-hackathon/templates/)


### 2. Frontend
   Frontend code is in wizards folder (mwc-nfv-hackathon/wizard)
   Within wizard application  code is in "src/app" directory which is organized in following way

  
   i. src/app/templates  -  this has all the html files.

   ii. src/app/components -  this has the controllers for html templates. These are javascript files and 
                         named  as "name_component.js"

   iii. src/app/services   -  services for operations that are shared across app.

   iv. src/index.html -  handles loading of entire application in the form of "Config Package". 

   v. src/indes.js   -  It includes all components and services and is referred by index.html to load application.

   vi. src/routes.js  -  This Java script file handles routing of application.

   vii. src/index.scss -  This is a css file for application . And controls web content formatting.

   viii. src/app/assets -  This folder includes all the third party images /logos that application needs.

   ix. src/app/config -   includes tooltips and other stuff that is referred by UI . 
 
# Supported Orchestrators and VIM versions
  Tool has been tested againt following Orchestrators and VIM combinations

| Sr No | Orchestrator        | VIM               | 
|-------|---------------------|--------------------|
| 1     | OSM 3.0             | VIO 4.0, VCD 8.2  |
| 2     | OSM 4.0             | VIO 5.0, VCD 8.2  |
| 3     | HEAT (heat_template_version: 2016-10-14)| VIO 4.1|
| 4     | Cloudify 4.2          | VIO 4.1, VCD 8.2 |
| 5     | Tosca            |             |
| 6     | OVF              | VCD 8.2, VCD 9.1



# Orchestrator-VIMs Compatibility Matrix
  The tool supports the following Orchestrator-VIMs Compatibility Matrix

| Orchestrator  |            |   VIMs   |          |          |
| :---:	        |  :---:     | :---:   	| :---:    |   :---:  |
|       	|   VCD 8.2  |	VCD 9.1 | VIO 4.2  |  VIO 5.0 |
| OSM 4.0   	|   √        |   √      |   √      |    √     |
| OSM 3.0       |   √        |   √      |   √      |    √     |
| Cloudify 4.2  |   √        |   √      |   √      |    √     |
| Cloudify 3.4  |   √        |   √      |   √      |    √     |
| TOSCA 1.1     |   √        |   √      |   √      |    √     |
| OVF           |   √        |   √      |   X      |    X     |
| RIFT.ware 6.1 |   X        |   X      |   √      |    √     |
| RIFT.ware 5.3 |   X        |   X      |   √      |    √     |
| HEAT          |   X        |   X      |   √      |    √     |


 *  √ - Orchestrator version is supported in the VIM version.
*   X - Orchestrator version is not supported in the VIM version.


