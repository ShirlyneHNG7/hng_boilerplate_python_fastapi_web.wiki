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

![hngsc1](https://github.com/user-attachments/assets/b4456276-be6d-4108-8e13-6131fd29d43b)

## Testing and Validation
# 6. Created and Ran Workflows using runner scale sets
- Objective: Created and ran a workflow in the GitHub repository to use the configured runner scale sets.
Steps:
- Created a workflow file in your repository with the runs-on value matching the installation name(github-actions):
```
name: Actions Runner Controller Demo

on:
  workflow_dispatch:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  Explore-GitHub-Actions:
    runs-on: github-actions
    steps:
    - uses: actions/checkout@v2
    - name: Run a one-line script
      run: echo "This job is now running on a self-hosted runner!"
    - name: Run multi-line script
      run: |
        echo "Runner name: ${{ runner.name }}"
        echo "Runner OS: ${{ runner.os }}"
        echo "Repository: ${{ github.repository }}"
        echo "Event that triggered workflow: ${{ github.event_name }}"
```
![hngsc6](https://github.com/user-attachments/assets/1afd5f03-1dc0-4c0d-974e-61f2d3d176f0)

- Pushed changes to the repository to trigger the workflow. 
- Verified successful workflow execution using the self-hosted runners.

# 7.Monitor and Debug Objective: 
- Monitor the performance and debug any issues with the runners. 
- Steps: Used `kubectl logs` to monitor runner pods. Checked for any errors or issues in the logs and resolved them promptly.

# 8.Scalability Testing
- Objective: Ensure that the runners scale based on the number of workflows.
Steps:
- Simulated multiple workflow triggers to test auto-scaling.
- Observed that additional runner pods were created as needed, ensuring scalable processing of workflows.

## Issues Faced and Resolutions
- Issue: Delays in runner registration with GitHub.
-Resolution: Adjusted the network configuration in EKS to ensure stable connectivity with GitHub's API.

-Issue: Insufficient permissions for the IAM role.
-Resolution: Updated the IAM role policy to include necessary EKS management and S3 access permissions.

-Issue: Scaling issues with the runners during high workload.
-Resolution: Increased the resource limits for the runner pods and fine-tuned the autoscaling settings.

# Conclusion
The self-hosted GitHub Actions runners were successfully set up and configured on the AWS EKS cluster using the GitHub Actions Runner Controller. The runners were verified to process workflows correctly and scale based on demand. The process demonstrated proficiency in managing Kubernetes-based CI/CD environments and highlighted the importance of careful configuration and monitoring to ensure smooth operation.

## Deliverables
- Kubernetes Manifests: Attached YAML file for the Runner Controller and Runner Deployment.
- Documentation: This report serves as detailed documentation of the setup process.
- Workflow Examples: Example GitHub Actions workflows used in testing.
- Verification: Screenshots and logs from successful workflow runs are included.




