# Overview of the NTI-320 final for 2017

Over the course of the year we have worked on the configuration and automation of linux machines and services.  We began by creating small bash scripts in github that we could access and run using git clone or wget and have moved on to creating rpm's that, once installed, can provide both new applications and pre and post install scripts all in a simple command.  We have consistently worked with the enterprise paradigm that a given instance of a service is ephemeral and a service can only be considered to be built once it has been automated and that automation has been fully tested and placed under version control.

Last quarter we learned to use log aggregates to spot related issues across interacting services on multiple instances.  This quarter we added the concepts of monitoring and trending to our network.  Monitoring and trending allow us to write tests that will tell us how a service is behaving.  Trending allows us to predict software and hardware trends in our environment, while monitoring allows us to respond to issues in our environment as quickly as possible.  Both also help to narrow down potential issues while troubleshooting ongoing problems.

Your final will take place in a few different stages:

### Prep stage

   * To build an NRPE plugin RPM composed of custom NRPE scripts you and your classmates have created during the quarter.  I will provide the .spec file which will add each of these plugins to NRPE in the finishing script.  It will also add a memory plugin and modify the current disk space plugin to work with our instances.
   * Once your rpm has been built, you will need to upload it to your repository server and run createrepo --update against your repository to add it to the list of available packages.


### Deploy stage

   * Deploy your NFS, Postgres, Logserver, Django Server and LDAP server from last quarter using the script from your final along with the monitoring and trending for that server.  A simple way to do this is to add the following lines to your bash or python deployment script:

```
myusername=""                         # set this to your username
mynagiosserver=""                     # set this to your nagios server name
mycactiserver=""                      # set this to your cacti server
myreposerver=""                       # set this to your repo server
mynagiosserverip=""                   # set this to the ip address of your nagios server

generate_config.sh $1 $2              # code I gave you in a previous assignment that generates a nagios config

gcloud compute copy-files $1.cfg $myusername@$mynagiosserver:/etc/nagios/conf.d

                                      # note: I had to add user my gcloud user to group nagios using usermod -a -G nagios $myusername on my nagios server in order to make this work.
                                      # I also had to chmod 770 /etc/nagios/conf.d

configsstatus=$( \
gcloud compute ssh $myusername@$mynagiosserver \
"sudo /usr/sbin/nagios -v /etc/nagios/nagios.cfg" \
| grep "Things look okay - No serious problems" \
)

if [[ $configstatus ]]; then 
   gcloud compute ssh $myusername@$mynagiosserver "sudo systemctl restart nagios"
   echo "$1 has been added to nagios."
else
   echo "There was a problem with the nagios config, please log into $mynagiosserver and run /usr/sbin/nagios -v /etc/nagios/nagios.cfg to figure out where the problem is"; 
   exit 1;
fi

# (I'll throw the cacti code in here in a bit)

```

   * You will need to add to the script above to perform the following actions on all your instances once they're spun up.  You can also include this in the install script of each instance if you want, or run it in a for loop against all your instances after.
      * Add your local yum repository to each instance
      * install nrpe, nagios-plugins-all, and nti-320-plugins on all instances
      * modify /etc/nagios/nrpe.cfg to include your nagios server address: 
```
sed -i 's/allowed_hosts=127.0.0.1/allowed_hosts=127.0.0.1,$mynagiosserverip/g' /etc/nagios/nrpe.cfg
```
      * enable and start NRPE


### Testing stage

   * for testing purposes, you will need to have a script that allows you to ssh into every machine on your network and execute an arbitrary command.  I recommend a for loop around gcloud ssh $myusername@$i "sudo remote command"
   * for testing purposes, you will need to have a script that allows you to SCP files to every machine on your network.
   * We will add the custom monitors to our ldap, nfs, postgres and django machines via nagios.
   * We'll test to make sure the plugins accurately reflect the state of the services.


### Done!  That's it!  PIZZA

I have separated some of these steps into assignments for you.  Please complete them before class on Thursday.