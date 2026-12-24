3-Node High-Availability & Hardened Kubernetes (K3s) Homelab

A multi-node Kubernetes cluster built on Ubuntu 26.04.1 LTS (ARM64) virtual machines using UTM on Apple Silicon, featuring declarative YAML deployments, zero-downtime rolling updates, automated node failover testing, and Red-to-Blue network security hardening validated from Kali Linux.

1. Cluster Architecture & Node Topology


Node Hostname	Role	OS / Architecture	IP Address	Key Services
msa-serv
	Control Plane (Master)	Ubuntu 26.04.1 ARM64	192.168.64.6	K3s API Server (6443), etcd, Scheduler, Kubelet
k8s-worker-1
	Worker Node	Ubuntu 26.04.1 ARM64	192.168.64.7	k3s-agent, containerd, Flannel VXLAN, kube-proxy
k8s-worker-2
	Worker Node	Ubuntu 26.04.1 ARM64	192.168.64.8	k3s-agent, containerd, Flannel VXLAN, kube-proxy
kali
	Security Audit Node	Kali Linux ARM64	192.168.64.x	nmap, curl (External Red-Team Validation)

1. Cluster Architecture & Node TopologyExport to Sheets
• Pod Overlay CIDR: 10.42.0.0/16 (Flannel VXLAN)
• Service ClusterIP CIDR: 10.43.0.0/16
• Exposed Application Endpoint: NodePort 30800 (http://192.168.64.6:30800)

2. Declarative Workloads & Zero-Downtime Rolling Updates

Workloads are defined declaratively rather than imperatively to support version control and reproducible deployments:
• deployment.yaml: Deploys 3 replicas of nginx with explicit CPU/memory requests and limits, configured with RollingUpdate (maxSurge: 1, maxUnavailable: 0) to ensure zero dropped requests during image upgrades.
• service.yaml: Exposes the deployment across all cluster nodes on a pinned NodePort (30800).

Validated Lifecycle Operations

1. Zero-Downtime Upgrade & Rollback: Upgraded container images (nginx:1.25-alpine → nginx:1.27-alpine) using kubectl apply and verified sequential pod replacement via kubectl rollout status and kubectl rollout undo.
2. Automated Self-Healing (Node Failover): Simulated an unexpected hardware power loss on k8s-worker-2 (192.168.64.8). After the 40-second heartbeat timeout (NotReady) and default pod eviction grace period, Kubernetes automatically rescheduled the lost replica onto k8s-worker-1 (192.168.64.7) to maintain full 3/3 availability, then rebalanced cleanly after k8s-worker-2 rejoined.

3. Red-to-Blue Security Hardening & Verification

An external reconnaissance and API audit was conducted from Kali Linux (nmap -sV -p- and unauthenticated curl probes) to identify exposed cluster attack surfaces and apply defense-in-depth controls:

Port / Endpoint	Service	Pre-Hardening State	Hardening Control Applied	Post-Hardening State (nmap from Kali)
22/tcp
	OpenSSH	open to subnet	UFW restricted strictly to admin host (192.168.64.1)	filtered
6443/tcp
	K8s API Server	open (Auth: 403 Forbidden)	UFW restricted to cluster nodes (192.168.64.6–.8)	filtered
10250/tcp
	Kubelet API	open (Auth: Unauthorized)	UFW restricted to cluster nodes (192.168.64.6–.8)	filtered
80/tcp & 443/tcp
	Traefik Ingress	open via svclb-traefik	Scaled unused Traefik deployment to 0 & patched to ClusterIP	filtered
30800/tcp
	web-app-svc	open (nginx)	Explicitly permitted in UFW as public app entry point	open (Intended)

3. Red-to-Blue Security Hardening & VerificationExport to Sheets

4. Repository Structure

Show Code
Download diagram SVG
