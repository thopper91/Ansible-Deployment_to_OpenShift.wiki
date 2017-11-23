<img src="https://blogs.missouristate.edu/cio/files/2016/06/ansible-logo.png" width="300"/>

Here documented is the layout to both folder and file structure to the repository. It states how the variables need to be declared, the configuration file, the role playbooks themselves and the folder structure.

## Repository structure
There are many ways to structure the Ansible repository, however this is the form I found worked well (when using native Ansible):
- Inventory folder (holds hosts file)
- Roles folder (all playbooks)
- ansible.cfg (sets default parameters)
- config.json (sets configuration details)
- TASK1.yml (Playbook to run specific set of tasks within the roles folder)
- TASK2.yml (Playbook to run specific set of tasks within the roles folder)

## CONFIG FILE:
The actual configuration file used for this repository is within this repository and here as our example:
```yml
{
    "ip": "ocpmasterV.dbpoc.uk", #The hostname of our master OpenShift Node
    "credentials": {
        "userName":"vagrant",
        "password":"vagrant"
        },
}
```
Remember this needs to be named as 'config.json' on the route level to our repository. The IP can be used instead of hostname.

## Hosts file (within Inventory folder)
This file simply holds two groups of hosts: openshift_master and localhost. They hold all ip/hostnames required to complete these tasks. Example:
```
[localhost]
127.0.0.1 ansible_connection=local
```
## VARIABLES:
If needing a variable file, ensure a 'vars' folder has been created in each folder on the same level as the 'tasks' folder (so roles > pick a role > HERE). The actual variable files are here due to the security level of the repository, but as a further example, the layout to a variable file is here:
```yml
Server_Profile_Name: 'Test Profile'
Serv_b1: 'Server Bay 1'
Network_Name: 'Test Network'
```
So the variable name first and within the single quote marks, the contents of that variable. This file needs to be called 'main.yml' otherwise Ansible will not read it. 

## Roles > tasks playbooks
Now these are very simple playbooks, they only require the tasks that are going to be executed. So as an example:
```yml
---
- name: Delete {{ proj_name }} project
  command: oc delete project "{{ proj_name }}"
```
This has been taken from the "Delete Project" role and that is literally all that is needed. We have assigned the task a name and the work we want it to do directly under. In this case we want to delete an Openshift project with the project name being declared in the variable file. 
Just like the variable file, this file also needs to be named 'main.yml' otherwise it will not be read. 

## Executable playbooks
All playbooks stored in this repository are executable if populated correctly. The layout of this repository allows us to break down the tasks individually and have a 'higher playbook' (as I have been referencing) to actually execute the tasks. In this playbook, we need to ensure there 3 are within it to successfully run:
1. hosts
2. become (similar to sudo, gives us admin privileges)
3. roles (the tasks themselves)
Here is a copy of "delete_project.yml" playbook:
```yml
---
- hosts: openshift_master
  become: true
  roles:
    - {role: Delete Deployment & Pods} 
    - {role: Delete Service}
    - {role: Delete Project}
```
Notice we have not named it 'main.yml', this allows us to create specific tasks with multiple roles