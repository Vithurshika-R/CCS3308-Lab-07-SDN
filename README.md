# CCS3308-Lab-07-SDN
CCS3308 Lab Sheet 7 – SDN and Virtual Networks using Mininet, Open vSwitch, and Ryu. Includes network design, flow rules, link-failure testing, and Ryu source-code analysis.
# CCS3308 Lab Sheet 7 – SDN and Virtual Networks

## 1. Introduction

This repository contains the practical work completed for **CCS3308 – Virtualization and Containers, Lab Sheet 7: SDN and Virtual Networks**.

The practical work demonstrates Software-Defined Networking (SDN) using **Mininet, Open vSwitch, Ryu, and OpenFlow 1.3**.

## 2. Tools Used

* Mininet
* Open vSwitch
* Ryu SDN Framework
* OpenFlow 1.3
* `ovs-ofctl`
* Ubuntu Linux

## 3. Network Topology

A three-switch linear topology was created:

```text
h1 --- s1 --- s2 --- s3 --- h3
              |
              h2
```

The hosts used the following IP addresses:

| Host | IP Address |
| ---- | ---------- |
| h1   | 10.0.0.1   |
| h2   | 10.0.0.2   |
| h3   | 10.0.0.3   |

The switches were configured to use **OpenFlow 1.3** and connected to the Ryu controller at `127.0.0.1:6633`.

## 4. Network Connectivity Verification

The Mininet `pingall` command was used to verify connectivity between all hosts.

### Expected Outcome

```text
*** Results: 0% dropped (6/6 received)
```

This confirmed that all hosts could communicate successfully through the SDN topology.

## 5. Mininet Topology Verification

The `nodes` and `net` commands were used to verify the nodes and links in the topology.

The topology contained:

* Controller: `c0`
* Hosts: `h1`, `h2`, `h3`
* Switches: `s1`, `s2`, `s3`

## 6. OpenFlow Flow Tables

The flow tables were inspected using:

```bash
sudo ovs-ofctl -O OpenFlow13 dump-flows s1
sudo ovs-ofctl -O OpenFlow13 dump-flows s2
sudo ovs-ofctl -O OpenFlow13 dump-flows s3
```

The output confirmed that the switches were connected to the Ryu controller and contained OpenFlow rules.

## 7. Traffic Blocking Test

Connectivity between `h1` and `h2` was first tested successfully.

A blocking rule was then added to `s1`:

```bash
sudo ovs-ofctl -O OpenFlow13 add-flow s1 "priority=100,ip,nw_src=10.0.0.1,nw_dst=10.0.0.2,action=drop"
```

The flow table showed:

```text
priority=100,ip,nw_src=10.0.0.1,nw_dst=10.0.0.2 actions=drop
```

After installing the rule, traffic from `h1` to `h2` was blocked.

The rule was subsequently removed using:

```bash
sudo ovs-ofctl -O OpenFlow13 del-flows s1 "ip,nw_src=10.0.0.1,nw_dst=10.0.0.2"
```

Connectivity was restored and `h1` could communicate with `h2` again.

## 8. Link Failure Test

The link between `s1` and `s2` was intentionally disabled:

```text
mininet> link s1 s2 down
```

The following results were observed:

* `h1 → h2`: failed
* `h1 → h3`: failed
* `h2 → h3`: successful

This occurred because `h1` was connected to `s1`, while communication from `s1` to the other switches required the `s1–s2` link.

The link was then restored:

```text
mininet> link s1 s2 up
```

A final `pingall` returned:

```text
*** Results: 0% dropped (6/6 received)
```

Therefore, network connectivity was successfully restored.

## 9. Ryu Source Code Analysis

The Ryu `simple_switch_13.py` source code was located using:

```bash
python3 -c "import ryu.app.simple_switch_13 as m; print(m.__file__)"
```

The source contains an `add_flow()` method and a `_packet_in_handler()` method.

### Explanation

When a packet arrives at the switch for the first time and there is no matching flow rule, the switch sends a `Packet-In` message to the Ryu controller. The `_packet_in_handler()` processes the packet and learns the source MAC address and the corresponding switch port. Ryu then determines the appropriate output port and uses `add_flow()` to install a forwarding rule in the switch. Subsequent packets matching the installed rule can be forwarded directly by the switch without generating another `Packet-In` message to the controller.

## 10. Screenshots

Practical evidence for the lab is available in the [`screenshots`](./screenshots/) folder.

The screenshots include evidence of:

* Network connectivity using `pingall`
* Mininet nodes and network links
* OpenFlow flow tables for `s1`, `s2`, and `s3`
* Successful and blocked host communication
* The `drop` flow rule
* Restored connectivity
* Link failure and recovery
* Ryu source code containing `add_flow()` and `_packet_in_handler()`

## 11. Conclusion

The laboratory successfully demonstrated the basic operation of an SDN environment using Mininet, Open vSwitch, and Ryu. Network connectivity, OpenFlow flow-table inspection, manual traffic filtering, link failure, link recovery, and Ryu controller source-code behaviour were successfully examined.
