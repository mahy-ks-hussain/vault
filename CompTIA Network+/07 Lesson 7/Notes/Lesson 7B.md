# Dynamic Routing Concepts

## Dynamic Routing Protocols

*Dynamic routing* protocols use algorithms/metrics to create a routing info database that stores info about which networks a router is connected to and which paths should be prioritized. This info can be shared with neighbors; a learned route is one from another router.

### Topology and Metrics

Most algorithms are either *distance vector* (selecting a forwarding path based on the next hop router with the lower hop count to the destination network) or *link state* (building a complete network topology to select optimal paths) or a hybrid. The router maintains info on which route was found by which protocol, and is a separate table than the IP routing table. If a protocol's database contains more than one route to the same destination prefix, a metric is calculated to determine which route is used in the IP routing table based on lowest cost. Algorithm types determine which factors are used to calculate a metric (e.g. number of hops to destination).

### Convergence

*Convergence* is when routers that are using dynamic routing algorithms agree on the network topology. Since routers must be able to adapt to changes (e.g. new networks/routers or interface/link failures), they must communicate changes to other routers to prevent black holes (packet discarded without notification) and loops (forward around network until TTL expiration). In a steady state, all routers share the same topology; the time taken to reach steady state is a measure of routing protocol's convergence performance.

Flapping interfaces frequently change between online and offline, and route flapping refers to a router changing the properties of an advertised route quickly and often. Both can cause problems with convergence.

## Interior vs Exterior Gateway Protocols


