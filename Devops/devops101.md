# Devops 101

Devops is a process of improving the application delivery by ensuring
- Automation: Reducing manual effort by automating processes.
- Quality: Maintaining high standards in the code and the application.
- Continuous Monitoring (or Observability): Ensuring that if issues occur or if quality drops, the system reports it back.
- Continuous Testing: Integrating testing into the delivery cycle to ensure the process remains efficient and reliable.

#### Why Devops?

**Before Devops (10 years)**
```
Devlopers --> [Store build files on a FTP server] --> System/Server Administrator  --> [Deploys to a development server] --> Tester --> (Approves) 
                                                                                                                                            |
.-------------------------------------------------------------------------------------------------------------------------------------------'
|
 --> Build And Release Engginere (BRE) --> [Deploy to Staging/Pre Prod server] --> Customer --> Appoves Pre Prod --> BRE --> [Deploys to Prod Server] --> Customer
```

> Devops evolved to improve the process of delivery.


#### How to introduce yourself as Devops engg.
I am devops engg from last 5 years, before that I was a php/python developer.
In the organizations I work I take care of Automation, I ensure that there is quality of code we maintain, I ensure that we ar monitoring the application and I have automated testing to the devops lifecycle.


---


## SDLC: Software Development Lifecycle
Set of standards followed by the industry for software developement.
Phases:
1. Design
2. Develop
3. Test


---


## Example Company
- ECommerce Application

                   [Planning]
                   /        \
              [Deploy]     [Defining]
                  |          |
            [Testing]       [Designing]
                   \        /
                   [Building]

- **Planning**
    - Planning and requirement gathering
      - Done by Business analysts, CTO's etc
- **Defining**
    - define in terms of documents
        - Software Requirement Secification Documentation
- **Designing**
    - Architech
      - HLD
      - LLD
- **Building**
    - Devs push to git repository
- **Testing**
    - QA tests in dev server
- **Deployemnet**
    - Push to production/ show to customer

> **Note:** Devops engg. job is to ensure that the Building, Testing and Deployemnt phases are follwed in an automated way
> so that increase efficiency.


---


## Roles in a Company
- Business Analyst (BA)  - Interacts with customers, Sales, marketing to gather requirements, create a Business Requirements Document (BRD)
- Product Manager (PM) - Reads BRD and interacts with the BA to prioritize and modify BRD according to the Project and Capabilites of the Team
- Product Owner (PO) - Takes the requriements from the PM and breaks it down to Actionable Items called "Epics"
- Software Architect - Prepare LLD and HLD
- Developers - develop. if they require Infra, docker , Git, k8 etc pass the requiement to DevOps Engg.3      ``|
- QE Engineers - Tests Develpers stories                                                                        |- SCRUM Team. The need continous feedbacks from
- DBA - Design/Maintain Database                                                                                |  each other.
- DevOps Engineers - Builds CI/CD piplines and manages environments                                           __|
- Release Mangers (Optional)  - Plan and manges release                                        
- SRE - Maintaince engg - ensure uptime, performace, post release maintaince
- Techical Writers - Creates Documents for users and developers - Release docs, Technical docs etc

> **Note:** Devops, Develpers, QE, DBA work together as a SCRUM team.  They need continous feedbacks and comminication with each other.
> **Note:** DevOps Engg. identifies gaps in SDLC and improve it apart from working with developers


---


## Project Management: Jira
1. Create a free account in jira and create
   - Organization
   - Project
2. Create Epics - add defination, and acceptance cirteria
3. Devs lead breakdowns epics into Stories
4. Agile workflow called SCRUM -> Sprint Planning -> 2-3 week sprints -> Retrospective Meeting -> Next Sprint 


---


## Virtual Machines (VM)
Virtual envirements that acts a logical computer system that has its own CPU, RAM and Storage.

### Hypervisor
Hypervisor is a software that allows you to install multiple virtual machines on your server.
- VMWare
- Xen

### Cloud Providers: AWS vs Azure
#### AWS
- Portal --> AWS Console
- CLI --> AWS CLI 
- VM --> EC2 Instance 

**Scripts**
For creating new ec2 instance you need to interact with either
- AWS EC2 API


Create script in any language that can create the required no of EC2 instances
using 
- AWS CLI

You can use templates like
- AWS CFT (Cloud Formation Template)
- AWS CDK (cloud development Kit) - Recently added and preffered
- Terraform

#### Azure
- Portal --> Azure Portal
- VM --> VM

#### Hybrid Cloud platform
- Using multiple clouds platform for differnt usages, example google for k8, AI implemtations etc


---


## AWS
### Create AWS Free Machine

### Access EC2 in windows


---

## Linux
Linux is widely used in production environments because it is free/open-source, highly secure (no need for antivirus), and provides high performance.


### Linux Architecture
```
                      User
                       |
                       V
   |`````````````|`````````````|`````````````|   ``| 
   |  System     |  User       |             |     |__ Applications
   |  Software   |  Processes  |  Compilers  |     |
   |             |             |             |     |
   |`````````````````````````````````````````|   ``      
   |             System Libraries            |
   |_________________________________________|
   |                                         |
   |               Linux Kernel              |
   |_________________________________________|
```

### Linux Commands
- `pwd` - print working directory
- `cd` - change directory
- `ls` - list files and directories
    - `ls -al` - list all files and directories with details
    - `ls -a` - list all files and directories including hidden files
    - `ls -l` - list files and directories with details
    - `ls -h` - list files and directories with human readable sizes
    - `ls -R` - list files and directories recursively
    - `ls -t` - list files and directories sorted by time
    - `ls -S` - list files and directories sorted by size
    - `ls -alh` - list all files and directories with details and human readable sizes
    - `ls -alhR` - list all files and directories with details and human readable sizes recursively
    - `ls -ltr` - list all files and directories with details sorted by time in reverse order
    - `ls -alhS` - list all files and directories with details and human
- `touch <filename>` - create a new file
- `vim <filename>` - open a file in vim editor
- `nano <filename>` - open a file in nano editor
- `cat <filename>` - display the contents of a file
- `head <filename>` - display the first 10 lines of a file
- `tail <filename>` - display the last 10 lines of a file
- `cp <source> <destination>` - copy a file or directory
- `mv <source> <destination>` - move a file or directory
- `rm <filename>` - remove a file
- `rm -r <directory>` - remove a directory and its contents
- `mkdir <directory>` - create a new directory
- `rmdir <directory>` - remove an empty directory
- `chmod <permissions> <filename>` - change the permissions of a file or directory
- `chown <owner> <filename>` - change the owner of a file or directory
- `chgrp <group> <filename>` - change the group of a file or directory
- `ps` - display the currently running processes
- `top` - display the currently running processes in real time
- `kill <pid>` - kill a process by its process ID
- `killall <process name>` - kill all processes with a given name
- `df` - display the disk space usage
- `du` - display the disk usage of a file or directory
- `free` - display the memory usage
- `uptime` - display the system uptime
- `uname -a` - display the system information
- `ifconfig` - display the network interfaces and their IP addresses   

## Vi Editor
- `i` - insert mode
- `Esc` - command mode
- `:w` - save the file
- `:q` - quit the editor
- `:wq` - save and quit the editor
- `:q!` - quit the editor without saving
- `dd` - delete a line
- `yy` - copy a line
- `p` - paste the copied line
- `u` - undo the last action
- `Ctrl + r` - redo the last undone action


## Shell Scripting
- `#` - comment
- `: 'This is a multi-line comment'` - multi-line comment
- `<<'EOF' ... EOF` - multi-line comment  
- `#!/bin/bash` - shebang to specify the shell to use
   - `bash` - Bourne Again Shell
   - `sh` - Bourne Shell
   - `zsh` - Z Shell
   - `ksh` - Korn Shell
   > **Note:** `bash` is the most commonly used shell for scripting
   > **Note:** `sh` is the most basic shell and is available on all Unix systems, but it lacks some features of `bash` and other shells.
- `echo "Hello World"` - print a message to the console
- `read -p "Enter your name: " name` - read input from the user
- `if [ condition ]; then ... fi` - if statement
- `for variable in list; do ... done` - for loop
- `while [ condition ]; do ... done` - while loop
- `case variable in pattern) ... ;; esac` - case statement
- `function function_name { ... }` - define a function
- `function_name` - call a function
- `exit 0` - exit the script with a success status
- `exit 1` - exit the script with a failure status  
  
#### File Permissions
- `ls -l` - list files with permissions
- `r` - read permission
- `w` - write permission    
- `chmod 777 <filename>` - give read, write and execute permissions to everyone
- `chmod 755 <filename>` - give read and execute permissions to everyone and write permission to the owner
- `chmod 700 <filename>` - give read, write and execute permissions to the owner
- `chmod 644 <filename>` - give read and write permissions to the owner and read permission to everyone else
- `chmod 600 <filename>` - give read and write permissions to the owner and no permissions to everyone else
- `chmod 400 <filename>` - give read permission to the owner and no permissions to everyone else
- `chmod 000 <filename>` - give no permissions to anyone
