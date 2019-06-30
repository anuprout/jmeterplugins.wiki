Welcome to the jmeterplugins wiki!

# **AzureMonitorBackendListener:**

![AzureMonitorBackendListener - screen shot](https://photos.google.com/photo/AF1QipOQ5FcQFvzeyjxZvZyiU50PD_GROBcd9bjOJVz8)

## **properties :**
Add the below properties in <Jmeter_Home>/bin/jmeter.properties file in case you want to override the default values.

_backend_azuremonitor.metrics_send_interval_ (default 5 seconds) <br>
_backend_azuremonitor.connection_timeout_ (default 1000 ms) <br>
_backend_azuremonitor.socket_timeout_ (default 3000 ms <br>
_backend_azuremonitor.connection_request_timeout_ (default 30000 ms) <br>

## performance considerations:
SocketTimeout Exception :  If you get socket time out exception, it means the azure monitor is responding slow. In that case increase the value for _backend_azuremonitor.socket_timeout_ property.

High CPU & Memory consumption:  If the Jmeter host machine shows more resource utilization, then reduce the sampling rate by increasing the value for _backend_azuremonitor.metrics_send_interval_.