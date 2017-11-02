As you know, current versions of Centos and RedHat ship with SElinux installed and enabled.  The purpose of SElinux is to prevent incoming and outgoing connections to/from your server unless you explicitly enable them.  This helps prevent the spread of viruses and malware as well as a little protection from server hijacking via malicious code.  As you also, likely, know SElinux can seem pretty obtuse to use and will prevent many services from running properly when it is enabled and unconfigured.  While many systems administrators disable it explicitly using 

```
setenforce 0                # disables until next reboot

vim /etc/sysconfig/selinux  # editing this file and setting  SELINUX or SELINUXTYPE to disabled

```

the better course of action is to get your services up and running then implement an SElinux policy that will allow your service to run correctly, while still preventing services from passing info in or out that have not been explicitly enabled.

A good intro to SElinux can be found here: https://www.centos.org/docs/5/html/Deployment_Guide-en-US/ch-selinux.html


