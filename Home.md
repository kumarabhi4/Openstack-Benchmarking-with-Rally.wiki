**RALLY**

Rally is a benchmarking tool created to answer the underlying question of "How does OpenStack work at scale?". Rally is able to achieve the answer to this question by automating the processes that entails the OpenStack deployment, cloud verification, benchmarking, and profiling. While Rally has the capabilities to offer an assortment of Rally actions to test and validate the OpenStack cloud, this reference environment focuses specifically on using Rally as a benchmarking tool to test specific scenarios using an existing RHEL-OSP cloud and generate HTML reports based upon the captured results.

**Before you Begin**

Ensure the following prerequisites are met:
•	Successful deployment of RHEL-OSP. 
•	Deployed virtual machine where the Rally binaries and benchmarking results are to reside.
•	Rally virtual machine requires access to the Internal/External API network, Tenant network, and Provisioning network.


**Steps to install Rally:-**

1.> Install gcc, development group packages, python-devel, wget, curl.
2.> Configure proxy in yum.conf
3.> configure /etc/environment proxy

export http_proxy="http://<user_name>:<password>@proxy_server:port"
export https_proxy="http://<user_name>:<password>@ proxy_server:port "

4.> configure git proxy

git config --global http.sslVerify false
git config --global https.sslVerify false
git config --global http.proxy <user_name>:<password>@http:// proxy_server:port
git config --global https.proxy <user_name>:<password>@http:// proxy_server:port

5.> Install pip and configure pip proxy

curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py --proxy="http://[user:passwd@]proxy_server:port"

6.> Install Rally in either of the listed ways: -

**Using wget:**
wget -q -O- https://raw.githubusercontent.com/openstack/rally/master/install_rally.sh | bash

**or using curl:**
curl https://raw.githubusercontent.com/openstack/rally/master/install_rally.sh | bash

or download rally-master.zip file from the git repository and upload it to the VM and run install_rally.sh


**Tempest integration with Rally:-**

Follow below steps to integrate and confiugre Tempest with Rally for Openstack benchmarking.
1.)	Install this package (will install rally if not installed)
		
		#pip install rally-openstack

2.)	List all installed plugins
		#rally plugin list --platform openstack

3.)	Create OpenStack Env, replace values of the variable according to environment.

`cat <<EOT >> env.yaml`
`---`
`openstack:`
  `auth_url: "https://keystone.net/identity"`
  `region_name: RegionOne`
  `https_insecure: False`
  `users:`
    `- username: user_that_runs_commands`
      `password: his password`
      `project_name: project_that_users_belong_to`
`EOT`

	#rally env create --name my_openstack --spec env.yml

4.)	Check that you provide correct credentials

		#rally env check



**Register existing Openstack installation with Rally:-**

Now it’s time to register our already deployed Openstack into Rally.
_#rally deployment create --fromenv --name=existing_
 

You can use commands as below to check rally and it’s deployments:
 
_#rally deployment list_
_#rally deployment check_

Now next step we need to do is, to register tempest as verifier for the Openstack deployment:

_#rally verify create-verifier --type tempest --name tempest-verifier_

List available verifiers:

_# rally verify list-verifiers_

Configure rally to use tempest verifier for the deployment:

_#rally verify configure-verifier --deployment-id <UUID or name of a deployment>_

Note: you can get UUID of the deployment from ‘rally deployment list’ command.


**Benchmarking Openstack deployment:**

Till now we have
1.>	Installed Rally
2.>	Integrated Rally Openstack plugin and Tempest with Rally.
3.>	Registered our existing Openstack deployment with Rally and configured tempest as default verifier for it.

Now we are ready to benchmark our openstack deployment, ready?

Execute below command to start verification process for the Openstack Deployment.

_# rally verify start_
Or
_# rally verify start --id <UUID or name of a verifier> --deployment-id <UUID or name of a deployment>_

You can specify ‘--pattern’ to execute only the specific test scenario which are tagged with the pattern name. E.g.

_#rally verify start --pattern set=compute_

**The other available pattern are:**
**full**
**smoke **
**compute **
**identity **
**image **
**network **
**object_storage **
**orchestration **
**volume **
**scenario**

By defalult below command takes pattern ‘full’:

_# rally verify start_

Once verification finishes, you would get verification which are successful, which has failed and which has been skipped.
 

It’s also possible to run only single task/test with below command:

__#rally verify start --pattern _tempest.api.compute.admin.test_flavors.FlavorsAdminTestJSON.test_create_flavor_using_string_ram_

More detailed information can be see with ‘--detailed’ option:

_# rally verify start --pattern tempest.api.compute.admin.test_aggregates.AggregatesAdminTestJSON --detailed_


More information about the scenarios and available options can be found at:

https://docs.openstack.org/developer/rally/quick_start/tutorial/step_10_verifying_cloud_via_tempest_verifier.html

**Benchmark/Verification reporting:**

Verification reporting can be done in any of the below out of the box format, but I have adhered to HTML format for more user-friendly reporting.

List all the verifications which has been ran:

_#rally verify list_
 
Now generate HTML report from the ran verification(s):

_#rally verify report --uuid <uuid-1> <uuid-2> <uuid-3> --type html --to ./report.html_

Open report.html in the browser and you’ll have report in web page format.
 
