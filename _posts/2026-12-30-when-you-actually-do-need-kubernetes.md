---
layout: post
title: "When you actually do need Kubernetes"
description: "A sequel to 'You probably don't need Kubernetes (yet)' - the concrete breaking points that justify Kubernetes, what the move costs, and a checklist for telling real need from resume-driven development."
date: 2026-12-30
tags: [kubernetes, aws, devops]
---

**TL;DR:** Kubernetes rarely becomes necessary because of raw traffic. It becomes necessary when service topology, team structure, scheduling needs, or operational control make simpler container platforms more expensive than the complexity they were avoiding. You gain a powerful platform API and pay for it with upgrades, RBAC, networking, storage, observability, and on-call skill. Use concrete breaking points, not hype, to make the call.

In February I argued that you probably don't need Kubernetes yet; I still believe that. ECS and other boring managed container platforms can take you much further than the industry admits, and reaching for a Helm chart on day one is pretty much just resume-driven development.

But that post ended with a hand-wave: adopt Kubernetes when you hit real breaking points. What are they? Ironically, confronting the complexity myself has made me more skeptical of default Kubernetes - and more precise about when it earns its keep.

## Traffic Is the Wrong Signal

Request volume is the weakest reason to adopt Kubernetes. A stateless API behind a load balancer can scale horizontally without a cluster-wide scheduler, a service mesh or a custom resource definition. If your only problem is "more traffic", managed containers plus autoscaling are still the perfect, boring answer.

The real trigger is coordination. Kubernetes starts making sense when your system has enough moving parts that a common control plane is cheaper than stitching together special cases.

## The Breaking Points That Actually Matter

- Dozens of services in your topology need consistent discovery, deployment patterns and network policy. ECS can do pieces of this, but the glue becomes its own product.
- Multiple teams need to deploy independently without sharing one fragile pipeline. Namespaces, RBAC, admission controls and GitOps give you a platform boundary instead of a Slack thread.
- The shape of your workload - batch jobs, GPU workloads, stateful services or custom scheduling rules stop fitting the simple "run this web container forever" model.
- You need operators and CRDs because your infrastructure itself wants an API. Think `cert-manager` for certificates, CloudNativePG for Postgres, or Argo CD for declarative delivery.

This is why I now think of Kubernetes less as a scaling tool and more as an organizational scaling tool. You are not buying replicas. You are buying a platform contract.

## What the Move Costs

My homelab made that cost concrete for me. Mine is a small kubeadm build on Proxmox, and before the applications even mattered, I was already making platform decisions: VM topology, container runtime, network routing, persistent storage, backups and memory budgets.

On a 16 GB host, every platform component is a trade-off. Add observability, identity, ingress, database operators and backup tooling, and the platform starts competing with the applications it exists to run. Even simple questions become architectural ones: where does state live, how is it restored, who can change networking, and what breaks during an upgrade?

In production, multiply that by scale, SLAs, security reviews and on-call rotations. The bill is not just compute. The bill is operational attention.

## A Readiness Smell Test

```markdown
Score one point for each honest yes:

[ ] More than one team needs independent deploys and ownership boundaries.
[ ] Service-to-service network policy is a requirement, not a nice-to-have.
[ ] Workloads need custom scheduling, batch execution, GPUs or stateful orchestration.
[ ] Operators or CRDs would replace real operational work, not just look cool.
[ ] Someone can own cluster upgrades, security patches, backup restore tests and on-call.

0-1: stay boring.
2-3: consider managed Kubernetes or reduce the complexity first.
4-5: Kubernetes is probably earning its keep.
```

Treat this as a smell test, not math. The point is to force the real question: what operational problem disappears because Kubernetes exists?

## Cross the Line Deliberately

If Kubernetes is justified, still don't make it harder than necessary. Use a managed control plane like EKS unless you have a very specific reason not to. Move one stateless service first. Keep the platform minimal, write down ownership rules, and measure the operational burden honestly.

Kubernetes is worth it when you need its control and extensibility enough to pay its operating cost. Until then, boring architecture is absolutely the way to go and not a lack of ambition.
