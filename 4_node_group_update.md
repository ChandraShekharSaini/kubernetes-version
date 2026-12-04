# Amazon EKS Managed Node Group Upgrade – Kubernetes 1.36

Update the custom-AMI EKS managed node group using a new EC2 Launch Template version.

## 1. Configure variables

```bash
export AWS_REGION="us-east-1"
export CLUSTER_NAME="chandra"
export NODEGROUP_NAME="eks-ubuntu-node-group"
export TARGET_VERSION="1.36"

```

Set `LT_ID` to the Launch Template ID currently attached to the node group. The source notes contain two different Launch Template IDs; verify the correct ID before continuing.

## 2. Verify control plane and node group

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}" \
  --output table

aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --query "nodegroup.{Version:version,Status:status,AmiType:amiType,LaunchTemplate:launchTemplate}" \
  --output json
```

Proceed when the control plane is on the target version and the node group is `ACTIVE`. Confirm the node group's AMI type is `CUSTOM`.

## 3. Get Ubuntu 24.04 EKS AMI for Kubernetes 1.36

```bash
export NEW_AMI_ID=$(aws ssm get-parameter \
  --name "/aws/service/canonical/ubuntu/eks/noble/${TARGET_VERSION}/stable/current/amd64/hvm/ebs-gp3/ami-id" \
  --region "$AWS_REGION" \
  --query "Parameter.Value" \
  --output text)

echo "$NEW_AMI_ID"
```

Verify the AMI:

```bash
aws ec2 describe-images \
  --image-ids "$NEW_AMI_ID" \
  --region "$AWS_REGION" \
  --query "Images[0].{Name:Name,ImageId:ImageId,Architecture:Architecture,State:State}" \
  --output table
```

Confirm the AMI is `available` and has the expected architecture.

## 4. Inspect the current Launch Template

```bash
aws eks describe-nodegroup \
  --cluster-name chandra \
  --nodegroup-name eks-ubuntu-node-group \
  --region us-east-1 \
  --query "nodegroup.{Version:version,Status:status,AmiType:amiType,LaunchTemplate:launchTemplate,ReleaseVersion:releaseVersion}" \
  --output json
```


Save the Launch Template ID returned by the command:

```bash
export LT_ID="lt-0466923cd76d71770"
```

```bash
aws ec2 describe-launch-template-versions \
  --launch-template-id "$LT_ID" \
  --versions 1 \
  --region "$AWS_REGION" \
  --query "LaunchTemplateVersions[0].LaunchTemplateData" \
  --output json
```

Review the existing AMI, instance type, user data, security groups, IAM instance profile, block device mappings, and tags.

For a custom Ubuntu AMI, confirm that its bootstrap configuration is compatible with EKS 1.36 and correctly joins the cluster. Do not assume the existing bootstrap user data is suitable without checking it.

## 5. Create a new Launch Template version

```bash
export NEW_LT_VERSION=$(aws ec2 create-launch-template-version \
  --launch-template-id "$LT_ID" \
  --source-version "$SOURCE_LT_VERSION" \
  --version-description "Ubuntu EKS Kubernetes ${TARGET_VERSION}" \
  --launch-template-data "{\"ImageId\":\"${NEW_AMI_ID}\"}" \
  --region "$AWS_REGION" \
  --query "LaunchTemplateVersion.VersionNumber" \
  --output text)

echo "New Launch Template version: $NEW_LT_VERSION"
```

Verify the new version:

```bash
aws ec2 describe-launch-template-versions \
  --launch-template-id "$LT_ID" \
  --versions "$NEW_LT_VERSION" \
  --region "$AWS_REGION" \
  --query "LaunchTemplateVersions[0].{Version:VersionNumber,AMI:LaunchTemplateData.ImageId,InstanceType:LaunchTemplateData.InstanceType}" \
  --output table
```

Compare the full new Launch Template configuration with the previous version before proceeding.

## 6. Update the EKS managed node group

```bash
aws eks update-nodegroup-version \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --launch-template "id=${LT_ID},version=${NEW_LT_VERSION}" \
  --region "$AWS_REGION"
```

Save the update ID returned by the command:

```bash
export UPDATE_ID="REPLACE_WITH_UPDATE_ID"
```

## 7. Monitor the node group update

```bash
aws eks describe-update \
  --name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --update-id "$UPDATE_ID" \
  --region "$AWS_REGION" \
  --query "update.{ID:id,Status:status,Type:type,Errors:errors}" \
  --output json

aws eks describe-nodegroup \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION" \
  --query "nodegroup.{Status:status,Health:health,Version:version,LaunchTemplate:launchTemplate}" \
  --output json
```

Wait for the node group to become active:

```bash
aws eks wait nodegroup-active \
  --cluster-name "$CLUSTER_NAME" \
  --nodegroup-name "$NODEGROUP_NAME" \
  --region "$AWS_REGION"
```

## 8. Verify worker nodes

```bash
kubectl get nodes -o wide

kubectl get nodes \
  -o custom-columns='NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion,OS:.status.nodeInfo.osImage,ARCH:.status.nodeInfo.architecture'
```

Confirm that the expected nodes are `Ready` and running the intended Kubernetes and Ubuntu versions.

## 9. Validate workloads

```bash
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Find pods in common failure states:

```bash
kubectl get pods -A | grep -E 'CrashLoopBackOff|ImagePullBackOff|Pending|Error'
```

## Notes

- This procedure updates the managed node group using a custom AMI and Launch Template. It does not upgrade the EKS control plane or EKS add-ons.
- Verify the custom AMI bootstrap process, kubelet version, and node IAM permissions before starting the rolling update.
- Ensure sufficient capacity and review PodDisruptionBudgets before node replacement.
- If the update fails, inspect the EKS update errors and node bootstrap logs before retrying.
- Do not roll back to an AMI with a kubelet version incompatible with the current control plane.
