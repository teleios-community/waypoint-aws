# 0. Move Waypoint from ECS to Kubernetes

Date: 2026-10-26
Status: Accepted

## Context

Trecho has won the concession to run terminals in three more states: Kaduna, Edo and Akwa Ibom. Two things change for Waypoint when they open.

**More traffic, in sharper peaks.** We expect about three times today's requests. They don't arrive evenly. There is a peak every Friday evening, and a much larger one in December when much of the country travels home. Between peaks the load is a fraction of that.

**A promise we can be held to.** The agreement with the partner coach operators says departures and ticketing are available 99.0% of the time, measured each month, and it lets the operators hold us to it. Until now availability was something we hoped for. We have set ourselves an internal objective of 99.5%, so that we find out we are in trouble before we break the agreement.

Where we are today:

- Waypoint's front end and API run on Amazon ECS on Fargate, in one cluster, each scaling between one and three tasks behind an Application Load Balancer. The database is Amazon RDS for PostgreSQL on private subnets. All of it is in Terraform, and since the Friday outage the only road to production is the pipeline, with a staging step and an approval.
- We can't answer three questions the operators' auditors will ask. What happens to passengers when the machine under a replica is patched? What happens during a deploy at a busy hour? What happens when one copy of the API dies? On Fargate the platform handles the machines for us, and that is the difficulty: AWS patches and replaces the hosts under our tasks on its own schedule, we can't cause that on purpose, so we can't measure it, and we have nothing to show except that it has been fine so far.
- The security groups already limit the database to the API, but each new service needs its own security groups and a Terraform change in a different place from the service itself. Security has asked for every rule about who may talk to whom to live next to the service it protects, and to be reviewed with it.
- ECS keeps at least one task of each service running, so we pay through the night for capacity nobody uses, and the Friday peak still waits while new tasks start.
- The terminal services (hall screens, ticket counters, bay displays) already run on Kubernetes. So the platform team operates one Kubernetes cluster and one ECS cluster, with two sets of deployment tooling and two sets of habits when something breaks at 05:40.
- Boarding alerts are planned for the December rush. They add background services that do no web serving at all.

The team is small. Whatever we choose, the same few people build it, are on call for it, and answer to finance for what it costs.

## Options considered

### 1. Stay on ECS, and configure it for availability

Keep the platform. Set a minimum of two tasks per service spread across Availability Zones, write target-tracking scaling for the Friday peak, and use rolling deployments with the deployment circuit breaker.

- **Good at:** the least work and the least to operate. No nodes, no upgrades, no cluster add-ons. It would very probably carry three times the traffic. It stays the cheapest option while traffic is low, and nobody has to learn anything new.
- **Costs:** only part of the three questions gets answered. We can stop a task and watch, and the minimum healthy percent says how many may be down during a deploy. But the machine under a task belongs to AWS: Fargate retires and replaces tasks for patching on its own schedule, with a notice, and we can't cause that on purpose to measure it, so "we stay up through maintenance" remains a belief. The rules about who may talk to whom stay spread across security groups. We keep two platforms.

### 2. Put Waypoint on the existing terminal-services cluster

We already run a cluster. Add namespaces for Waypoint and deploy there.

- **Good at:** nothing new to build or pay for, and one platform at last. The team's Kubernetes experience is on that cluster.
- **Costs:** it puts the passenger app in the same failure domain as the terminals. One bad release there took Jibowu's counters and screens down for a morning. A cluster upgrade or a noisy neighbour would then touch both the terminals and the product the operators' agreement measures. The cluster was sized for the terminals, not for a December peak.

### 3. A managed Kubernetes cluster for Waypoint, on AWS (Amazon EKS)

A new cluster that runs Waypoint and nothing else, with a managed control plane, in the account and VPC we already have.

- **Good at:** every disruption the agreement cares about becomes something we can state, cause and measure: a pod dying, a node drained for patching, a deploy under load. We can say in code how many copies must stay up and let the platform enforce it. Network rules can say exactly who may talk to the database. Scaling out for Friday and back afterwards is a rule in the repository. It is the same tooling and the same habits as terminal services, without sharing their failures. Background services fit without a second way of running things.
- **Costs:** we take on work that ECS and Fargate did for us: cluster and node upgrades, the gateway that lets traffic in, certificates, autoscaling, access control for the cluster itself. Nodes are billed every hour whether or not anyone is travelling, and EKS also charges for the control plane by the hour, so the bill has a higher floor. There is far more to configure, and so far more to get wrong. A managed control plane still leaves the nodes, and everything on them, to us.

### 4. Virtual machines behind a load balancer

Considered briefly. It gives full control and adds every job the other options do for us: placement, restarts, rollouts, scaling. We would be writing a worse orchestrator by hand. Not taken further.

## Decision

Waypoint moves to its own managed Kubernetes cluster on AWS (option 3) before the new terminals open. The cluster is created by Terraform and Waypoint is deployed to it by the existing pipeline, never by hand. Traffic enters through the Gateway API: ingress-nginx was retired in March 2026 and we won't start a new cluster on it. It is built and proven on a local cluster first, and the ECS services are switched off only when the measured tests pass on the new one.

The platform team writes the cluster specification (PLAT-190). This record is why; that document is what.

## Consequences

**What gets easier**

- We can put numbers in front of the operators: requests failed while a pod was deleted, while a node was drained, while a release went out. The tests can be repeated before every December.
- The same deployment tooling, the same commands and the same instincts as the terminal services. One thing to be good at.
- New kinds of workload (queue workers, scheduled jobs) have an obvious home.

**What gets harder**

- **We own much more.** Kubernetes versions, node images, the gateway, certificate renewal and cluster access are now ours to keep current. If nobody is given time for upgrades, this decision makes Waypoint less reliable, not more. We accept that as a standing cost, and it goes in the team's plan like any other work.
- **It costs more at rest.** Finance should expect a higher monthly bill than ECS at today's traffic. Scaling in after the peak limits it but can't remove it. Development clusters must be destroyed when not in use, and the bill is reviewed after the first full month.
- **More can go wrong, and on call needs to know more.** Everyone on the rota needs enough Kubernetes to diagnose a pod that won't start or a route that isn't attached. The bad release at Jibowu showed how much there is to check, and what a morning looks like when it wasn't checked.
- **The cluster is a new thing to secure.** Its API endpoint, who may log in to it and what the pipeline's identity may do all need deciding and reviewing. Security signs off the specification before anything is built in AWS.

**What we would watch for**

- The monthly cost against the ECS bill for the same traffic.
- Whether the measured availability is better than before. If, after two quarters, we are not meeting 99.5% or the upkeep is crowding out other work, this decision is reviewed, and going back to option 1, with services spread across zones, is the first alternative.
- Whether upgrades are happening on schedule. A cluster two versions behind is a sign that the cost in the first bullet above was underestimated.

**What this record does not decide**

Where the database runs once Waypoint is on the cluster, and how many clusters or regions we need in the long run. Each deserves its own record when the time comes.
