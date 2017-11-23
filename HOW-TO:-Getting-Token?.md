<img src="https://www.openshift.com/images/logos/openshift/Logotype_RH_OpenShift_wLogo_RGB_Gray.png" width="600"/> 

Some of the playbooks, the creation of a project specifically, requires an Openshift token to be present. This is the same as creating a project using the command line. Here is a quick "How To" on getting the OpenShift token

**Step 1:** Ensure you are logged into the a server which allows you to log onto the OpenShift node

**Step 2:** Direct yourself and log into said node,  _for example_:
https://127.0.0.1:8443/console

**Step 3:** Once logged in, on the top right hand side, you will see a (?) next to your login name, click that and select _command line tools_

**Step 4:** Copy the first line of code, this has hidden the token for you automatically for security reasons, copy this into a text editing file and the token will be available