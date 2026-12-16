# One office network, split up step by step

The network below is made up. I invented it so the terms have somewhere to sit.

## Where I start

A small company, one flat network. Everyone on 192.168.10.0/24: reception, finance, the developers, the guest wifi and the file server. One router to the internet. Nobody designed it, it just grew.

Problems in plain terms:

- A guest on the wifi can reach the file server.
- If one laptop gets infected, nothing slows it down.
- The finance machine and the reception machine are treated the same.

## Step 1: a firewall at the edge

First box: a firewall between the office and the internet.

Stateless firewall - checks each packet on its own against a list of rules. Source, destination, port. Fast, but it has no memory. It cannot tell that a reply belongs to a connection you started.

Stateful firewall - keeps a state table. It knows a connection started from inside, so the reply is allowed back without a rule that opens the port inbound. This is what almost everything does now.

Exam wording I keep seeing: stateful inspection means it remembers the connection. Stateless means it judges each packet alone.

## Step 2: a DMZ

Now the web server that customers hit. It should not sit in the same place as the finance machines.

Put it in a DMZ - its own small network, reachable from the internet, but only allowed to talk to what it needs. If the web server is compromised, the attacker is standing in a small room, not the whole office.

The rule shape is: internet to the DMZ web server on 443 only. DMZ to the internal database on one port only. Nothing else in, nothing else out.

## Step 3: cut the inside up (segmentation)

The flat 192.168.10.0/24 becomes VLANs:

- VLAN 10 - staff
- VLAN 20 - finance
- VLAN 30 - guest wifi
- VLAN 40 - servers

Rules between them:

- guest to internet only, nothing internal
- staff to servers on the app ports only
- finance to its own server and out; staff cannot reach finance

That is segmentation: same building, separate rooms, and a door policy.

Why the exam cares: segmentation limits lateral movement. Malware on a reception PC spreads through a flat network. In a segmented one it is stuck in VLAN 10.

## Step 4: the firewall is not enough for web traffic

A network firewall looks at addresses and ports. It does not understand HTTP.

A WAF (web application firewall) reads the actual request. It can block a SQL injection string or a known bad payload pattern in a form post.

So the network firewall answers who can talk to whom, and the WAF answers whether this request is trying to break the app. They sit next to each other, not instead of each other.

## Step 5: stop trusting the inside

Everything above still assumes inside means safe. That is the perimeter idea, and it is the thing zero trust throws out.

Zero trust: never trust, always verify. Every request is checked on its own, whoever it comes from and wherever it starts. Being on the office wifi gives you nothing by itself.

What it looks like in this office:

- every user authenticates to each app, not just to the network
- MFA, plus device checks such as is the laptop patched and enrolled
- least privilege: finance reaches the finance app, reception does not, even on the same VLAN
- the inside traffic is logged and checked too, not only the edge

The phrase to remember: assume breach. Design as if something inside is already compromised.

## Step 6: who is allowed on the wire (NAC)

NAC is network access control. Before a device gets on the network it is checked.

Here a contractor laptop plugs into a switch port. NAC checks the device: is it a company machine, is it patched, does it have the agent. If not, it lands in a quarantine VLAN with internet access and nothing else.

Guest phones work the same way. They go to the guest VLAN and never see the internal ranges.

## Step 7: remote people (VPN)

Staff working from home need the finance app.

A VPN is an encrypted tunnel from the laptop to the office. The traffic is protected on the way, so a stranger on the home wifi cannot read it, and the laptop gets an address as if it were inside.

The exam distinction: a VPN protects the tunnel, it does not decide what you can do once you are inside. Segmentation and least privilege still do that. Treating VPN in as trusted is the old perimeter thinking again.

Remote access is the general term. A VPN is one way, a remote desktop gateway is another. What matters is that it is authenticated and encrypted.

## What I want to remember for the exam

- Stateful firewall remembers connections, stateless judges packets alone.
- WAF is application layer, network firewall is addresses and ports.
- DMZ keeps public-facing services away from internal ones.
- Segmentation limits lateral movement.
- Zero trust verifies every request and assumes breach.
- NAC checks the device before it joins.
- VPN is an encrypted tunnel, not a permission slip.
