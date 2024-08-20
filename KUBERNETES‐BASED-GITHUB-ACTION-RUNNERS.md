## Report on Documentation: Configuring Self-Hosted GitHub Actions Kubernetes Runners Utilizing GitHub Actions Controller for Runners
## Overview
This document describes how to use the GitHub Actions Runner Controller to build up self-hosted GitHub Actions runners on a Kubernetes cluster. Using an IAM user role to manage permissions and a Personal Access Token (PAT) to grant access to the GitHub API, the setup was carried out on an AWS EKS cluster. The goal was to build a CI/CD pipeline environment that could support workflows for GitHub Actions while being controllable and scalable.

## Setup Process
# 1. Repository Access
Objective: Fork one of the HNG boilerplates into a newly created GitHub organization.
Steps:
Created a GitHub organization named [ShirlyneHNG7].
Forked the Python boilerplate repository into this organization to ensure access to the codebase for setting up CI/CD workflows.

# 2. Kubernetes Cluster Setup
Objective: Use an existing Kubernetes cluster (AWS EKS) for deploying the GitHub Actions Runner Controller.
Steps:
-Configured AWS CLI with appropriate IAM credentials.
-Created an EKS cluster by creating a file `cluster-config.yaml` with the following content:
![hngsc1](https://github.com/user-attachments/assets/9888b09c-4a8b-46a5-b6d5-3241e770ea9c)
![](https://1drv.ms/i/c/ff7fb225f0498aed/EThnh1FmG_lHp8obGJ5DEFQB1JIQEgSoS5kXoqDvdqVBbA?e=7UPUrT)
```
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: github-actions
  region: us-west-1
nodeGroups:
  - name: ng-1
    instanceType: t3.medium
    desiredCapacity: 1
    volumeSize: 14
```
- Run the following command using the above cluster config:
```
eksctl create cluster -f cluster-config.yaml
```
- Verify the cluster connectivity, access and nodes status:
```
kubectl get nodes
kubectl get namespaces
```
# 3.Install GitHub Actions Runner Controller
- Objective: Install the GitHub Actions Runner Controller on the EKS cluster.
Steps:
- Install the Helm chart for ARC
```
helm install arc \
    --namespace runner \
    oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller
```
# 4.Configure GitHub Actions Runners
-Objective: Set up a runner scale set that can automatically scale based on the number of workflows running.
Steps:
-Install the runner scale set using Helm:
```
helm install github-actions \
     --namespace runner \
     --set githubConfigUrl=https://github.com/ShirlyneHNG7/hng_boilerplate_python_fastapi_web\
     --set githubConfigSecret.github_token=GITHUB_PAT \
      oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set
```
- Verify the installation:
```
 helm list -A
```
# 5.Verify Runner Registration
-Objective: Ensure the runners are correctly registered with the GitHub repository.
Steps:
-Verified that the runners appeared in the repository's "Actions" settings under "Self-hosted runners."
-Confirmed that the runners were in a ready state, waiting for jobs.



