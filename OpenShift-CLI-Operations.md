<img src="https://www.openshift.com/images/logos/openshift/Logotype_RH_OpenShift_wLogo_RGB_Gray.png" width="600"/> 

As well as executing tasks within Ansible playbooks, we can also execute tasks within the master node command line. These are essentially the same as what has been put into the playbooks themselves 😄 

I am only going to put the basic operations on here, if you require further assistance then please go to the Openshift website: https://docs.openshift.com/enterprise/3.0/cli_reference/basic_cli_operations.html 

Operation | Syntax | Description
:---: | :---: | :---:
types | oc types | *Display an introduction to some core OpenShift concepts*
login | oc login | *Log in to the OpenShift server*
logout | oc logout | *End the current session*
new-project | oc new-project *<project_name>* | *Create a new project*
new-app | oc new-app . | *Creates a new application based on the source code in the current directory*
status | oc status| *Show an overview of the current project*
project | oc project *<project_name>* | *No*
get | oc get *<object_type>* [<object_name_or_id>] | *Return a list of objects for the specified object type. If the optional <object_name_or_id> is included in the request, then the list of results is filtered by that value*
describe | oc describe *<object_type>* *<object_id>* | *Returns information about the specific object returned by the query. A specific <object_name_or_id> must be provided. The actual information that is available varies as described in object type*
expose | oc expose *<object_type>* *<object_name_or_id>* | *Look up a service and expose it as a route. There is also the ability to expose a deployment configuration, replication controller, service, or pod as a new service on a specified port. If no labels are specified, the new object will re-use the labels from the object it exposes*
stop | oc stop -f *<file_path>* | *Gracefully shut down an object by ID or file name. Attempt to shut down and delete an object that supports graceful termination*
stop | oc stop *<object_type>* -l *<label>* | *Gracefully shut down an object with the specified label*
stop | oc stop all -l *<label>* | *Gracefully shut down all objects with the specified label*
delete | oc delete -f *<file_path>* |
delete | oc delete *<object_type>* -l *<label>* |
delete | oc delete all -l *<label>* |
ALL DELETES | | Delete the specified object. An object configuration can also be passed in through STDIN. The oc delete all -l <label> operation deletes all objects matching the specified <label>, including the replication controller so that pods are not re-created
