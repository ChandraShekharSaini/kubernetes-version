# Amazon EKS Cluster Upgrade: Kubernetes 1.35 to 1.36

## 1. Overview

An Amazon Elastic Kubernetes Service (EKS) upgrade moves the Kubernetes
control plane, cluster add-ons, and worker nodes to a newer supported
Kubernetes version. The recommended sequence is to upgrade the control
plane first, then compatible add-ons, and finally worker nodes. The
process ends with cluster and application validation.

**Upgrade path:** Kubernetes 1.35 → Kubernetes 1.36

## 2. Upgrade Architecture

The upgrade has five major stages:

1.  Pre-upgrade assessment
2.  EKS control plane upgrade
3.  EKS add-on upgrade
4.  Worker node upgrade
5.  Post-upgrade validation

## 3. Pre-Upgrade Assessment

Before starting the upgrade, review the cluster's health, configuration,
and application compatibility.

-   Confirm the current and target Kubernetes versions.
-   Review EKS version-skew and upgrade requirements.
-   Review EKS Cluster Insights and API deprecation information.
-   Identify workloads using deprecated or removed Kubernetes APIs.
-   Check cluster health, node readiness, and existing system component
    issues.
-   Review Pod Disruption Budgets (PDBs) and application availability
    requirements.
-   Confirm sufficient compute capacity for workload rescheduling.
-   Review IAM permissions, networking, storage, and security
    configurations.
-   Check compatibility of controllers, operators, and third-party
    integrations.
-   Ensure backups and recovery procedures are available.

Critical health or compatibility issues should be resolved before
proceeding.

## 4. Upgrade the EKS Control Plane

The control plane includes the Kubernetes API server and other control
plane components managed by AWS.

The control plane should be upgraded before worker nodes. In this
upgrade, its Kubernetes version moves from 1.35 to 1.36.

During this stage, AWS performs the managed control plane update.
Monitor the update until the cluster returns to an active and healthy
state. After completion, confirm that the control plane reports version
1.36 before moving to the next stage.

## 5. Upgrade EKS Add-ons

EKS add-ons provide essential cluster capabilities. Their versions
should be reviewed and aligned with versions compatible with Kubernetes
1.36.

  Add-on                   Responsibility
  ------------------------ ------------------------------------------
  kube-proxy               Kubernetes Service networking rules
  Amazon VPC CNI           Pod networking and IP address management
  CoreDNS                  Cluster DNS and service discovery
  Amazon EBS CSI driver    Persistent storage using Amazon EBS
  EKS Pod Identity Agent   Pod Identity credential delivery

Upgrade considerations:

-   Confirm target-version compatibility.
-   Review current versions and any custom configuration.
-   Preserve required configuration when changing add-on versions.
-   Upgrade in a controlled sequence.
-   Validate networking, DNS, storage, and identity after the updates.

Some controllers and extensions may be installed independently rather
than managed as EKS add-ons. Review and upgrade those separately
according to their maintainers' compatibility guidance.

## 6. Upgrade Worker Nodes

Worker nodes host application pods and must be brought to a Kubernetes
version compatible with the upgraded control plane.

For managed node groups, the upgrade commonly uses a rolling replacement
process. Nodes are drained in a controlled manner, workloads are
rescheduled, and replacement nodes are brought into the cluster.

### Custom Ubuntu 24.04 AMI

If a managed node group uses a custom Ubuntu 24.04 AMI through an EC2
launch template, consider the following:

-   Select an AMI built for the target Kubernetes version and correct
    CPU architecture.
-   Confirm that the image contains the required Kubernetes node
    components and EKS-compatible bootstrap configuration.
-   Review launch template settings such as instance type, security
    groups, storage, metadata options, and user data.
-   Create and review a new launch template version with the intended
    AMI configuration.
-   Ensure the managed node group uses the intended launch template
    version.
-   Confirm replacement nodes join the cluster and become Ready.

Changing only the AMI identifier is not sufficient unless the image
itself contains the required node configuration and is compatible with
the target Kubernetes version.

### Self-managed nodes

Self-managed nodes require a separately planned replacement process. The
administrator is responsible for provisioning, draining, replacing, and
validating those nodes.

## 7. Workload Availability During Node Replacement

Node replacement can disrupt applications if capacity and scheduling
requirements are not considered.

-   Review Pod Disruption Budgets.
-   Maintain enough spare capacity for rescheduled workloads.
-   Check resource requests, affinity rules, taints, and tolerations.
-   Ensure replicas are distributed appropriately.
-   Drain nodes gracefully.
-   Replace nodes in controlled batches.
-   Monitor pending pods, scheduling failures, and application
    availability.

Actual replacement behavior depends on node group configuration,
available capacity, workload requirements, and disruption settings.

## 8. Post-Upgrade Validation

After the control plane, add-ons, and worker nodes have been upgraded,
validate the entire cluster.

### Control plane

-   Confirm that the EKS cluster is active.
-   Confirm that the control plane reports Kubernetes 1.36.
-   Review upgrade status and unresolved cluster insights.

### Worker nodes

-   Confirm all expected nodes have joined the cluster.
-   Verify that nodes report Kubernetes 1.36.
-   Confirm that nodes are in the Ready state.
-   Review scheduling, networking, and resource pressure conditions.

### System components

-   Confirm CoreDNS, kube-proxy, VPC CNI, and other required components
    are healthy.
-   Validate pod networking and service-to-service communication.
-   Validate DNS resolution.
-   Validate persistent volume attachment and mounting.
-   Confirm workload identity and pod permissions work correctly.

### Applications

-   Confirm deployments have the expected available replicas.
-   Review pod readiness and restart counts.
-   Validate application endpoints and critical workflows.
-   Review application logs and Kubernetes events.
-   Confirm ingress, load balancing, autoscaling, monitoring, and GitOps
    controllers are functioning.

The upgrade is complete only after both cluster-level and
application-level checks pass.

## 9. Troubleshooting and Recovery Planning

Investigate issues at the layer where they occur.

  -----------------------------------------------------------------------
  Area                                Typical items to investigate
  ----------------------------------- -----------------------------------
  Node readiness                      AMI compatibility, bootstrap
                                      configuration, IAM permissions,
                                      networking, capacity

  Pod scheduling                      Available resources, affinity,
                                      taints, tolerations, PDBs

  DNS                                 CoreDNS health, service
                                      configuration, network connectivity

  Networking                          VPC CNI health, subnet IP capacity,
                                      security groups, routes

  Storage                             CSI driver health, volume
                                      attachment, storage permissions

  Applications                        Probes, configuration, secrets,
                                      application compatibility

  Controllers                         Compatibility of GitOps tools,
                                      admission controllers, autoscalers,
                                      and operators
  -----------------------------------------------------------------------

A control plane version upgrade should not be treated as a routine
reversible change. Plan recovery in advance, including data backups,
infrastructure definitions, known-good node launch template versions,
and a supported method for replacing or rebuilding worker nodes.

Do not assume that an EKS control plane can be downgraded to the
previous Kubernetes minor version. Recovery may require fixing forward
or restoring workloads and infrastructure through a supported recovery
strategy.

## 10. Recommended Upgrade Sequence

  -----------------------------------------------------------------------
  Stage                   Activity                Completion condition
  ----------------------- ----------------------- -----------------------
  1                       Pre-upgrade assessment  Cluster health and
                                                  compatibility reviewed

  2                       Control plane upgrade   Control plane reports
                                                  1.36 and is active

  3                       Add-on upgrade          Required add-ons are
                                                  compatible and healthy

  4                       Worker node upgrade     Nodes run the target
                                                  version and are Ready

  5                       Workload validation     Applications and system
                                                  services are healthy

  6                       Final review            No unresolved critical
                                                  upgrade issues remain
  -----------------------------------------------------------------------

## 11. Best Practices

-   Follow the supported EKS Kubernetes version upgrade path.
-   Upgrade the control plane before worker nodes.
-   Use add-on versions compatible with the target Kubernetes version.
-   Review deprecated APIs and controller compatibility in advance.
-   Maintain sufficient capacity during rolling node replacement.
-   Respect PDBs and application availability requirements.
-   Validate custom AMIs and launch template configuration before use.
-   Monitor cluster health throughout the upgrade.
-   Keep backups and recovery plans ready.
-   Schedule the work during an appropriate maintenance window.

## 12. Final Outcome

The EKS upgrade from Kubernetes 1.35 to 1.36 is complete when:

-   The control plane is active on version 1.36.
-   Required add-ons are compatible and healthy.
-   Worker nodes run the target Kubernetes version and are Ready.
-   Application pods and services are healthy.
-   Networking, DNS, storage, identity, monitoring, and deployment
    workflows are validated.
-   No unresolved critical upgrade issues remain.

**Result:** Amazon EKS cluster successfully upgraded from Kubernetes
1.35 to 1.36.
