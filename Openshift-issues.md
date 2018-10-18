## Issue 1:  When change networks on Windows using minishift 1.18 the start fails with --vm-driver=virtualbox and it trys to assign a new IP. and the certifcates in ./minishift/certs are invalid.


ERROR
` Caused By:
     Error: Get https://192.168.99.100:8443/healthz/ready: x509: certificate is valid for 10.0.2.15, 127.0.0.1, 172.17.0.1, 172.30.0.1, 192.168.99.101, not 192.168.99.100
`

I have seen some posts from minishift the solution (workaround) is to **Delete the existing {project} VM and start again**
This is very poor for the following reasons 

1. if you change network.  Then all the work you have done is invalid
2. Constantly download the ISO images again. So burn the cost of your bandwidth

Proper solution 
    Is to have command configuration to change.  NOTE it is possible to minishift ssh but the webconsole does
    not work.


