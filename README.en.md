# Google Cloud Portfolio

Google Cloud labs built with Terraform on my own project: each one deployed, tested and documented with what I did and why.

[Português](README.md) | [English](README.en.md)

[![Terraform CI](https://github.com/matheuslab-bit/google-cloud-portfolio/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/matheuslab-bit/google-cloud-portfolio/actions/workflows/terraform-ci.yml)

## In 30 seconds

- **7 Terraform labs**: network, private VM, remote state, monitoring, Cloud Run, keyless CI and Cloud NAT.
- **Actually deployed** and tested, with the date and test result in each lab's README.
- **Secure by default**: no VM with a public IP, no service account keys, access only through IAP.
- **Cost under control**: a budget with alerts, and expensive resources only exist while I test them.
- **Automatic review** on every pull request: validation, security scan (Checkov) and `terraform plan`.

The lab write-ups are in Brazilian Portuguese; the code and its comments are in English.

## Labs

| # | Lab | What it solves | Status |
| --- | --- | --- | --- |
| 01 | [VPC network](projects/01-vpc-network/README.md) | Custom-mode VPC with a planned subnet | Deployed |
| 02 | [Private VM](projects/02-secure-compute-engine/README.md) | VM with no public IP, reachable only through IAP with OS Login | Deployed, access tested |
| 03 | [Terraform state](projects/03-terraform-backend/README.md) | Hardened bucket with versioning, locking and a recovery runbook | Deployed |
| 04 | [Monitoring and budget](projects/04-monitoring-alerts/README.md) | CPU, VM-down and IAM-change alerts; monthly budget | Deployed, alerts tested |
| 05 | [Cloud Run app](projects/05-cloud-run-app/README.md) | Private containerized API with a Secret Manager secret | Deployed, call tested |
| 06 | [Keyless CI](projects/06-workload-identity-federation/README.md) | GitHub Actions reaching Google Cloud with short-lived credentials | Deployed, used by CI |
| 07 | [Cloud NAT](projects/07-cloud-nat/README.md) | Outbound internet for the private VM, no inbound path | Tested and destroyed (on when needed) |

## Diagram of each lab

Colors: blue is networking, green is compute and apps, purple is identity and secrets, yellow is Terraform state, orange is monitoring and cost, grey is what sits outside the project.

### 01 · VPC network

Details in the [lab README](projects/01-vpc-network/README.md).

```mermaid
flowchart LR
    tf["Lab 01 Terraform"]:::fora
    subgraph vpc["VPC portfolio-vpc · custom mode, regional routing"]
        sub["Subnet portfolio-subnet<br/>10.10.0.0/24<br/>southamerica-east1 (São Paulo)"]:::rede
    end
    st["State in the Lab 03 bucket<br/>labs/01-vpc-network"]:::state
    tf -->|creates| vpc
    tf -->|stores state| st
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 02 · Private VM

Details in the [lab README](projects/02-secure-compute-engine/README.md).

```mermaid
flowchart LR
    eu["Me<br/>gcloud compute ssh<br/>--tunnel-through-iap"]:::fora
    iap["IAP<br/>35.235.240.0/20"]:::ident
    subgraph vpc["portfolio-vpc / lab02-iowa-subnet · 10.20.0.0/24 · us-central1"]
        allow["Firewall: allow tcp/22<br/>only from 35.235.240.0/20<br/>priority 900"]:::rede
        deny["Firewall: deny tcp/22<br/>from any other source<br/>priority 901"]:::rede
        sa["Service account lab02-secure-vm<br/>no project roles"]:::ident
        vm["VM lab02-secure-vm<br/>e2-micro, Debian 12<br/>no public IP<br/>Shielded VM, OS Login"]:::comp
    end
    eu -->|SSH| iap
    iap -->|tcp/22 tunnel| allow
    allow -->|allows| vm
    deny -->|blocks| vm
    sa -->|VM identity| vm
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 03 · Terraform state

Details in the [lab README](projects/03-terraform-backend/README.md).

```mermaid
flowchart LR
    tf["Terraform for labs 01, 02, 04, 05, 06 and 07<br/>(gcs backend)"]:::fora
    ci["GitHub CI (Lab 06)<br/>terraform plan"]:::fora
    self["Lab 03 Terraform<br/>local state"]:::fora
    subgraph bk["Bucket gcp-portfolio-tfstate-usc1-7f4e9a2c · us-central1"]
        pref["labs/01-vpc-network<br/>labs/02-secure-compute-engine<br/>labs/04-monitoring-alerts<br/>labs/05-cloud-run-app<br/>labs/06-workload-identity-federation<br/>labs/07-cloud-nat"]:::state
        prot["Versioning; old versions deleted after 90 days<br/>7-day soft delete; public access blocked<br/>.tflock locking; prevent_destroy"]:::state
    end
    tf -->|state and lock| bk
    ci -->|reads and locks only labs/| bk
    self -->|creates the bucket| bk
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 04 · Monitoring and budget

Details in the [lab README](projects/04-monitoring-alerts/README.md).

```mermaid
flowchart LR
    vm["VM lab02-secure-vm<br/>(Lab 02)"]:::comp
    aud["Cloud Audit Logs<br/>(Admin Activity)"]:::ident
    bill["Billing account"]:::fora
    cpu["CPU metric<br/>instance/cpu/utilization"]:::mon
    up["Uptime metric<br/>instance/uptime"]:::mon
    lm["Log-based metric<br/>portfolio/iam_policy_changes"]:::mon
    a1["Alert: CPU above 80%<br/>for 5 minutes"]:::mon
    a2["Alert: VM with no data<br/>for 5 minutes"]:::mon
    a3["Security alert:<br/>IAM policy changed"]:::mon
    bud["Monthly budget (default R$ 20)<br/>alerts at 50%, 90%, 100% and forecast"]:::mon
    mail["Email channel<br/>Portfolio alerts"]:::mon
    vm --> cpu --> a1 --> mail
    vm --> up --> a2 --> mail
    aud -->|SetIamPolicy| lm --> a3 --> mail
    bill --> bud --> mail
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 05 · Cloud Run app

Details in the [lab README](projects/05-cloud-run-app/README.md).

```mermaid
flowchart LR
    dev["Me<br/>docker build and push"]:::fora
    me["Me<br/>call with an identity token"]:::fora
    ar["Artifact Registry apps<br/>us-central1<br/>keeps the 5 latest versions<br/>untagged: deleted after 7 days"]:::comp
    cr["Cloud Run status-api<br/>0 to 2 instances<br/>1 vCPU, 256 MiB, /healthz<br/>public access off"]:::comp
    sa["Service account<br/>lab05-status-api"]:::ident
    sec["Secret Manager<br/>lab05-app-greeting<br/>value set with gcloud,<br/>kept out of the state"]:::ident
    dev -->|image| ar
    ar -->|pulls the image| cr
    me -->|HTTPS with token| cr
    sa -->|runs as| cr
    sa -->|secretAccessor| sec
    sec -->|APP_GREETING| cr
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 06 · Keyless CI

Details in the [lab README](projects/06-workload-identity-federation/README.md).

```mermaid
flowchart LR
    gh["GitHub Actions<br/>pull request in this repository"]:::fora
    subgraph pool["Pool github-actions"]
        prov["OIDC provider github-oidc<br/>accepts only this repository's PRs<br/>(fixed ID)"]:::ident
    end
    sa["Service account<br/>github-terraform-plan<br/>no key"]:::ident
    roles["Read-only roles: Compute, IAM,<br/>Service Usage, Monitoring, Logging,<br/>Cloud Run, Artifact Registry,<br/>Secret Manager (metadata)"]:::ident
    bk["State bucket (Lab 03)<br/>objectUser only on labs/"]:::state
    gh -->|OIDC token| prov
    prov -->|impersonates| sa
    sa -->|reads the labs| roles
    sa -->|reads and locks state| bk
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 07 · Cloud NAT

Details in the [lab README](projects/07-cloud-nat/README.md).

```mermaid
flowchart LR
    subgraph vpc["portfolio-vpc / lab02-iowa-subnet"]
        vm["VM lab02-secure-vm<br/>10.20.0.2, no public IP"]:::comp
    end
    subgraph rt["Cloud Router lab07-nat-router (no BGP)"]
        nat["Cloud NAT lab07-nat<br/>automatic external IP<br/>Lab 02 subnet only, errors-only logging"]:::rede
    end
    net["Internet<br/>(apt update)"]:::fora
    vm -->|outbound only| nat
    nat -->|translated IP| net
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

## About me

I have worked in IT since 2014: Windows Server, Active Directory, networking and, today, Tier 2 telecom and VoIP. My Microsoft infrastructure labs live in [microsoft-infra-labs](https://github.com/matheuslab-bit/microsoft-infra-labs).

[LinkedIn](https://linkedin.com/in/matheus-s-ti) · [matheus.silva.gcp@gmail.com](mailto:matheus.silva.gcp@gmail.com)
