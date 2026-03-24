# TofuControllerObserver

ArgoCD-style observer UI for OpenTofu Controller resources running on Kubernetes.

## Goal

Provide a visual dashboard for Terraform CRDs (`terraforms.infra.contrib.fluxcd.io/v1alpha2`) including:

- Resource dependency graph (source, vars, outputs)
- Health and plan status overview
- Runner logs viewer
