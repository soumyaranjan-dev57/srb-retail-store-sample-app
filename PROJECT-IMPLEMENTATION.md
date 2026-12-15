# SRB Retail Store
## Cloud-Native Microservices Deployment on Amazon EKS

**Project Documentation | Infrastructure as Code | Kubernetes | GitOps**

[GitHub Repository](https://github.com/soumyaranjan-dev57/srb-retail-store-sample-app)

---

## 1. Executive Summary

SRB Retail Store is a cloud-native microservices application deployed on Amazon Elastic Kubernetes Service (Amazon EKS), with AWS infrastructure provisioned through Terraform and application delivery managed through Argo CD.

The objective of this implementation was to establish an end-to-end cloud deployment workflow covering infrastructure provisioning, Kubernetes platform configuration, Helm-based deployments, GitOps integration and application validation.

The implementation brings together:

- **AWS:** Cloud infrastructure and managed Kubernetes.
- **Terraform:** Infrastructure provisioning and configuration.
- **Amazon EKS:** Kubernetes cluster with EKS Auto Mode.
- **Helm:** Kubernetes platform component installation and application packaging.
- **Argo CD:** GitOps-based application deployment and synchronization.
- **GitHub:** Version-controlled source and deployment configuration.

The application consists of five independently managed components: UI, Catalog, Cart, Checkout and Orders.

An important part of the implementation was customizing the infrastructure and deployment configurations for my own GitHub repository, resolving Terraform and Helm compatibility issues, handling chart download failures, integrating Argo CD and validating the deployed application through browser-based testing.

## 2. Project Objectives

The main objectives were:

1. Provision AWS infrastructure using Infrastructure as Code.
2. Deploy a managed Kubernetes environment on Amazon EKS.
3. Configure the Kubernetes platform using Terraform and Helm.
4. Deploy Argo CD to implement GitOps-based continuous delivery.
5. Integrate the application with my own GitHub repository.
6. Manage the five retail application components through separate Argo CD Applications.
7. Validate Kubernetes workloads and application functionality.
8. Document the implementation decisions and technical challenges.

## 3. Technology Stack

| Technology | Implementation |
|---|---|
| Cloud Platform | Amazon Web Services |
| Region | Asia Pacific (Mumbai) — `ap-south-1` |
| Networking | Amazon VPC |
| Kubernetes | Amazon EKS |
| Kubernetes Version | 1.33 |
| EKS Compute Management | EKS Auto Mode |
| Infrastructure as Code | Terraform |
| Terraform Version | 1.17.3 |
| AWS CLI | 2.37.3 |
| kubectl | 1.37.1 |
| Helm | 4.3.3 |
| Argo CD | 2.9.3 |
| NGINX Ingress Controller | Helm chart 4.12.1 |
| cert-manager | Kubernetes certificate management |
| Version Control | Git and GitHub |

## 4. System Architecture

The solution separates infrastructure provisioning from application delivery.

Terraform provisions the AWS infrastructure and configures the Kubernetes platform components. Argo CD manages the application deployment by continuously comparing the desired configuration in Git with the state of the Kubernetes cluster.

### High-level architecture

```mermaid
flowchart TB
    DEV["Developer / Git"]
    REPO["GitHub Repository<br/>SRB Retail Store"]
    TF["Terraform"]
    AWS["AWS Account<br/>ap-south-1"]
    VPC["Amazon VPC<br/>10.0.0.0/16"]
    EKS["Amazon EKS<br/>Kubernetes 1.33<br/>EKS Auto Mode"]
    PLATFORM["Platform Components<br/>NGINX Ingress<br/>cert-manager<br/>Argo CD"]
    ARGO["Argo CD"]
    APPS["Retail Store Applications"]
    UI["UI"]
    CAT["Catalog"]
    CART["Cart"]
    CHECK["Checkout"]
    ORD["Orders"]
    BROWSER["Browser Testing<br/>kubectl port-forward"]

    DEV --> REPO
    TF --> AWS
    AWS --> VPC
    VPC --> EKS
    EKS --> PLATFORM
    REPO --> ARGO
    PLATFORM --> ARGO
    ARGO --> APPS
    APPS --> UI
    APPS --> CAT
    APPS --> CART
    APPS --> CHECK
    APPS --> ORD
    UI --> BROWSER
```

### Deployment workflow

1. Terraform configuration defines the AWS infrastructure.
2. Terraform provisions the VPC and EKS cluster.
3. Terraform Helm releases install the required platform components.
4. Argo CD is configured to use the GitHub repository.
5. Argo CD Applications reference the individual application Helm charts.
6. Argo CD reconciles the desired application configuration with the cluster.
7. Kubernetes runs the application workloads.
8. Application functionality is validated through browser access.

## 5. AWS Infrastructure Implementation

**AWS Region:** `ap-south-1`

**EKS Cluster:** `srb-retail-store-h4nd`

**Kubernetes Version:** `1.33`

**VPC ID:** `vpc-0c20c6fd2a10427b3`

**VPC CIDR:** `10.0.0.0/16`

### Infrastructure provisioning with Terraform

Terraform was used to provision the infrastructure in a repeatable and declarative manner.

The implementation used the following Terraform modules and provider configuration:

| Component | Version / Constraint |
|---|---|
| Terraform AWS VPC module | 5.21.0 |
| Terraform AWS EKS module | 20.33.1 |
| AWS provider | `>= 5.95.0, < 6.0.0` |
| Helm provider | 3.3.0 |

### Infrastructure configuration responsibilities

- Configured Terraform version and provider requirements.
- Defined reusable local configuration values.
- Configured VPC networking through the VPC module.
- Configured the EKS cluster through the EKS module.
- Enabled EKS Auto Mode.
- Defined Terraform outputs for important deployment information.
- Configured supporting security and platform resources.
- Validated the Terraform configuration before applying it.

### Terraform deployment result

The Terraform infrastructure deployment completed successfully:

```text
Apply complete!
Resources: 20 added, 0 changed, 0 destroyed.
```

This confirmed that Terraform successfully created the resources defined in the deployment configuration.

### Why Terraform?

Using Terraform made the infrastructure configuration version-controlled and repeatable. It also provided a consistent workflow for managing AWS infrastructure through code instead of relying entirely on manual console operations.

## 6. EKS and Kubernetes Platform Setup

After provisioning the AWS infrastructure, Amazon EKS was used as the managed Kubernetes environment.

The cluster was configured with EKS Auto Mode.

### Platform components

| Component | Role |
|---|---|
| Amazon EKS | Managed Kubernetes control plane |
| EKS Auto Mode | Managed Kubernetes compute and infrastructure capabilities |
| NGINX Ingress Controller | Ingress traffic management |
| cert-manager | Certificate lifecycle management |
| Argo CD | GitOps-based application delivery |

These components established the platform required for deploying and managing the retail application.

## 7. Terraform and Helm Implementation

Terraform was also used to manage the installation of Kubernetes platform components through Helm releases.

### Terraform configuration files

| File | Responsibility |
|---|---|
| `versions.tf` | Terraform and provider version requirements |
| `main.tf` | Main infrastructure and EKS configuration |
| `variables.tf` | Input variable definitions |
| `locals.tf` | Local configuration values |
| `outputs.tf` | Deployment outputs |
| `security.tf` | Security-related configuration |
| `addons.tf` | Kubernetes add-on configuration |
| `argocd.tf` | Argo CD Helm release configuration |

### Local Helm chart implementation

During deployment, remote Helm chart downloads encountered timeout issues.

Instead of allowing this issue to block the infrastructure deployment, the required chart archives were downloaded locally and the Terraform Helm release configuration was adjusted to reference those local files.

The project includes:

```text
terraform/
├── argo-cd-5.51.6.tgz
└── ingress-nginx-4.12.1.tgz
```

The corresponding Terraform configurations use local chart paths:

```hcl
chart = "${path.module}/ingress-nginx-4.12.1.tgz"
```

```hcl
chart = "${path.module}/argo-cd-5.51.6.tgz"
```

This removed the dependency on successfully downloading those chart archives during Terraform execution.

### Provider compatibility

The Helm provider configuration was updated to use the object-based configuration syntax supported by the installed Helm provider version.

This addressed provider configuration compatibility and allowed the Helm releases to be managed through Terraform.

## 8. GitOps Implementation Using Argo CD

Argo CD was used to implement the GitOps delivery workflow.

Instead of manually managing each application deployment, the desired deployment configuration was stored in GitHub and managed through Argo CD.

### Argo CD Project

A dedicated project named `retail-store-project` was configured.

The project defines the repository and deployment boundaries for the retail application.

Configuration file:

```text
argocd/projects/retail-store-project.yaml
```

### Five Argo CD Applications

Five separate Argo CD Application manifests were created:

```text
argocd/
├── projects/
│   └── retail-store-project.yaml
└── applications/
    ├── retail-store-cart.yaml
    ├── retail-store-catalog.yaml
    ├── retail-store-checkout.yaml
    ├── retail-store-orders.yaml
    └── retail-store-ui.yaml
```

Each Application manages its corresponding Helm chart.

| Argo CD Application | Source chart path |
|---|---|
| retail-store-cart | `src/cart/chart` |
| retail-store-catalog | `src/catalog/chart` |
| retail-store-checkout | `src/checkout/chart` |
| retail-store-orders | `src/orders/chart` |
| retail-store-ui | `src/ui/chart` |

### GitHub repository customization

The original application configurations referenced the instructor's repository.

For this implementation, the repository references in the Argo CD project and all five Application manifests were changed to my own GitHub fork:

`https://github.com/soumyaranjan-dev57/srb-retail-store-sample-app.git`

This ensured that the GitOps deployment workflow used my repository as its configuration source.

### GitOps workflow

The implementation follows this workflow:

```text
Configuration Change
        |
        v
Git Commit and Push
        |
        v
GitHub Repository
        |
        v
Argo CD Repository Monitoring
        |
        v
Application Synchronization
        |
        v
Kubernetes Resources
```

### GitOps validation

The following activities were performed:

- Configured the GitHub repository as the source for Argo CD.
- Created the dedicated Argo CD project.
- Configured five individual Applications.
- Verified application synchronization.
- Tested repository changes being reflected through the Argo CD workflow.

## 9. Application Deployment

The retail application was deployed in the Kubernetes namespace:

`retail-store`

### Application components

**UI**

Provides the browser-facing retail store interface.

**Catalog**

Manages the product catalogue functionality.

**Cart**

Provides shopping cart functionality.

**Checkout**

Handles the checkout portion of the application workflow.

**Orders**

Provides the order-related application functionality.

Each component was managed through its own Argo CD Application and Helm chart.

### Kubernetes workload verification

Application workloads were inspected using Kubernetes commands.

```bash
kubectl get pods -n retail-store
```

The application pods were verified as running and ready.

The deployed components were also inspected across the Kubernetes namespaces to validate the platform deployment.

## 10. Functional Testing

A successful Kubernetes deployment alone does not establish that an application is usable. Therefore, browser-based functional validation was also performed.

### Accessing the application

The UI service was accessed through Kubernetes port-forwarding:

```bash
kubectl port-forward svc/retail-store-ui 8080:80 -n retail-store
```

Browser URL:

`http://localhost:8080`

### Tested functionality

| Test | Verification |
|---|---|
| Homepage | Retail Store UI opened successfully |
| Product catalogue | Product listing displayed |
| Product details | Individual product details viewed |
| Demo order | Order placement tested |
| Order confirmation | Confirmation screen displayed successfully |

A demo order was placed successfully, and the order confirmation screen was displayed.

This validated the application workflow through the browser rather than relying only on Kubernetes pod status.

## 11. Technical Challenges and Resolutions

The implementation involved practical configuration and deployment challenges.

### Challenge 1: Terraform configuration correction

**Issue:** A local subnet reference in the Terraform configuration contained a typo.

**Resolution:** Corrected the reference in `main.tf` and validated the Terraform configuration.

### Challenge 2: Terraform provider compatibility

**Issue:** Provider configuration needed to match the syntax supported by the installed Helm provider version.

**Resolution:** Updated the Helm provider configuration and aligned the Terraform provider requirements.

### Challenge 3: Remote Helm chart download timeouts

**Issue:** Remote chart downloads timed out during deployment.

**Resolution:** Downloaded the required Helm chart archives locally and configured Terraform Helm releases to use local chart paths.


**Resolution:** Updated all relevant source repository references to my GitHub fork and verified the GitOps integration.

## 12. Verification Summary

The implementation and validation covered the following areas:

| Area | Implementation / Verification |
|---|---|
| AWS VPC | Provisioned through Terraform |
| Amazon EKS | Cluster provisioned |
| EKS Auto Mode | Configured |
| Terraform deployment | Successful apply |
| NGINX Ingress | Platform component deployed |
| cert-manager | Platform component deployed |
| Argo CD | Installed and configured |
| Argo CD Project | Created |
| Argo CD Applications | Five applications configured and deployed |
| GitHub integration | Personal repository configured as source |
| Kubernetes workloads | Application pods verified running and ready |
| GitOps workflow | Synchronization tested |
| Retail Store UI | Opened successfully in browser |
| Product catalogue | Tested |
| Product details | Tested |
| Demo order | Successfully tested |
| Order confirmation | Displayed successfully |

## 13. Repository Structure

The main implementation structure is:

```text
srb-retail-store-sample-app/
│
├── argocd/
│   ├── applications/
│   │   ├── retail-store-cart.yaml
│   │   ├── retail-store-catalog.yaml
│   │   ├── retail-store-checkout.yaml
│   │   ├── retail-store-orders.yaml
│   │   └── retail-store-ui.yaml
│   │
│   └── projects/
│       └── retail-store-project.yaml
│
├── terraform/
│   ├── addons.tf
│   ├── argocd.tf
│   ├── locals.tf
│   ├── main.tf
│   ├── outputs.tf
│   ├── security.tf
│   ├── variables.tf
│   ├── versions.tf
│   ├── argo-cd-5.51.6.tgz
│   └── ingress-nginx-4.12.1.tgz
│
├── src/
│   ├── cart/
│   ├── catalog/
│   ├── checkout/
│   ├── orders/
│   └── ui/
│
├── docs/
├── README.md
└── PROJECT-IMPLEMENTATION.md
```

The `src/` directory contains the application components and their Helm charts. The `terraform/` directory contains the infrastructure and platform provisioning configuration. The `argocd/` directory contains the GitOps project and application manifests.

## 14. GitHub Repository and Implementation Contributions

**Repository:**  
https://github.com/soumyaranjan-dev57/srb-retail-store-sample-app

The implementation-specific changes were committed and pushed to the `main` branch.

The work included:

- Customizing Terraform infrastructure and provider configuration.
- Updating Terraform Helm release configurations.
- Adding local Helm chart archives for deployment reliability.
- Configuring the Argo CD project.
- Updating all five Argo CD Applications to use my GitHub fork.
- Validating deployment and GitOps synchronization.
- Testing the application through browser access.

The original project README was preserved. This document provides a separate record of the implementation and engineering work.

## 15. Security and Operational Considerations

This project is a practical cloud deployment implementation. Before using a similar configuration for a production environment, additional operational controls should be reviewed.

Important considerations include:

- Keep AWS credentials, Kubernetes secrets and private keys out of GitHub.
- Use appropriate IAM permissions and least-privilege access.
- Protect Terraform state and sensitive outputs.
- Configure appropriate network access restrictions.
- Use production-grade secret management.
- Configure external DNS and TLS according to the deployment environment.
- Review AWS service availability and account-level restrictions.
- Monitor resource usage and associated AWS costs.
- Review Kubernetes and platform component versions before future upgrades.

The local chart archives are included as deployment dependencies. They should be reviewed and updated through a controlled versioning process.

## 16. Key Technical Learnings

This implementation provided practical experience in:

**Cloud Infrastructure**
- AWS VPC and EKS provisioning.
- Terraform modules and provider compatibility.
- EKS Auto Mode.

**Kubernetes Platform Engineering**
- Kubernetes namespaces and workloads.
- Helm-based platform installation.
- Ingress and certificate management.

**GitOps and Continuous Delivery**
- Argo CD installation and configuration.
- AppProject and multiple Application resources.
- GitHub repository integration.
- GitOps synchronization and deployment verification.

**Troubleshooting**
- Terraform configuration corrections.
- Helm provider compatibility.
- Remote chart download failures.
- Git repository source customization.
- AWS LoadBalancer provisioning restrictions.

**Application Validation**
- Kubernetes workload verification.
- Port-forward-based browser access.
- Product browsing and demo order workflow testing.

## 17. Conclusion

SRB Retail Store demonstrates an end-to-end cloud-native application deployment workflow using AWS, Terraform, Amazon EKS, Helm and Argo CD.

The implementation covered infrastructure provisioning, Kubernetes platform setup, GitOps configuration, integration with a personal GitHub repository and functional application testing.

Beyond deploying the application, the work involved adapting infrastructure configurations, resolving provider compatibility issues, handling Helm chart download failures, troubleshooting AWS service restrictions and validating the final application workflow.

The project represents practical experience in cloud infrastructure automation, Kubernetes operations and GitOps-based application delivery.

---

**Project:** SRB Retail Store  
**Repository:** https://github.com/soumyaranjan-dev57/srb-retail-store-sample-app  
**Documentation:** Project Implementation & Engineering Report
