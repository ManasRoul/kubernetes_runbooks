# EKS Runbooks

## Table of Contents
- [Cluster-Level Runbooks](#cluster-level-runbooks)
  - [EKS Cluster Creation & Bootstrap](#eks-cluster-creation--bootstrap)
  - [Cluster Upgrade](#cluster-upgrade)
  - [Cluster Autoscaler Issues](#cluster-autoscaler-issues)
  - [Cluster Authentication Failures](#cluster-authentication-failures)
- [Node-Level Runbooks](#node-level-runbooks)
  - [Node Group Creation & Rotation](#node-group-creation--rotation)
  - [Node Drain & Replacement](#node-drain--replacement)
  - [Node Not Ready / CrashLoop](#node-not-ready--crashloop)
- [Networking & CNI Runbooks](#networking--cni-runbooks)
  - [Pod Networking Issues](#pod-networking-issues)
  - [Ingress / Load Balancer Failures](#ingress--load-balancer-failures)
  - [Cross-Cluster Connectivity](#cross-cluster-connectivity)
- [Storage & Secrets Runbooks](#storage--secrets-runbooks)
  - [EFS/EBS CSI Driver Issues](#efsebs-csi-driver-issues)
  - [ExternalSecrets / SecretStore Failures](#externalsecrets--secretstore-failures)
- [Add-On & Observability Runbooks](#add-on--observability-runbooks)
  - [Core Add-On Failures](#core-add-on-failures)
  - [Logging & Monitoring](#logging--monitoring)
- [Security & Compliance Runbooks](#security--compliance-runbooks)
  - [IAM Role Misconfigurations](#iam-role-misconfigurations)
  - [KMS Encryption Issues](#kms-encryption-issues)
- [Disaster Recovery Playbooks](#disaster-recovery-playbooks)
  - [Cluster Outage](#cluster-outage)
  - [Zone-Level Failover](#zone-level-failover)
- [Performance & Scaling Playbooks](#performance--scaling-playbooks)
  - [Pod Scheduling Failures](#pod-scheduling-failures)
  - [High Error Rate / Latency](#high-error-rate--latency)
- [Pro Tip](#pro-tip-for-each-runbook)

---

# ✅ Cluster-Level Runbooks

## EKS Cluster Creation & Bootstrap
- Create clusters using `eksctl` or Terraform.
- Configure IAM roles and OIDC provider.
- Set up networking (VPC, subnets, security groups).

## Cluster Upgrade
- **Version Upgrade Strategy:** Upgrade control plane first, then node groups.
- **Pre-checks:** Validate API deprecations, check add-on compatibility.
- **Post-upgrade Validation:** Confirm cluster health and workloads.

## Cluster Autoscaler Issues
- Inspect Cluster Autoscaler logs.
- Fix IAM permissions for scaling.
- Scale node groups manually if CA fails.

## Cluster Authentication Failures
- Fix `aws-auth` ConfigMap.
- Restore RBAC roles.
- Use emergency access via `system:masters`.

---

# ✅ Node-Level Runbooks

## Node Group Creation & Rotation
- Update Bottlerocket AMIs.
- Use Brupop or Karpenter workflows.
- Handle stale AMI IDs in Launch Templates.

## Node Drain & Replacement
- Respect PodDisruptionBudgets.
- Handle stuck pods.
- Emergency cordon/uncordon.

## Node Not Ready / CrashLoop
- Check kubelet logs.
- Fix CNI plugin issues.
- Restart node instance.

---

# ✅ Networking & CNI Runbooks

## Pod Networking Issues
- Debug VPC CNI plugin.
- Troubleshoot IP exhaustion.
- Clean up ENIs.

## Ingress / Load Balancer Failures
- Fix ALB/ELB provisioning issues.
- Validate certificates.
- Check DNS propagation.

## Cross-Cluster Connectivity
- Configure VPC peering or Transit Gateway.
- Validate Service Connect.

---

# ✅ Storage & Secrets Runbooks

## EFS/EBS CSI Driver Issues
- Reinstall Helm charts.
- Fix PVC stuck in Pending state.
- Validate IAM/KMS permissions.

## ExternalSecrets / SecretStore Failures
- Troubleshoot AWS Secrets Manager `AccessDenied`.
- Validate KMS key policies.

---

# ✅ Add-On & Observability Runbooks

## Core Add-On Failures
- Metrics Server, Cluster Autoscaler, VPC CNI.
- Restart DaemonSets safely.

## Logging & Monitoring
- Fix CloudWatch agent crashes.
- Investigate Splunk data gaps.

---

# ✅ Security & Compliance Runbooks

## IAM Role Misconfigurations
- Fix IRSA trust policies.
- Assume emergency roles.

## KMS Encryption Issues
- Resolve pod access to encrypted secrets.
- Implement key rotation strategy.

---

# ✅ Disaster Recovery Playbooks

## Cluster Outage
- Restore from Terraform state.
- Recreate node groups.
- Validate etcd snapshot (if self-managed).

## Zone-Level Failover
- Configure Multi-AZ EKS setup.
- DNS failover via Route53.

---

# ✅ Performance & Scaling Playbooks

## Pod Scheduling Failures
- Debug resource requests/limits.
- Tune Cluster Autoscaler.

## High Error Rate / Latency
- Check network throttling.
- Validate firewall/egress proxy (e.g., Palo Alto).

---

# 🔥 Pro Tip for Each Runbook
Include:
- **Symptoms**
- **Root Cause Analysis**
- **Step-by-Step Resolution**
- **Validation Checklist**
- **Escalation Path**
