### **Overview**


Infra-readiness is a set of scripts, which are delivered by Delphix professional services team. Scripts are written in Python and compiled to run from windows.

No knowledge of Python is required. In fact, no programming experience whatsoever is required to use these scripts. There are scripts which gather the ESX & VM settings of the Delphix engine and also run automated network tests.

## **Installing Infra Readiness Scripts**
Infrastructure readiness scripts are provided as a zip file. It can be unzipped on windows.

c:\> unzip InfrareadinessV1.0.zip

This gives us 2 scripts, chk_esxi_settings.exe & exec_network_test.exe

## **Running the ESX script**
This script is run from windows host which can access ESX server. It needs either a root access to ESX or a read-only user on the ESX host, the Delphix VM hostname/IP address & the disk type to be allocated.

c:\>chk_esxi_settings.exe -h
usage: chk_esxi_settings.exe [-h] -s HOST [-o PORT] -u USER [-p PASSWORD] -e  VM [-c] [-t DISK_TYPE]
                            
optional arguments:
  -h, --help   show this help message and exit

  -s HOST, --host HOST  Remote host to connect to

  -o PORT, --port PORT  Port to connect on

  -u USER, --user USER  Username to use when connecting to host

  -p PASSWORD, --password PASSWORD Password to use when connecting to host
                      
  -e VM, --vm VM        One or more Virtual Machines to report on

  -c, --cert_check_skip skip ssl certificate check
                        
  -t DISK_TYPE, --disk_type DISK_TYPE Disk Storage Type (non_ssd (default) | ssd
                        
Example-

c:\>chk_esxi_settings.sh -s <ESX_HOST_Ip> -u root  -e <Delphix_engine_IP> -t ssd/non_ssd -o 80

c:\>chk_esxi_settings.sh -s <ESX_HOST_Ip> -u root  -e <Delphix_engine_IP>  -c -t ssd

c:\>chk_esxi_settings.sh -s <ESX_HOST_Ip> -u root  -e <Delphix_engine_IP>  -c -t non_ssd

Note – The connection to ESX uses pyVmomi which is the Python SDK for the VMware vSphere API that allows you to manage ESX, ESXi, and vCenter.
https://github.com/vmware/pyvmomi

| **ESX screenshot1** |
|----|
|![ESX screenshot1](https://github.com/delphix/infra-readiness/blob/master/images/ESX1.png)|

| **ESX screenshot2** |
|----|
|![ESX screenshot1](https://github.com/delphix/infra-readiness/blob/master/images/ESX2.png)|

## **Running the automated network script**

This script can be run on any windows host, which can access Delphix engine. The script needs the hosts to be added to the Delphix engine & delphix_admin password. It runs the latency and throughput on all the hosts added.

c:\>exec_network_test.exe –e <delphix_engine_ip> -u delphix_admin (to run on all hosts)

c:\>exec_network_tests.exe –e <delphix_engine_ip> -u delphix_admin –t “host_ip” (to run on specific host, use comma separated if more than one host)

c:\>exec_network_tests.exe –e <delphix_engine_ip> -u delphix_admin –t “host_ip”  -f (to force run on specific host/hosts)


| **NetworkTest with all Targets** |
|----|
|![NetworkTest with Target](https://github.com/delphix/infra-readiness/blob/master/images/Network_test1.png)|

| **NetworkTest on selected Targets** |
|----|
|![NetworkTest with Target](https://github.com/delphix/infra-readiness/blob/master/images/network_targethost.png)|