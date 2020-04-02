# Scaling and recommended Hardware
## Recommended hardware for running mm per node
* mm scales by threads so more cores are better
* 8GB RAM is enough
* Disk space is not so important - 10GB is a good start
* 1GB/s network adapter 

## Network
The bandwidth requirements are quite tunable both on client and server, but server downstream to clients bandwidth will be one of the largest constraints on the system. If you have 1Gbit on your nodes, the number of users should not exceed ~600 per server node, and this can be run without a problem on a modern 8 core server. If you have higher bandwidth per node, the numbers can be scaled up linearly (2Gbit/16core/1200 users). Note that this is concurrent users, so if you anticipate ~10000 concurrent users, scale it according to these numbers.

## Example calculation
### 1 Server
* 4 cores - 8 threads: 
* 8 x 500 = 4000 consumers  / server node
* **Each room limited to 1 thread => max 500 consumers / room**
* Bandwidth: (2000 audio consumers x 50Kbps + 2000 video consumers x 200Kbps (low quality- 320x240 vp8) 
= 100 Mbps + 400 Mbps = 500 Mbps 
* 1 Gbit/s connection should be enough
* for higher quality video you need more than 1Gbit/s
### Consumer:
* Streams that are consumed by participants
* e.g. max 250 students consuming audio + video stream from 1 lecturer (2 streams x 250 students = 500 consumers) per room
### Bandwidth:
* Configurable: max bandwidth per participant in server config
* Lowest video bandwidth is around 160Kbps (240p)
* Typical acceptable good video bandwidth is around 800Kbps (720p)
* Possibility to activate Simulcast / SVC to provide different clients with different bandwidths
## Scaling
You can setup more than 1 server with same configuration and load balance with HA-proxy:
https://github.com/havfo/multiparty-meeting/blob/master/HAproxy.md
This will scale linearly. Limitation for 1 room max 500 consumers still exists.

### Limitations
At the moment each hosted room is limited to one thread somewhere on one server node. A thread can handle around 500 "consumers". You can fine tune max number of active streams in same room by setting lastN parameter in server/config/config.js - this is then globally for whole server installation. Clients can override this in advanced settings locally.
The "500 consumers per room"-limitation will be gone soon when branch **[feat-server-scaling](https://github.com/havfo/multiparty-meeting/tree/feat-server-scaling)** is ready.

There is heavy development for separating signal/control part from media part (branch **[feat-media-node](https://github.com/havfo/multiparty-meeting/tree/feat-media-node)** ) when this is ready you can fire up several media nodes completely separated from signal/control. For multi-tenant you can install one server node (or more for redundancy) per tenant with separate configurations/domains and share all media nodes across tenants.
