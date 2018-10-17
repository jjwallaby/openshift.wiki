# Openshift trouble shooting

Many times you may change networks and the TLS/SSL will fail and you obtain error messages such as below
- OpenShift cluster will be configured with ...
   Version: v3.9.0
-- Copying oc binary from the OpenShift container image to VM . OK
-- Starting OpenShift cluster ............Error during 'cluster up' execution: Error starting the cluster. ssh command error:
command : /var/lib/minishift/bin/oc cluster up --use-existing-config --public-hostname 192.168.99.100 --routing-suffix 192.168.99.100.nip.io --host-data-dir /var/lib/minishift/hostdata --host-volumes-dir /var/lib/minishift/openshift.local.volumes --host-pv-dir /var/lib/minishift/openshift.local.pv --host-config-dir /var/lib/minishift/openshift.local.config
err     : exit status 1
output  : Deleted existing OpenShift container
Using Docker shared volumes for OpenShift volumes
Using public hostname IP 192.168.99.100 as the host IP
Using 192.168.99.100 as the server IP
Starting OpenShift using openshift/origin:v3.9.0 ...
-- Starting OpenShift container ...
   Starting OpenShift using container 'origin'
   Waiting for API server to start listening
FAIL
   Error: cannot access master readiness URL https://192.168.99.100:8443/healthz/ready
   Details:
     Last 10 lines of "origin" container log:
     I1017 06:46:24.182774    2045 remote_runtime.go:43] Connecting to runtime service /var/run/dockershim.sock
     W1017 06:46:24.182816    2045 util_unix.go:75] Using "/var/run/dockershim.sock" as endpoint is deprecated, please consider using full url format "unix:///var/run/dockershim.sock".
     INFO: 2018/10/17 06:46:24 dialing to target with scheme: ""
     INFO: 2018/10/17 06:46:24 could not get resolver for scheme: ""
     W1017 06:46:24.182913    2045 util_unix.go:75] Using "/var/run/dockershim.sock" as endpoint is deprecated, please consider using full url format "unix:///var/run/dockershim.sock".
     INFO: 2018/10/17 06:46:24 dialing to target with scheme: ""
     INFO: 2018/10/17 06:46:24 could not get resolver for scheme: ""
     I1017 06:46:24.187796    2045 kuberuntime_manager.go:186] Container runtime docker initialized, version: 1.12.6, apiVersion: 1.24.0
     W1017 06:46:24.189162    2045 probe.go:215] Flexvolume plugin directory at /usr/libexec/kubernetes/kubelet-plugins/volume/exec/ does not exist. Recreating.
     I1017 06:46:24.191723    2045 logs.go:41] http: TLS handshake error from 192.168.99.100:40022: remote error: tls: bad certificate


   Caused By:
     Error: Get https://192.168.99.100:8443/healthz/ready: x509: certificate is valid for 10.0.2.15, 127.0.0.1, 172.17.0.1, 172.30.0.1, 192.168.99.101, not 192.168.99.100

Fix is regenerate SSL/TLS

`UNKNOW how to fix.  Seems recommendation is to start again.  Too bad you loose all your containers and users!`

