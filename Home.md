
# Prerequisites #
* Docker service has to in running

*Hint:How to get status of docker*

```
#!python

get-service docker
```
**If docker service is not running, please run below command**

```
#!python

start-service docker
```


# Steps to create,run 'microsoft/dynamics-nav' image in docker container #

* Pull micosoft/dynamics-nav using below command

```
#!python

docker pull microsoft/dynamics-nav
```

* Running micosoft/Dynamics-nav image in docker container

```
#!python

docker run containerName-here
```

**Two common mistakes**

1) Now, a common beginner mistake, if you try to run the micosoft/Dynamics-navContainer on a full Windows 2016 Server, you get:

```
#!python

Error response from daemon: container 379f187cf37ff65df4ffbc4cc2dc98441a7e932443f155596f17f4e066c1585c encountered an error during CreateContainer failed in Win32: The operating system of the container does not match the operating system of the host.
(0xc0370101) extra info:{"SystemType":"Container","Name":"379f187cf37ff65df4ffbc4cc2dc98441a7e932443f155596f17f4e066c1585c","Owner":"docker","IsDummy":false,"VolumePath":"\\\\?\\Volume{4d073ac2-946711e6ae0a005056836799}","IgnoreFlushesDuringBoot":true,"LayerFolderPath":"C:\\ProgramData\\docker\\windowsfilter\\379f187cf37ff65df4ffbc4cc2dc98441a7e932443f155596f17f4e066c1585c","Layers"[{"ID":"115df3f3089b5f51ba901cf50b70e57a","Path":"C:\\ProgramData\\docker\\windowsfilter\\15d854d2cf0ddc892b511b920988221ff68e683df8c71c858d72fe151117b027"}],"HostName":"379f187cf37f","MappedDirectories":[],"SandboxPath":"","HvPartition":false,"EndpointList":["5f95dbcb-2bcc-44e8-a13d-2a91b97ec0ac"],"HvRuntime":null,"Servicing":false}.
```
2) The second common mistake is that, if you don't have the Hyper-V feature installed and try to install a Hyper-V Container, you'll get the following error:

```
#!python

Error response from daemon: container cd93f27118a2e80964e4162b8d107a39fd78b7c0de3e2f
6e5377c4f998118c36 encountered an error during CreateContainer failed in Win32: No hypervisor is present on this system.
(0xc0351000) extra info: {"SystemType":"Container","Name":"cd93f27118a2e80964e4162b8d107a39fd78b7c0de3e2f6e5377c4f998118c36","Owner":"docker","IsDummy":false,"VolumePath":"","IgnoreFlushesDuringBoot":true,"LayerFolderPath":"C:\\ProgramData\\docker\\windowsfilter\\cd93f27118a2e80964e4162b8d107a39fd78b7c0de3e2f6e5377c4f998118c36","Layers":[{"ID":"115df3f3-089b-5f51ba901cf50b70e57a","Path":"C:\\ProgramData\\docker\\windowsfilter\\15d854d2cf0ddc892b511b920988221ff68e683df8c71c858d72fe151117b027"}],"HostName":"cd93f27118a2","MappedDirectories"[],"SandboxPath":"C:\\ProgramData\\docker\\windowsfilter","HvPartition":true,"EndpointList"["977f140941694fb786ff4abb20316975"],"HvRuntime"{"ImagePath":"C:\\ProgramData\\docker\\windowsfilter\\15d854d2cf0ddc892b511b920988221ff68e683df8c71c858d72fe151117b027\\UtilityVM"},"Servicing":false}.
```
## Solution to run containers ##
### Hyper-V Containers ###
![Hyper-V-Containers.png](https://bitbucket.org/repo/z8KAqoM/images/2179539579-Hyper-V-Containers.png)

*Microsoft will provide two different types of Container Run-Times. One is Windows Containers and the other one will be Hyper-V Containers (not Hyper-V Virtual Machines). In some cases, it is maybe not compliant that some applications share the same operating system. In this case, Hyper-V Containers will add an extra boundary of security. Hyper-V Containers are basically Windows Containers running in a Hyper-V Partition, so with that you gain all the stuff you get with Windows Containers but with another layer of isolation. The great thing here is that both Container Run-Times use the exam same image format. This means if an image is created in a Windows Container Run-Time it also works as a Hyper-V Container and vice versa.*

![Hyper-V-Containers-Nested-Virtualization.png](https://bitbucket.org/repo/z8KAqoM/images/858372662-Hyper-V-Containers-Nested-Virtualization.png)

*The other great side effect of Hyper-V Containers is, that in order to run Hyper-V Containers inside a Virtual Machine we need nested Virtualization, which will be included in Windows Server 2016 Hyper-V*

### Docker Command to run Dynamics Navision Application as Hyper-V Container ###

```
#!python

docker run --isolation=hyperv -m 3G -e ACCEPT_EULA=Y microsoft/dynamics-nav
```
*Output*

```
#!python

Initializing...
Starting Container
Hostname is 069f447117f3
PublicDnsName is 069f447117f3
Using NavUserPassword Authentication
Starting Local SQL Server
Starting Internet Information Server
Creating Self Signed Certificate
Self Signed Certificate Thumbprint BE641BB67B41843F0654728E0FBBAD19A699A62C
Modifying Service Tier Config File with Instance Specific Settings
Starting NAV Service Tier
Creating DotNetCore Web Server Instance
Creating http download site
Creating Windows user admin
Setting SA Password and enabling SA
Creating admin as SQL User and add to sysadmin
Creating SUPER user
Container IP Address: 172.24.127.182
Container Hostname  : 069f447117f3
Container Dns Name  : 069f447117f3
Web Client          : https://069f447117f3/NAV/
NAV Admin Username  : admin
NAV Admin Password  : Laga4152
Dev. Server         : https://069f447117f3
Dev. ServerInstance : NAV

Files:
http://069f447117f3:8080/al-0.12.17091.vsix
http://069f447117f3:8080/certificate.cer

Initialization took 118 seconds
Ready for connections!
```

## Access Microsoft Dynamics NAV Application via browser(Web Client) ##


```
#!python

https://069f447117f3/nav/
```

**Note: Login Credentials**

*Username : admin* and 
*Password : Laga4152*

### Finaly you can see application in your browser ###
![Capture.PNG](https://bitbucket.org/repo/z8KAqoM/images/546150978-Capture.PNG)

Compiled By : :pencil:
Amar