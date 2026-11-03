---
title: RStudio Operator
summary: A Kubernetes operator for running RStudio on Kubernetes
date: 2024-05-17T00:00:00+08:00
draft: false
tags: ["Kubernetes", "Python", "Side Projects"]
links:
  - name: "GitHub"
    url: "https://github.com/emmaliaocode/rstudio-operator"
cover:
  image: "./../imgs/projects/cover-rstudio-operator.png"
---

### Background
As a former biostatistics student, using RStudio IDE for statistical analysis was just part of everyday life. However, setting up an RStudio environment on Kubernetes involves managing multiple resources, such as StatefulSets, ServiceAccounts, and PersistentVolumeClaims (PVCs), each requiring its own YAML configuration.

RStudio Operator is a Kubernetes Operator designed to make it easier for non-technical users to deploy RStudio without having to deal with the underlying Kubernetes configurations. By defining the specifications in RStudio Custom Resource (CR), the Controller watches for changes to the CR and dynamically creates all the Kubernetes resources needed to run RStudio.

### Design
- **Rstudio CR**: Defines the desired configuration of an RStudio instance. For available configuration options, please refer to the [docs](https://github.com/emmaliaocode/rstudio-operator#rstudio-custom-resource).
- **Rstudio Controller**: Watches for events on Rstudio CR to create or update the Kubernetes resources based on the specifications.
