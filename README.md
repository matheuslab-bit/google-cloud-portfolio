# Portfólio Google Cloud

Labs de Google Cloud feitos com Terraform no meu próprio projeto: cada um foi implantado, testado e documentado com o que fiz e por quê.

[Português](README.md) | [English](README.en.md)

[![Terraform CI](https://github.com/matheuslab-bit/google-cloud-portfolio/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/matheuslab-bit/google-cloud-portfolio/actions/workflows/terraform-ci.yml)

## Em 30 segundos

- **7 labs de Terraform**: rede, VM privada, state remoto, monitoramento, Cloud Run, CI sem chave e Cloud NAT.
- **Tudo implantado de verdade** e testado, com a data e o resultado do teste no README de cada lab.
- **Segurança por padrão**: nenhuma VM com IP público, nenhuma chave de conta de serviço, acesso só pelo IAP.
- **Custo sob controle**: orçamento com alerta e recursos caros ligados só durante o teste.
- **Revisão automática** a cada pull request: validação, análise de segurança (Checkov) e `terraform plan`.

**Por onde começar:** [Lab 02 - VM privada](projects/02-secure-compute-engine/README.md), [Lab 06 - CI sem chave](projects/06-workload-identity-federation/README.md) e [Lab 04 - Alertas e orçamento](projects/04-monitoring-alerts/README.md).

## Labs

| # | Lab | O que resolve | Situação |
| --- | --- | --- | --- |
| 01 | [Rede VPC](projects/01-vpc-network/README.md) | Rede privada com sub-rede planejada | Implantado |
| 02 | [VM privada](projects/02-secure-compute-engine/README.md) | VM sem IP público, acessada só pelo IAP com OS Login | Implantado, acesso testado |
| 03 | [State do Terraform](projects/03-terraform-backend/README.md) | Bucket protegido com versões, trava e roteiro de recuperação | Implantado |
| 04 | [Monitoramento e orçamento](projects/04-monitoring-alerts/README.md) | Alertas de CPU, VM parada e mudança de permissão; orçamento mensal | Implantado, alertas testados |
| 05 | [Aplicação no Cloud Run](projects/05-cloud-run-app/README.md) | API em contêiner, privada, com segredo no Secret Manager | Implantado, chamada testada |
| 06 | [CI sem chave](projects/06-workload-identity-federation/README.md) | GitHub Actions acessando o Google Cloud com credencial temporária | Implantado, em uso no CI |
| 07 | [Cloud NAT](projects/07-cloud-nat/README.md) | Saída para a internet da VM privada, sem porta de entrada | Testado e destruído (liga quando preciso) |

## Como as peças se encaixam

```mermaid
flowchart LR
    eu([Eu]) -->|"SSH pelo IAP"| vm
    subgraph vpc["portfolio-vpc (Lab 01)"]
        sp["portfolio-subnet<br/>São Paulo · 10.10.0.0/24"]
        subgraph iowa["lab02-iowa-subnet · Iowa · 10.20.0.0/24"]
            vm["lab02-secure-vm<br/>sem IP público (Lab 02)"]
        end
    end
    vm -->|"saída, só quando preciso"| nat["Cloud NAT (Lab 07)"] --> internet((Internet))
    alertas["Alertas e orçamento (Lab 04)"] -.->|vigia| vm
    gh["GitHub Actions"] -->|"credencial temporária (Lab 06)"| plan["terraform plan"]
    plan --> state[("Bucket de state (Lab 03)")]
    run["API privada no Cloud Run (Lab 05)"]
```

- **Entrada:** só eu, pelo IAP, que confere a minha identidade antes de abrir a porta 22.
- **Saída:** a VM só fala com a internet quando o Cloud NAT existe.
- **State:** o bucket do Lab 03 guarda o state de todos os labs, um prefixo para cada.

## Diagrama de cada lab

Cores: azul é rede, verde é computação e aplicação, roxo é identidade e segredos, amarelo é o state do Terraform, laranja é monitoramento e custo, cinza é o que fica fora do projeto.

### 01 · Rede VPC

Detalhes no [README do lab](projects/01-vpc-network/README.md).

```mermaid
flowchart LR
    tf["Terraform do Lab 01"]:::fora
    subgraph vpc["VPC portfolio-vpc · modo custom, roteamento regional"]
        sub["Sub-rede portfolio-subnet<br/>10.10.0.0/24<br/>southamerica-east1 (São Paulo)"]:::rede
    end
    st["State no bucket do Lab 03<br/>labs/01-vpc-network"]:::state
    tf -->|cria| vpc
    tf -->|guarda o state| st
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 02 · VM privada

Detalhes no [README do lab](projects/02-secure-compute-engine/README.md).

```mermaid
flowchart LR
    eu["Eu<br/>gcloud compute ssh<br/>--tunnel-through-iap"]:::fora
    iap["IAP<br/>35.235.240.0/20"]:::ident
    subgraph vpc["portfolio-vpc / lab02-iowa-subnet · 10.20.0.0/24 · us-central1"]
        allow["Firewall: permite tcp/22<br/>só de 35.235.240.0/20<br/>prioridade 900"]:::rede
        deny["Firewall: bloqueia tcp/22<br/>de qualquer outra origem<br/>prioridade 901"]:::rede
        sa["Conta de serviço lab02-secure-vm<br/>sem papéis no projeto"]:::ident
        vm["VM lab02-secure-vm<br/>e2-micro, Debian 12<br/>sem IP público<br/>Shielded VM, OS Login"]:::comp
    end
    eu -->|SSH| iap
    iap -->|túnel tcp/22| allow
    allow -->|libera| vm
    deny -->|barra| vm
    sa -->|identidade da VM| vm
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 03 · State do Terraform

Detalhes no [README do lab](projects/03-terraform-backend/README.md).

```mermaid
flowchart LR
    tf["Terraform dos labs 01, 02, 04, 05, 06 e 07<br/>(backend gcs)"]:::fora
    ci["CI no GitHub (Lab 06)<br/>terraform plan"]:::fora
    self["Terraform do Lab 03<br/>state local"]:::fora
    subgraph bk["Bucket gcp-portfolio-tfstate-usc1-7f4e9a2c · us-central1"]
        pref["labs/01-vpc-network<br/>labs/02-secure-compute-engine<br/>labs/04-monitoring-alerts<br/>labs/05-cloud-run-app<br/>labs/06-workload-identity-federation<br/>labs/07-cloud-nat"]:::state
        prot["Versionamento; versões antigas apagadas após 90 dias<br/>Soft delete de 7 dias; acesso público bloqueado<br/>Trava .tflock; prevent_destroy"]:::state
    end
    tf -->|state e trava| bk
    ci -->|lê e trava só labs/| bk
    self -->|cria o bucket| bk
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 04 · Monitoramento e orçamento

Detalhes no [README do lab](projects/04-monitoring-alerts/README.md).

```mermaid
flowchart LR
    vm["VM lab02-secure-vm<br/>(Lab 02)"]:::comp
    aud["Cloud Audit Logs<br/>(Admin Activity)"]:::ident
    bill["Conta de faturamento"]:::fora
    cpu["Métrica de CPU<br/>instance/cpu/utilization"]:::mon
    up["Métrica de uptime<br/>instance/uptime"]:::mon
    lm["Métrica de log<br/>portfolio/iam_policy_changes"]:::mon
    a1["Alerta: CPU acima de 80%<br/>por 5 minutos"]:::mon
    a2["Alerta: VM sem dados<br/>por 5 minutos"]:::mon
    a3["Alerta de segurança:<br/>política IAM alterada"]:::mon
    bud["Orçamento mensal (padrão R$ 20)<br/>avisos em 50%, 90%, 100% e previsão"]:::mon
    mail["Canal de e-mail<br/>Portfolio alerts"]:::mon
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

### 05 · Aplicação no Cloud Run

Detalhes no [README do lab](projects/05-cloud-run-app/README.md).

```mermaid
flowchart LR
    dev["Eu<br/>docker build e push"]:::fora
    me["Eu<br/>chamada com token de identidade"]:::fora
    ar["Artifact Registry apps<br/>us-central1<br/>guarda as 5 versões recentes<br/>sem tag: apagada em 7 dias"]:::comp
    cr["Cloud Run status-api<br/>0 a 2 instâncias<br/>1 vCPU, 256 MiB, /healthz<br/>acesso público desligado"]:::comp
    sa["Conta de serviço<br/>lab05-status-api"]:::ident
    sec["Secret Manager<br/>lab05-app-greeting<br/>valor colocado com gcloud,<br/>fora do state"]:::ident
    dev -->|imagem| ar
    ar -->|baixa a imagem| cr
    me -->|HTTPS com token| cr
    sa -->|roda como| cr
    sa -->|secretAccessor| sec
    sec -->|APP_GREETING| cr
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 06 · CI sem chave

Detalhes no [README do lab](projects/06-workload-identity-federation/README.md).

```mermaid
flowchart LR
    gh["GitHub Actions<br/>pull request neste repositório"]:::fora
    subgraph pool["Pool github-actions"]
        prov["Provedor OIDC github-oidc<br/>aceita só PRs deste repositório<br/>(ID fixo)"]:::ident
    end
    sa["Conta de serviço<br/>github-terraform-plan<br/>sem chave"]:::ident
    roles["Papéis só de leitura: Compute, IAM,<br/>Service Usage, Monitoring, Logging,<br/>Cloud Run, Artifact Registry,<br/>Secret Manager (metadados)"]:::ident
    bk["Bucket do state (Lab 03)<br/>objectUser só em labs/"]:::state
    gh -->|token OIDC| prov
    prov -->|assume a conta| sa
    sa -->|lê os labs| roles
    sa -->|lê e trava o state| bk
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

### 07 · Cloud NAT

Detalhes no [README do lab](projects/07-cloud-nat/README.md).

```mermaid
flowchart LR
    subgraph vpc["portfolio-vpc / lab02-iowa-subnet"]
        vm["VM lab02-secure-vm<br/>10.20.0.2, sem IP público"]:::comp
    end
    subgraph rt["Cloud Router lab07-nat-router (sem BGP)"]
        nat["Cloud NAT lab07-nat<br/>IP externo automático<br/>só a sub-rede do Lab 02, log só de erros"]:::rede
    end
    net["Internet<br/>(apt update)"]:::fora
    vm -->|só saída| nat
    nat -->|IP traduzido| net
    classDef rede fill:#A0C4FB,stroke:#6A8BBF,color:#14315E
    classDef comp fill:#B3E65F,stroke:#84AC43,color:#2F440B
    classDef ident fill:#B8ACFB,stroke:#7D6DD4,color:#231266
    classDef state fill:#FFE86D,stroke:#CBB333,color:#574900
    classDef mon fill:#FFB575,stroke:#CA7933,color:#542700
    classDef fora fill:#DDDDD8,stroke:#A8A8A0,color:#434339
```

## Custo

A meta é gastar menos de US$ 10 por mês. A VM `e2-micro`, o disco e o bucket ficam em Iowa, no nível gratuito. O Cloud Run desliga quando ninguém chama. O Cloud NAT, que cobra por hora, só existe durante o uso. O orçamento do Lab 04 avisa por e-mail se o gasto previsto passar do limite.

## O que mais tem aqui

| Pasta | O que tem |
| --- | --- |
| [`scripts/`](scripts/README.md) | Dois scripts com `gcloud`, só de leitura: auditoria de segurança e caça a recursos esquecidos que continuam cobrando |
| [`dicas/`](dicas/README.md) | Comandos do `gcloud`, boas práticas de Terraform, segurança, custos, erros comuns e estudo para a certificação ACE |
| [`ROADMAP.md`](ROADMAP.md) | O que já fiz, com datas, e o que vem depois |

## Como trabalho

- **Tudo no Terraform**, com a versão do provider fixada e os lock files no Git.
- **As entradas são validadas** (ID do projeto, faixas de IP, e-mail) antes de qualquer chamada à nuvem.
- **Risco aceito fica escrito.** Quando ignoro um alerta do Checkov, o motivo fica num comentário ao lado do recurso. Quando o Checkov tem razão, corrijo o código.
- **Nenhum segredo no Git**: nada de state, `terraform.tfvars` ou chaves.

## Sobre mim

Trabalho com TI desde 2014: Windows Server, Active Directory, redes e, hoje, telecom e VoIP como analista N2. Os meus labs de infraestrutura Microsoft ficam no [microsoft-infra-labs](https://github.com/matheuslab-bit/microsoft-infra-labs).

[LinkedIn](https://linkedin.com/in/matheus-s-ti) · [matheus.silva.gcp@gmail.com](mailto:matheus.silva.gcp@gmail.com)
