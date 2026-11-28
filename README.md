# Packet-Tracer-Labs
Cisco Packet Tracer Network Topologies and Labs
### Lab 4: Static Routing (Next-Hop IP) & Route Summarization

#### Overview
This lab focuses on designing, configuring, and troubleshooting **manual static routing using next-hop IP addresses** across a large, multi-segment network topology in Cisco Packet Tracer. Because manual static routing requires explicit route entries and grows increasingly complex as a network scales, **route summarization** was applied to streamline routing and improve scalability.

#### Key Challenge
In a large and complex topology configured manually with static routes:
- Adding and maintaining individual prefix entries across routers becomes error-prone and time-consuming.
- Routing tables grow larger, making troubleshooting and path verification harder.

#### Solution & Implementation
- Configured static routes pointing to **next-hop IP addresses** to direct traffic accurately between network segments.
- Implemented **route summarization (route aggregation)** to combine multiple contiguous subnets into a single summary prefix where appropriate.
- Reduced routing table overhead, simplified administrative maintenance, and improved overall routing efficiency.

#### Technologies & Skills Demonstrated
- **Routing:** Manual Static Routing (Next-Hop IP)
- **Optimization & Scalability:** Route Summarization / Route Aggregation
- **Verification & Troubleshooting:** Routing table inspection and end-to-end reachability testing
- **Simulation Tool:** Cisco Packet Tracer
  ![image](image.png)
  - **Router Configurations:** [`static routing next hop sum and deafult route configuration.txt`](static routing next hop sum and deafult route configuration.txt)
