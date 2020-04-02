# Scaling and recommended Hardware
## Recommended hardware for running mm per node
* mm scales by threads so more cores are better
* 8GB RAM is enough
* Disk space is not so important - 10GB is a good start
* 1GB/s network adapter 

## Network
The bandwidth requirements are quite tunable both on client and server, but server downstream to clients bandwidth
will anyway be one of the largest constraints on the system. If you have 1Gbit on your nodes, the number of users
should not exceed ~600 per server node, and this can be run without a problem on a modern 8 core server. If you have higher bandwidth per node, the numbers can be scaled up linearly (2Gbit/16core/1200 users). Note that
this is concurrent users, so if you anticipate ~10000 concurrent users, scale it according to these numbers.

## Scaling
You can setup more than 1 server with same configuration and load balance with HA-proxy:
https://github.com/havfo/multiparty-meeting/blob/master/HAproxy.md

### Limitations
At the moment each hosted room is limited to one thread somewhere on one server node. A thread can handle around 500 "consumers" - that are streams that are consumed by participants in a room. For example a class room with max 250 pupils consuming 1 audio and 1 video stream from 1 teacher. If there are 2 teachers with audio/video than the limit will be 125 audio-/video-muted pupils. You can fine tune max number of active streams at the same time by setting lastN parameter in server/config/config.js - this is then globally for whole server installation. Clients can override this i advanced settings locally.
The limitation for one room 500 consumers will be fixed soon when branch **[feat-server-scaling](https://github.com/havfo/multiparty-meeting/tree/feat-server-scaling)** is finished.

There is heavy development for separating signalling part from media part (branch **[feat-media-node](https://github.com/havfo/multiparty-meeting/tree/feat-media-node)** ) when tha is ready then you can fire up several media node completely separated from signalling. For multi-tenant you can install one server node (or more for redundancy)  per tenant with separate configuration/domain but share all media nodes. 
