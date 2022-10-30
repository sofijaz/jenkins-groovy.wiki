all info: https://app.pluralsight.com/course-player?clipId=d17ecf90-6cb4-4935-8bc8-37337774cd15

* download groovy from https://groovy-lang.org/download.html
* go to directory where groovy is downloaded and execute:
`groovyConsole`
* there you can execute commands

### **Jenkins**
(All the classes from all the plugins are visible. jenkins.*, jenkins.model.*, hudson.*, and hudson.model.* are pre-imported.)
1. Create a freestyle job "test"
1. Go to Manage Jenkins, Tools and Actions - Script Console
1. Write a script, for example:

def svr = Jenkins.instance;\
def job = svr.getJob("test");\
def sched = job.scheduleBuild2(0);\
sched.get();

* Build job
---------------------------------------------------------------------------------------------------------------------------
the other way:
1. Go to Manage Plugins, Available Plugins and install Groovy
1. Create a freestyle job "test2"
1. In the build part, choose Execute system Groovy script, write the same script with importing:

import jenkins.model.Jenkins;\
def svr = Jenkins.instance;\
def job = svr.getJob("test");\
def sched = job.scheduleBuild2(0);\
sched.get();

* Build job
---------------------------------------------------------------------------------------------------------------------------
if you want to choose what job you want to build int this script:
* Check box in General that says: This project is parameterized, and choose a string parameter and name it "target"
* define  target in the script:

import jenkins.model.Jenkins;\
def target = build.buildVariableResolver.resolve("target")\
def svr = Jenkins.instance;\
def job = svr.getJob("test");\
def sched = job.scheduleBuild2(0);\
sched.get();

* Build job
---------------------------------------------------------------------------------------------------------------------------