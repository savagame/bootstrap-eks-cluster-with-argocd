# bootstrap-eks-cluster-with-argocd

This project is designed for how we can bootstrap K8s clusters in a repeatable automated manner with the necessary services and utilities ready for usage, and for disaster recovery purposes.
I go through the creation of a K8s cluster in AWS using Infrastructure as Code (IaC) tools, and in the post-creation phase, I set up a K8s cluster with the required services and utilities using Argo CD. Then, I identify how we can tackle the problem of dependencies in a cluster and how can control their creation order with sync waves,
