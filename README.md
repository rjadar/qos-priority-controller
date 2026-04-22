# Simple QoS Priority Controller Using Ryu

This project implements a basic SDN QoS demo in Ryu where ICMP traffic is given higher priority than TCP traffic using OpenFlow flow rules.

## Problem Statement
Prioritize certain traffic types over others using Software Defined Networking (SDN).

## Objective
Implement QoS by assigning:

- High priority to ICMP traffic (`ping`)
- Low priority to TCP traffic (`iperf`)

## Tools Used
- Ryu controller
- Mininet
- Open vSwitch / OpenFlow 1.3

## Topology
Use a single switch with three hosts:

```bash
sudo mn --topo single,3 --controller=remote
```

## How It Works
The controller listens for `PacketIn` events and:

- Learns source MAC addresses
- Adds a table-miss rule so unmatched packets reach the controller
- Detects IPv4 traffic type
- Installs a high-priority flow for ICMP packets
- Installs a low-priority flow for TCP packets
- Floods unknown destinations until MAC learning is complete

Priority values used:

- ICMP: `100`
- TCP: `10`

## Project File
- `qos_controller.py`

## Execution Steps
1. In WSL, go to the project folder:

```bash
cd /mnt/c/Users/Rohan/Documents/Codex/2026-04-22-https-github-com-shamikamahesh223-lang-qos
```

2. Create and activate the virtual environment if needed:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Start Ryu:

```bash
.venv/bin/ryu-manager qos_controller.py
```

4. Start Mininet in another terminal and make it use OpenFlow 1.3:

```bash
sudo mn --topo single,3 --controller=remote,ip=127.0.0.1,port=6633 --switch ovs,protocols=OpenFlow13
```

5. Test high-priority ICMP traffic:

```bash
mininet> h1 ping -c 4 h2
```

6. Test low-priority TCP traffic:

```bash
mininet> iperf h1 h2
```

7. Check installed flow rules:

```bash
sudo ovs-ofctl -O OpenFlow13 dump-flows s1
```

## Expected Output
- ICMP packets should be matched with priority `100`
- TCP packets should be matched with priority `10`
- Ryu logs should print which traffic got high or low priority

## Suggested Demo Proof
To match the original project submission style, capture screenshots of:

- `ping` output
- `iperf` output
- flow table output
- Ryu controller logs

## Conclusion
This controller demonstrates a simple QoS policy in SDN by dynamically installing different OpenFlow priorities for ICMP and TCP traffic.

## References
- [Ryu Switching Hub Documentation](https://book.ryu-sdn.org/en/html/switching_hub.html)
- [Ryu OpenFlow 1.3 Reference](https://ryu.readthedocs.io/en/stable/ofproto_v1_3_ref.html)
- [Mininet Walkthrough](https://mininet.org/walkthrough/)
