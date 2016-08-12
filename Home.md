# Configuring eshare

eshare requires a configuration file `peers.cfg` in its working folder which contains configuration variables including the list of peers (connection endpoints), their service/transfer ports and a human friendly hostname to identify them.

A simple configuration file follows

    # This is a comment
    local_service_port = 66
    local_transfer_port = 67
    peer = 192.168.1.3/68/69 Albert's pc
    peer = 192.168.1.8/167/169 Max laptop
    default_download_path = C:\Users\Alex\Desktop

Two ports need to be available on the local machine:

* a service port used to communicate service data, authenticate transfers and coordinate with the other peers
* a transfer port used to manage multiple data transfers

The two ports must be distinct. Every `peer` line identifies a LAN endpoint in the format

    peer = endpoint_ip/service_port/transfer_port friendly_hostname

The default download path is specified via `default_download_path`.