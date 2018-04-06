# NRPE testing

This wiki page shows you how to test connectivity between an Nagios server and an NRPE client.

To test that nrpe is accessible on a client to the server `/usr/lib64/nagios/plugins/check_nrpe -H 10.142.0.16` where 10.142.0.16 is the internal ip of your client.  You should see text back that looks like this: `NRPE v2.15`