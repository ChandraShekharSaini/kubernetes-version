# Amazon EKS Control Plane Upgrade – Kubernetes 1.36

Upgrade the EKS control plane for cluster `chandra` in `us-east-1` using the AWS CLI.

> This README covers the **control-plane upgrade only**. It does not upgrade managed node groups, self-managed nodes, or EKS add-ons.

## 1. Prerequisites

Ensure AWS CLI and `kubectl` are installed, AWS credentials are configured, and your identity has permission to describe and update the EKS cluster.

```bash
aws --version
kubectl version --client
aws sts get-caller-identity
```

## 2. Configure variables

```bash
export AWS_REGION="us-east-1"
export CLUSTER_NAME="chandra"
export TARGET_VERSION="1.36"
```

## 3. Verify current cluster version and status

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}" \
  --output table
```

Proceed only when the cluster status is `ACTIVE`.

## 4. Check target version availability

```bash
aws eks describe-cluster-versions \
  --region "$AWS_REGION" \
  --query "clusters[?clusterVersion=='1.36']" \
  --output table
```

Confirm that Kubernetes `1.36` is offered for the region before proceeding. Also confirm that the cluster can upgrade directly to the target version; EKS version upgrades may need to be performed one minor version at a time.

## 5. Start the control-plane upgrade

```bash
aws eks update-cluster-version \
  --name "$CLUSTER_NAME" \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"
```

Save the `update.id` from the response.

```bash
export UPDATE_ID="REPLACE_WITH_UPDATE_ID"
```

## 6. Monitor the upgrade

Check the update details:

```bash
aws eks describe-update \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --update-id "$UPDATE_ID" \
  --query "update.{ID:id,Status:status,Type:type,Errors:errors}" \
  --output table
```

Wait for the cluster to become active:

```bash
aws eks wait cluster-active \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

## 7. Verify the upgraded control plane

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}" \
  --output table
```

Expected values:

- Version: `1.36`
- Status: `ACTIVE`

## 8. Update kubeconfig and verify access

```bash
aws eks update-kubeconfig \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"

kubectl cluster-info
kubectl version
```

## 9. Basic cluster check

```bash
kubectl get nodes
```

This confirms node visibility and connectivity. Node Kubernetes versions may still be older because the control-plane operation does not upgrade worker nodes.

## Important

- Back up important cluster resources and review Kubernetes API deprecations before upgrading.
- Upgrade through supported minor versions; do not skip required intermediate versions.
- This procedure changes only the EKS control plane.
- Upgrade managed node groups, self-managed nodes, and EKS add-ons separately using versions compatible with the target Kubernetes release.
