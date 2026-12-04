# EKS Add-ons Upgrade (Kubernetes 1.36)

Upgrade and verify EKS add-ons after the control plane has been upgraded
to Kubernetes `1.36`.

## 1. Set environment variables

``` bash
export AWS_REGION="us-east-1"
export CLUSTER_NAME="chandra"
export TARGET_VERSION="1.36"
```

## 2. Check available compatible versions

``` bash
for ADDON in kube-proxy vpc-cni coredns aws-ebs-csi-driver eks-pod-identity-agent; do
  echo "Available versions for $ADDON"

  aws eks describe-addon-versions \
    --kubernetes-version "$TARGET_VERSION" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addons[].addonVersions[].{Version:addonVersion,Default:compatibilities[0].defaultVersion}" \
    --output table
done
```

Select a version compatible with Kubernetes `1.36` for each add-on. Do
not copy old build numbers without checking availability.

## 3. Upgrade EKS managed add-ons

Set the versions selected in the previous step:

``` bash
export KUBE_PROXY_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
export VPC_CNI_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
export COREDNS_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
export EBS_CSI_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
export POD_IDENTITY_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

### 3.1 kube-proxy

``` bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name kube-proxy \
  --addon-version "$KUBE_PROXY_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 3.2 VPC CNI

``` bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name vpc-cni \
  --addon-version "$VPC_CNI_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 3.3 CoreDNS

``` bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name coredns \
  --addon-version "$COREDNS_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 3.4 Amazon EBS CSI Driver

``` bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name aws-ebs-csi-driver \
  --addon-version "$EBS_CSI_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

**IAM requirement:** Ensure the EBS CSI controller has the required
permissions through EKS Pod Identity or IRSA. The AWS managed policy
commonly used is `AmazonEBSCSIDriverPolicyV2`.

### 3.5 EKS Pod Identity Agent

``` bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name eks-pod-identity-agent \
  --addon-version "$POD_IDENTITY_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

The agent runs on the worker nodes. Its operation depends on the node
IAM role permissions required by the EKS Pod Identity feature.

## 4. Wait for managed add-ons

``` bash
for ADDON in kube-proxy vpc-cni coredns aws-ebs-csi-driver eks-pod-identity-agent; do
  echo "Waiting for $ADDON"

  aws eks wait addon-active \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION"
done
```

## 5. Install or upgrade Metrics Server with Helm

Metrics Server is installed here using Helm; it is **not** included in
the EKS managed add-on update commands above.

``` bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update

helm upgrade --install metrics-server \
  metrics-server/metrics-server \
  --namespace kube-system \
  --create-namespace
```

## 6. Verify add-on status

``` bash
for ADDON in kube-proxy vpc-cni coredns aws-ebs-csi-driver eks-pod-identity-agent; do
  echo "=========================================="
  echo "Checking status for: $ADDON"
  echo "=========================================="

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addon.{Name:addonName,Version:addonVersion,Status:status,Health:health.issues}" \
    --output table
done
```

List installed EKS add-ons:

``` bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

## 7. Verify Kubernetes resources

``` bash
kubectl get nodes
kubectl get pods -n kube-system
kubectl get csidriver
kubectl get daemonset -n kube-system eks-pod-identity-agent
kubectl get deployment -n kube-system metrics-server
kubectl get apiservices v1beta1.metrics.k8s.io
```

Check resource metrics:

``` bash
kubectl top nodes
kubectl top pods -A
```

Check Helm release:

``` bash
helm list -n kube-system
```

## 8. Troubleshooting logs

### EBS CSI Driver

``` bash
kubectl logs -n kube-system \
  deployment/ebs-csi-controller \
  -c ebs-plugin
```

### Pod Identity Agent

``` bash
kubectl logs -n kube-system \
  -l app.kubernetes.io/name=eks-pod-identity-agent
```

### Metrics Server

``` bash
kubectl logs -n kube-system deployment/metrics-server
```

## Notes

-   Run these steps after the EKS control plane is on the target
    Kubernetes version.
-   Confirm each selected add-on version supports the target Kubernetes
    version before updating.
-   `PRESERVE` retains existing custom add-on settings where possible.
    Review configuration conflicts before upgrading.
-   Use `OVERWRITE` only when you intentionally want EKS to replace
    conflicting settings with the add-on defaults.
-   Confirm every managed add-on reaches `ACTIVE` and that the
    Kubernetes workloads and metrics checks succeed.
