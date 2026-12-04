# Amazon EKS Kubernetes Upgrade: 1.35 → 1.36

![AWS](https://img.shields.io/badge/AWS-EKS-orange)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.35%20→%201.36-326CE5)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC)
![Platform](https://img.shields.io/badge/Platform-DevOps-blue)
![Status](https://img.shields.io/badge/Status-Documented-success)

## Overview

This repository documents an end-to-end Amazon Elastic Kubernetes Service (EKS) upgrade from Kubernetes **1.35 to 1.36**.

The upgrade follows the recommended sequence:

1. Pre-upgrade health checks.
2. Upgrade EKS control plane.
3. Upgrade EKS managed add-ons.
4. Upgrade managed worker node groups.
5. Upgrade self-managed nodes (if applicable).
6. Validate cluster and application health.

### Architecture

```text
                 AWS Cloud
                     |
             Amazon EKS Cluster
                     |
          Kubernetes Control Plane
                 v1.36
                     |
          -----------------------
          |          |          |
       kube-proxy  VPC CNI   CoreDNS
          v1.36    Updated   Updated
                     |
             Worker Node Groups
                     |
              Kubernetes 1.36
                     |
          -----------------------
          |          |          |
        Pods       Services    Ingress
                     |
                Applications
                     |
               Argo CD / GitOps
```

## 1. Prerequisites

### Required tools

- AWS CLI v2
- kubectl
- Terraform
- jq
- Git

Verify installations:

```bash
aws --version
kubectl version --client
terraform version
jq --version
git --version
```

### Configure AWS credentials

```bash
aws configure
```

Verify AWS authentication:

```bash
aws sts get-caller-identity
```

### Set environment variables

Replace these values with your cluster details.

```bash
export AWS_REGION="us-east-1"
export CLUSTER_NAME="chandra"
export TARGET_VERSION="1.36"
```

Get the current cluster version:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.version" \
  --output text
```

Expected starting version:

```text
1.35
```

Check whether the target version is available:

```bash
aws eks describe-cluster-versions \
  --region "$AWS_REGION" \
  --query "clusters[?clusterVersion=='1.36']"
```

**Important:** EKS control-plane upgrades are performed one Kubernetes minor version at a time. If your cluster is older than 1.35, upgrade through each intermediate minor version.

## 2. Pre-Upgrade Health Checks

Never upgrade a production cluster without checking its current health.

### 2.1 Check cluster status

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Name:name,Version:version,Status:status,PlatformVersion:platformVersion}"
```

Expected status:

```text
ACTIVE
```

### 2.2 Check Kubernetes nodes

```bash
kubectl get nodes -o wide
```

Check node readiness:

```bash
kubectl get nodes
```

All worker nodes should be `Ready`.

### 2.3 Check running workloads

```bash
kubectl get pods -A
```

Find pods that are not Running or Completed:

```bash
kubectl get pods -A | grep -Ev 'Running|Completed'
```

Investigate any failures before proceeding.

### 2.4 Check deployments

```bash
kubectl get deployments -A
```

Check services:

```bash
kubectl get services -A
```

Check ingress:

```bash
kubectl get ingress -A
```

### 2.5 Check PodDisruptionBudgets

```bash
kubectl get pdb -A
```

Inspect individual PDBs:

```bash
kubectl describe pdb -A
```

Verify that worker nodes can be drained without violating workload availability.

### 2.6 Check EKS add-ons

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Check installed versions:

```bash
for ADDON in kube-proxy vpc-cni coredns; do
  echo "Checking $ADDON"

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addon.{Name:addonName,Version:addonVersion,Status:status}" \
    --output table 2>/dev/null || true
done
```

Note whether an add-on is AWS-managed or self-managed.

### 2.7 Check deprecated Kubernetes APIs

Review EKS cluster insights:

```bash
aws eks list-insights \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Check API Priority and Fairness resources:

```bash
kubectl get flowschemas
kubectl get prioritylevelconfigurations
```

Review manifests for deprecated API versions before upgrading.

Also review EKS upgrade insights in the AWS Console.

### 2.8 Backup cluster resources

Create a backup directory:

```bash
mkdir -p eks-backup
```

Export Kubernetes resources:

```bash
kubectl get deployments -A -o yaml \
  > eks-backup/deployments.yaml

kubectl get services -A -o yaml \
  > eks-backup/services.yaml

kubectl get configmaps -A -o yaml \
  > eks-backup/configmaps.yaml

kubectl get ingress -A -o yaml \
  > eks-backup/ingress.yaml

kubectl get pdb -A -o yaml \
  > eks-backup/pdb.yaml

kubectl get pvc -A -o yaml \
  > eks-backup/pvc.yaml
```

Save EKS cluster configuration:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  > eks-backup/cluster.json
```

Save node group configuration:

```bash
aws eks list-nodegroups \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  > eks-backup/nodegroups.json
```

For production, also verify EBS snapshots, RDS backups, secrets, and external configuration are protected. Kubernetes YAML exports are not a complete backup of persistent application data.

## 3. Upgrade EKS Control Plane

The control plane must be upgraded before worker nodes.

### 3.1 Initiate control-plane upgrade

```bash
aws eks update-cluster-version \
  --name "$CLUSTER_NAME" \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"
```

This command returns an update ID.

### 3.2 Monitor upgrade status

```bash
watch -n 30 \
  "aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query cluster.status \
  --output text"
```

Alternatively:

```bash
aws eks wait cluster-active \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

### 3.3 Check final control-plane version

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}"
```

Expected result:

```text
Version: 1.36
Status: ACTIVE
```

### 3.4 Verify kubectl connectivity

```bash
aws eks update-kubeconfig \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

```bash
kubectl get nodes
```

**Note:** Existing worker nodes can continue serving workloads during the control-plane upgrade. Brief Kubernetes API interruptions may occur. Monitor workloads and API connectivity throughout the operation.

## 4. Upgrade EKS Managed Add-ons

After the control plane reaches 1.36, upgrade compatible add-ons.

The main add-ons are:

| Add-on | Responsibility |
|---|---|
| kube-proxy | Kubernetes service networking |
| vpc-cni | Pod networking and IP allocation |
| coredns | Internal cluster DNS |

### 4.1 Discover compatible add-on versions

Do not blindly use old hardcoded build numbers.

Run:

```bash
for ADDON in kube-proxy vpc-cni coredns; do

  echo "Available versions for $ADDON"

  aws eks describe-addon-versions \
    --kubernetes-version "$TARGET_VERSION" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addons[].addonVersions[].{Version:addonVersion,Default:compatibilities[0].defaultVersion}" \
    --output table

done
```

Review the available versions and select a compatible recommended version.

### 4.2 Backup current add-on configuration

```bash
mkdir -p eks-backup/addons

for ADDON in kube-proxy vpc-cni coredns; do

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    > "eks-backup/addons/${ADDON}.json" 2>/dev/null || true

done
```

Also save the current Kubernetes resources:

```bash
kubectl get daemonset aws-node -n kube-system -o yaml \
  > eks-backup/addons/vpc-cni.yaml

kubectl get daemonset kube-proxy -n kube-system -o yaml \
  > eks-backup/addons/kube-proxy.yaml

kubectl get deployment coredns -n kube-system -o yaml \
  > eks-backup/addons/coredns.yaml

kubectl get configmap coredns -n kube-system -o yaml \
  > eks-backup/addons/coredns-configmap.yaml
```

### 4.3 Update kube-proxy

Set the version after checking compatibility:

```bash
export KUBE_PROXY_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name kube-proxy \
  --addon-version "$KUBE_PROXY_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 4.4 Update VPC CNI

Set the compatible version:

```bash
export VPC_CNI_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name vpc-cni \
  --addon-version "$VPC_CNI_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

Check VPC CNI pods:

```bash
kubectl get pods -n kube-system -l k8s-app=aws-node
```

### 4.5 Update CoreDNS

Set the compatible version:

```bash
export COREDNS_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name coredns \
  --addon-version "$COREDNS_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 4.6 Wait for add-ons

```bash
for ADDON in kube-proxy vpc-cni coredns; do

  echo "Waiting for $ADDON"

  aws eks wait addon-active \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION"

done
```

Verify:

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

```bash
kubectl get pods -n kube-system
```

**Important:** `PRESERVE` is appropriate when you want to retain existing custom add-on settings. Review the add-on configuration schema and any conflicts before updating. Use `OVERWRITE` only when you have intentionally chosen to replace conflicting settings with AWS defaults.

## 5. Upgrade Managed Node Groups

After the control plane and add-ons are updated, upgrade the managed node groups.

### 5.1 List node groups

```bash
aws eks list-nodegroups \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Example:

```text
ng-3bc4a5c
```

### 5.2 Set node group name

```bash
export NODEGROUP_NAME="ng-3bc4a5c"
```

### 5.3 Check current node group configuration

```bash
aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --query "nodegroup.{Name:nodegroupName,Version:version,Status:status,DesiredSize:scalingConfig.desiredSize,MinSize:scalingConfig.minSize,MaxSize:scalingConfig.maxSize}"
```

### 5.4 Upgrade node group

```bash
aws eks update-nodegroup-version \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"
```

For a node group using a custom AMI through a launch template, follow the custom AMI and launch-template update procedure instead. Do not pass `--kubernetes-version` when the launch template uses a custom AMI.

### 5.5 Monitor node group update

```bash
watch -n 30 \
  "aws eks describe-nodegroup \
  --cluster-name $CLUSTER_NAME \
  --nodegroup-name $NODEGROUP_NAME \
  --region $AWS_REGION \
  --query nodegroup.status \
  --output text"
```

Or:

```bash
aws eks wait nodegroup-active \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION"
```

### 5.6 Verify worker nodes

```bash
kubectl get nodes -o wide
```

Check kubelet versions:

```bash
kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,STATUS:.status.conditions[-1].type'
```

All upgraded nodes should report Kubernetes 1.36 and be Ready.

**Managed node group behavior:** EKS performs node replacement and pod eviction according to the node group's update configuration. PodDisruptionBudgets and available cluster capacity can affect the speed or success of the update.

## 6. Upgrade Self-Managed Worker Nodes

This section applies only if your cluster uses self-managed EC2 Auto Scaling Groups.

### 6.1 Find the recommended EKS-optimized AMI

For Amazon Linux 2023, x86_64:

```bash
aws ssm get-parameter \
  --name "/aws/service/eks/optimized-ami/1.36/amazon-linux-2023/x86_64/standard/recommended/image_id" \
  --region "$AWS_REGION" \
  --query "Parameter.Value" \
  --output text
```

For ARM64, use the corresponding `arm64` SSM parameter.

### 6.2 Update Launch Template

Update the Launch Template to use the recommended AMI.

Create a new Launch Template version and configure your Auto Scaling Group to use it.

### 6.3 Identify old nodes

```bash
kubectl get nodes -o wide
```

### 6.4 Cordon old node

```bash
kubectl cordon NODE_NAME
```

### 6.5 Drain old node

```bash
kubectl drain NODE_NAME \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --timeout=300s
```

### 6.6 Terminate old EC2 instance

Identify the EC2 instance associated with the node and verify the Auto Scaling Group configuration before terminating it.

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters "Name=tag:eks:cluster-name,Values=$CLUSTER_NAME" \
  --query "Reservations[].Instances[].[InstanceId,State.Name,PrivateDnsName]" \
  --output table
```

Terminate only the intended instance after verifying that the Auto Scaling Group will replace it.

```bash
aws ec2 terminate-instances \
  --instance-ids INSTANCE_ID \
  --region "$AWS_REGION"
```

### 6.7 Verify replacement node

```bash
kubectl get nodes --watch
```

Repeat the process safely for the remaining old nodes.

## 7. Karpenter Upgrade

If Karpenter manages your worker nodes:

1. Check Karpenter controller compatibility with Kubernetes 1.36.
2. Update the Karpenter controller and CRDs as required by its release documentation.
3. Review your EC2NodeClass AMI selectors.
4. Make sure the selected AMI supports Kubernetes 1.36.
5. Review NodePool disruption budgets and limits.
6. Allow Karpenter drift and disruption mechanisms to replace eligible nodes.
7. Monitor new nodes and workloads.

Check resources:

```bash
kubectl get nodepools
kubectl get ec2nodeclasses
kubectl get nodes
```

Inspect Karpenter logs:

```bash
kubectl logs -n kube-system \
  -l app.kubernetes.io/name=karpenter \
  --tail=100
```

Do not rely on `kubectl rollout restart` of application deployments to upgrade Karpenter-managed worker nodes. Node replacement should follow the Karpenter disruption and drift process.

## 8. Terraform-Based EKS Upgrade

If your EKS cluster is managed through Terraform, update the Kubernetes version in your Terraform configuration.

### 8.1 Locate EKS cluster configuration

Example:

```hcl
resource "aws_eks_cluster" "main" {
  name     = "chandra"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.36"

  vpc_config {
    subnet_ids = var.subnet_ids
  }
}
```

### 8.2 Update managed node group configuration

Example:

```hcl
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "ng-3bc4a5c"
  node_role_arn   = aws_iam_role.eks_nodes.arn
  subnet_ids      = var.subnet_ids

  version = "1.36"

  scaling_config {
    desired_size = 3
    min_size     = 2
    max_size     = 6
  }
}
```

Use your actual resource names and existing configuration. Do not replace your complete Terraform resources with these examples.

### 8.3 Initialize Terraform

```bash
cd terraform

terraform init
```

### 8.4 Validate configuration

```bash
terraform fmt -recursive

terraform validate
```

### 8.5 Review Terraform plan

```bash
terraform plan -out=eks-upgrade.tfplan
```

Inspect the plan carefully. Confirm that it changes the intended cluster and node group versions without replacing unrelated infrastructure.

### 8.6 Apply Terraform changes

```bash
terraform apply eks-upgrade.tfplan
```

Avoid using `-target` as the normal upgrade procedure. Targeted applies can omit dependent resources and leave Terraform changes incomplete.

### 8.7 Verify Terraform state

```bash
terraform state list
```

```bash
terraform show
```

**Important:** If you use Terraform to manage EKS add-ons, update their `aws_eks_addon` resources in Terraform as well. Avoid making permanent AWS CLI changes that conflict with Terraform-managed configuration.

For production upgrades, consider applying the control plane, add-ons, and node groups in separately reviewed stages.

## 9. Post-Upgrade Validation

Do not consider the upgrade complete until the following checks pass.

### 9.1 Verify control-plane version

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}"
```

### 9.2 Verify worker node versions

```bash
kubectl get nodes -o wide
```

### 9.3 Verify all nodes are Ready

```bash
kubectl get nodes
```

### 9.4 Check unhealthy pods

```bash
kubectl get pods -A
```

```bash
kubectl get pods -A | grep -E 'CrashLoopBackOff|ImagePullBackOff|Pending|Error'
```

### 9.5 Check Kubernetes system pods

```bash
kubectl get pods -n kube-system
```

### 9.6 Check CoreDNS

```bash
kubectl get deployment coredns -n kube-system
```

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns \
  --tail=100
```

### 9.7 Test internal DNS

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup kubernetes.default.svc.cluster.local
```

### 9.8 Test service networking

```bash
kubectl get services -A
```

Test an application service from inside the cluster:

```bash
kubectl run network-test \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl -I http://SERVICE_NAME.NAMESPACE.svc.cluster.local
```

Replace the service name and namespace with an actual application service.

### 9.9 Verify application deployments

```bash
kubectl get deployments -A
```

```bash
kubectl rollout status deployment/DEPLOYMENT_NAME \
  -n NAMESPACE
```

### 9.10 Verify ingress

```bash
kubectl get ingress -A
```

Test your application's external endpoint:

```bash
curl -I https://YOUR_APPLICATION_DOMAIN
```

### 9.11 Verify storage

```bash
kubectl get pvc -A
```

```bash
kubectl get pv
```

### 9.12 Verify Argo CD

```bash
kubectl get applications -n argocd
```

Check application details:

```bash
kubectl describe application APPLICATION_NAME \
  -n argocd
```

Make sure GitOps-managed resources are synchronized and healthy.

### 9.13 Verify monitoring

If Prometheus and Grafana are installed:

```bash
kubectl get pods -n metrics
```

Check Prometheus:

```bash
kubectl get svc -n metrics
```

Check Grafana:

```bash
kubectl get deployments -n metrics
```

Also verify your Splunk Observability Cloud, EFK, and other monitoring agents if they are installed.

### 9.14 Check EKS upgrade insights

```bash
aws eks list-insights \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Review outstanding upgrade-related findings.

### 9.15 Check deprecated API warnings

If EKS control-plane logging is enabled, inspect the audit log group.

```bash
aws logs describe-log-groups \
  --log-group-name-prefix "/aws/eks/$CLUSTER_NAME/cluster" \
  --region "$AWS_REGION"
```

Search for deprecated API messages:

```bash
aws logs filter-log-events \
  --log-group-name "/aws/eks/$CLUSTER_NAME/cluster" \
  --filter-pattern '"deprecated"' \
  --start-time "$(date -u -d '1 hour ago' +%s000)" \
  --region "$AWS_REGION" \
  --query 'events[].message' \
  --output text
```

Note: The log group must exist and the appropriate control-plane logging must be enabled. Also inspect application and controller logs for deprecated API usage.

## 10. Common Upgrade Problems and Solutions

### Problem 1: Node drain blocked by PodDisruptionBudget

Check:

```bash
kubectl get pdb -A
```

Describe the affected PDB:

```bash
kubectl describe pdb PDB_NAME -n NAMESPACE
```

Check workload replicas:

```bash
kubectl get deployments -n NAMESPACE
```

Solution:

- Ensure sufficient healthy replicas.
- Check `minAvailable` and `maxUnavailable`.
- Check pod readiness and scheduling capacity.
- Review StatefulSet and storage constraints.
- Adjust the PDB only after assessing application availability and obtaining approval.

Avoid blindly setting `minAvailable: 0`. If a temporary PDB change is required, save the original configuration, perform the maintenance operation, and restore it immediately afterward.

### Problem 2: CoreDNS pods crashing

Check:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Check logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns \
  --all-containers \
  --tail=100
```

Check previous container logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns \
  --previous
```

Check CoreDNS configuration:

```bash
kubectl get configmap coredns \
  -n kube-system \
  -o yaml
```

Restore custom Corefile entries if they were changed or overwritten.

### Problem 3: VPC CNI pods not running

Check:

```bash
kubectl get pods -n kube-system -l k8s-app=aws-node
```

Check daemonset:

```bash
kubectl describe daemonset aws-node -n kube-system
```

Check logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=aws-node \
  --tail=100
```

Review:

- IAM permissions.
- Node networking.
- Subnet IP availability.
- Security groups.
- CNI configuration.

### Problem 4: Worker nodes remain NotReady

Check:

```bash
kubectl get nodes -o wide
```

Describe affected node:

```bash
kubectl describe node NODE_NAME
```

Check system pods:

```bash
kubectl get pods -n kube-system -o wide
```

Review kubelet, container runtime, networking, and EC2 instance health.

### Problem 5: Argo CD synchronization errors

Check:

```bash
kubectl get applications -n argocd
```

Describe:

```bash
kubectl describe application APPLICATION_NAME \
  -n argocd
```

Solution:

- Replace deprecated API versions in Git manifests.
- Upgrade incompatible Helm charts.
- Upgrade controllers and CRDs.
- Validate manifests before syncing.

### Problem 6: Add-on update fails

Check:

```bash
aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name coredns \
  --region "$AWS_REGION"
```

Inspect health issues and update status.

Verify the selected version:

```bash
aws eks describe-addon-versions \
  --kubernetes-version "$TARGET_VERSION" \
  --addon-name coredns \
  --region "$AWS_REGION"
```

Check custom configuration conflicts before retrying.

## 11. Rollback and Recovery

**Important:** EKS control-plane rollback is not the same as reverting a normal Terraform deployment.

AWS now provides a supported control-plane rollback mechanism for eligible in-place upgrades within seven days of completion. Review the current AWS rollback requirements and sequence before using it.

Before rolling back:

1. Identify the failed component.
2. Review the EKS update and health status.
3. Verify node and control-plane version compatibility.
4. Check add-on compatibility with the intended Kubernetes version.
5. Restore application and infrastructure configuration as required.

### Check cluster update history

```bash
aws eks list-updates \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Inspect a specific update:

```bash
aws eks describe-update \
  --name "$CLUSTER_NAME" \
  --update-id UPDATE_ID \
  --region "$AWS_REGION"
```

### Managed node group rollback

Where supported, update the node group to the previous Kubernetes version after ensuring the control plane is on a compatible version.

```bash
aws eks update-nodegroup-version \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --kubernetes-version 1.35 \
  --region "$AWS_REGION"
```

Do not run this as a standalone rollback while the control plane remains at 1.36. Follow AWS's documented control-plane rollback sequence first.

### Terraform recovery

Review the previous known-good Git commit and Terraform state.

```bash
terraform plan
```

Do not blindly run `terraform destroy` or restore an old state file to recover an EKS cluster.

Use the documented AWS rollback procedure and reconcile Terraform configuration with the resulting infrastructure.

## 12. Final Upgrade Checklist

- [ ] AWS CLI authentication verified.
- [ ] EKS cluster health checked.
- [ ] Kubernetes resources backed up.
- [ ] PDBs reviewed.
- [ ] Deprecated APIs reviewed.
- [ ] Control plane upgraded to 1.36.
- [ ] Control plane status ACTIVE.
- [ ] kube-proxy upgraded.
- [ ] VPC CNI upgraded.
- [ ] CoreDNS upgraded.
- [ ] Add-ons status ACTIVE.
- [ ] Managed node groups upgraded.
- [ ] Self-managed nodes upgraded if applicable.
- [ ] All worker nodes Ready.
- [ ] DNS resolution tested.
- [ ] Application deployments healthy.
- [ ] Services and ingress tested.
- [ ] PVC and PV status verified.
- [ ] Argo CD applications healthy.
- [ ] Prometheus and Grafana verified.
- [ ] Splunk and EFK monitoring verified.
- [ ] EKS upgrade insights reviewed.
- [ ] No unresolved deprecated API issues.

## 13. Upgrade Sequence Summary

```text
        START
          |
          v
   Pre-Upgrade Checks
          |
          v
    Backup Resources
          |
          v
  Upgrade EKS Control Plane
          |
          v
     Update Add-ons
          |
          v
   Upgrade Worker Nodes
          |
          v
    Verify Kubernetes
          |
          v
   Test Application Health
          |
          v
   Validate Monitoring
          |
          v
      UPGRADE COMPLETE
```

## 14. AWS Documentation

- [Amazon EKS Kubernetes Versions](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html)
- [Update EKS Cluster Version](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [Update EKS Add-ons](https://docs.aws.amazon.com/eks/latest/userguide/updating-an-add-on.html)
- [Update Managed Node Groups](https://docs.aws.amazon.com/eks/latest/userguide/update-managed-node-group.html)
- [Amazon EKS Optimized AMIs](https://docs.aws.amazon.com/eks/latest/userguide/eks-optimized-ami.html)
- [EKS Cluster Upgrade Insights](https://docs.aws.amazon.com/eks/latest/userguide/cluster-insights.html)
- [Amazon EKS Rollback](https://docs.aws.amazon.com/eks/latest/userguide/rollback-cluster.html)

---

## Author

Cloud & DevOps Engineering | AWS | Kubernetes | Terraform | Docker | CI/CD | GitOps | Argo CD | Prometheus | Grafana | Splunk Observability

**Project:** End-to-End Amazon EKS Kubernetes Upgrade (1.35 → 1.36)

**Objective:** Perform a controlled Kubernetes version upgrade while maintaining application availability, infrastructure stability, and observability.
