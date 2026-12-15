# NSSE — Not-So-Simple E-commerce (Infrastructure as Code)

![Terraform](https://img.shields.io/badge/Terraform-%3E%201.11.0-7B42BC?logo=terraform&logoColor=white)
![AWS Provider](https://img.shields.io/badge/AWS%20Provider-~%3E%206.0-FF9900?logo=amazonaws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Target-Kubernetes%20%28kubeadm%20%2B%20Ansible%29-326CE5?logo=kubernetes&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Multi--AZ%20%7C%20Zero--Trust-0284C7)

> [!IMPORTANT]
> **Autoria do Código e Uso de Inteligência Artificial**
> - **Desenvolvimento Manual do Código**: Todo o código presente neste repositório (arquivos HCL/Terraform, configurações de infraestrutura e scripts Shell) está sendo escrito e desenvolvido **manualmente** pelo autor à medida que estuda e acompanha as aulas práticas.
> - **Uso Estrito de LLM**: O uso de modelos de linguagem (LLM) neste repositório é restrito **exclusivamente** à geração e melhoria de documentação técnica, revisões gramaticais, elaboração de diagramas conceituais e estruturação pedagógica das anotações de estudo.

Repositório dedicado ao provisionamento e gerenciamento da infraestrutura em nuvem na **Amazon Web Services (AWS)** para o projeto **NSSE (Not-So-Simple E-commerce)**, desenvolvido passo a passo com **Terraform** e, nas etapas finais, **Ansible** para bootstrap de um **Cluster Kubernetes Production-Grade com `kubeadm`**.

O projeto acompanha e tem como referência de entrega final o repositório do curso [kenerry-serain/not-so-simple-ecommerce-iac](https://github.com/kenerry-serain/not-so-simple-ecommerce-iac/), incorporando modernizações ao longo do caminho (como *state locking* nativo do S3 via `use_lockfile = true` no Terraform `> 1.11.0` e AWS Provider `~> 6.0`).

---

## Sumário

- [Arquitetura Final Alvo (Visão End-to-End)](#-arquitetura-final-alvo-visão-end-to-end)
- [Arquitetura Implementada Atualmente](#-arquitetura-implementada-atualmente)
- [Roadmap de Evolução e Stacks Terraform](#-roadmap-de-evolução-e-stacks-terraform)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Como Executar o Projeto](#-como-executar-o-projeto)
- [Segurança, Governança e Patching Automatizado](#-segurança-governança-e-patching-automatizado)
- [Caderno de Estudos e Anotações Técnicas](#-caderno-de-estudos-e-anotações-técnicas)

---

## 🎯 Arquitetura Final Alvo (Visão End-to-End)

Ao final do projeto, a infraestrutura na AWS sustentará todo o ecossistema do e-commerce de forma escalável, segura e orientada a eventos, dividida em **5 fluxos principais**:

![Arquitetura Final Alvo do NSSE na AWS](docs/images/nsse-target-architecture.svg)

1. **DNS & Borda Segura**: **Amazon Route 53** (Hosted Zone) direciona o tráfego para o **Amazon CloudFront**, protegido por **AWS WAF** e certificados TLS gerenciados pelo **AWS Certificate Manager (ACM)**.
2. **Entrega Estática & Balanceamento**: O CloudFront serve o frontend estático diretamente de um bucket **Amazon S3** privado e encaminha requisições dinâmicas para o **Elastic Load Balancing (ELB)** (também protegido via ACM).
3. **Compute, Observabilidade & Kubernetes (`kubeadm`)**: O ELB distribui tráfego para as instâncias **EC2** em **Auto Scaling Groups** (monitoradas e escaladas com **Amazon CloudWatch + Metrics Insights**), onde o **Ansible** (via inventário dinâmico `aws_ec2`) provisiona o cluster **Kubernetes (`kubeadm`)**.
4. **Container Registry & Workloads**: Os nós do cluster realizam pull das imagens dos microsserviços (`Main API`, `InvoiceGenerator`, `Notificator`) diretamente do **Amazon ECR**.
5. **Dados, Segredos & Mensageria Assíncrona**:
   - **Armazenamento & Bancos**: **Amazon S3** (relatórios, notas fiscais e logs), **AWS Secrets Manager** (credenciais rotacionáveis), **Amazon Aurora** (relacional) e **Amazon DocumentDB** (compatível com MongoDB).
   - **Eventos & Filas (Order Confirmed Flow)**: **Amazon SNS** (`OrderConfirmedTopic`) em padrão *fan-out* para filas **Amazon SQS** (`InvoiceQueue`, `EmailNotificationQueue`, `ProductStockQueue`) com suporte a DLQ e envio transacional via **Amazon SES**.

---

## 🏛️ Arquitetura Implementada Atualmente

Abaixo está o recorte exato da infraestrutura **já codificada neste repositório** (`backend/`, `network/`, `server/` e scaffold de `serverless/`), com foco em isolamento de estado, alta disponibilidade Multi-AZ, Zero-Trust via AWS SSM e automação de patching:

![Arquitetura Implementada Atualmente no NSSE](docs/images/nsse-architecture-overview.svg)

---

## 🗺️ Roadmap de Evolução e Stacks Terraform

Cada camada mantém seu próprio arquivo `.tfstate` remoto no Amazon S3 (`encrypt = true` e `use_lockfile = true`), isolando o raio de impacto (*blast radius*) entre domínios:

| Ordem | Camada / Stack | Estado Remoto (`S3`) | Recursos e Escopo | Status |
| :---: | :--- | :--- | :--- | :--- |
| **01** | [`backend/`](backend/) | `prod/main.tfstate` | Remote Backend S3 com `use_lockfile = true`, provider AWS (`~> 6.0`), `STS AssumeRole` e `default_tags`. | ✅ Concluído |
| **02** | [`network/`](network/) | `prod/network.tfstate` | VPC (`10.0.0.0/24`), Internet Gateway, 2 Subnets Públicas + 2 Privadas (`us-east-1a` / `us-east-1b`), Elastic IPs, 2 NAT Gateways e Route Tables. | ✅ Concluído |
| **03** | [`server/`](server/) | `prod/server.tfstate` | Data Sources (VPC, Subnets, AMI Debian), módulo reutilizável `modules/ec2` (Launch Templates + ASGs Control Plane & Worker), IAM Instance Profile, Key Pair TLS, Security Groups e SSM Patch Manager + S3 Logs (`logs-bucket-nsse`). | ✅ Concluído |
| **04** | [`serverless/`](serverless/) | `prod/serverless.tfstate` | Fundação de backend remoto e provider AWS prontos; evolução para mensageria (**SQS**, **SNS**, **SES**), bancos (**Aurora**, **DocumentDB**), **Secrets Manager**, **S3** e **Lambdas**. | 🚧 Em andamento |
| **05** | `site/` | `prod/site.tfstate` | Hospedagem de frontend estático em **S3**, distribuição global **CloudFront**, **AWS WAF**, **ACM** e apontamento DNS no **Route 53**. | 📋 Planejado |
| **06** | `observability/` | `prod/observability.tfstate` | Dashboards, alarmes e métricas avançadas com **Amazon CloudWatch** e **Metrics Insights** integrados ao Auto Scaling. | 📋 Planejado |
| **07** | `ansible/` | *(Inventário dinâmico `aws_ec2`)* | Playbooks e roles para bootstrap do cluster **Kubernetes (`kubeadm`)** nas EC2 privadas e acesso local ao `kube-apiserver` via **SSM Port Forwarding (`6443`)**. | 📋 Planejado |

---

## 📁 Estrutura do Repositório

```text
nsse-iac/
├── backend/                                # 01. Remote Backend S3 e autenticação base
│   ├── main.tf                             # Backend s3 (prod/main.tfstate) e provider AWS
│   ├── variables.tf                        # Declaração de região, tags e assume_role
│   └── terraform.tfvars.example            # Modelo de variáveis do backend
│
├── network/                                # 02. Camada de Rede Multi-AZ (VPC 10.0.0.0/24)
│   ├── main.tf                             # Backend s3 (prod/network.tfstate) e provider AWS
│   ├── vpc.tf                              # Recurso aws_vpc (nsse-vpc)
│   ├── vpc.internet-gateway.tf             # Internet Gateway (roteador de borda)
│   ├── vpc.public-subnets.tf               # Subnets públicas (10.0.0.0/27 e 10.0.0.64/27)
│   ├── vpc.private-subnets.tf              # Subnets privadas (10.0.0.32/27 e 10.0.0.96/27)
│   ├── ec2.eips.tf                         # Elastic IPs dedicados para os NAT Gateways
│   ├── vpc.nat_gateways.tf                 # NAT Gateways (1 por AZ pública)
│   ├── vpc.public-route-table.tf           # Tabela de rotas públicas -> IGW
│   ├── vpc.private-route-tables.tf         # Tabelas de rotas privadas -> NAT Gateway local
│   ├── outputs.tf                          # Exportação de IDs da VPC, subnets e gateways
│   ├── variables.tf                        # Variáveis estruturadas de rede
│   └── terraform.tfvars.example            # Exemplo de topologia CIDR e AZs
│
├── server/                                 # 03. Computação, IAM e Patch Management
│   ├── main.tf                             # Backend s3 (prod/server.tfstate) e provider AWS
│   ├── data.vpc.tf                         # Data Source para descoberta da VPC
│   ├── data.vpc.private-subnets.tf         # Data Source para descoberta das subnets privadas
│   ├── data.ec2-ami.tf                     # Data Source dinâmico da AMI Debian
│   ├── ec2.instance-profile.tf             # IAM Role + Instance Profile (AmazonSSMManagedInstanceCore)
│   ├── ec2.key-pair.tf                     # Par de chaves gerado via provider TLS (fallback)
│   ├── ec2.security-group-control-plane.tf # Security Group dedicado ao Control Plane
│   ├── ec2.security-group-worker.tf        # Security Group dedicado aos Workers
│   ├── ec2.instances.control-plane.tf      # Instanciação do módulo EC2 para Control Plane
│   ├── ec2.instances.worker.tf             # Instanciação do módulo EC2 para Workers
│   ├── ssm.patching.baseline.tf            # Patch Baseline Debian com blocos dynamic
│   ├── ssm.patching.patch-group.tf         # Associação Patch Group -> Baseline
│   ├── ssm.patching.association.tf         # State Manager Association (AWS-RunPatchBaseline)
│   ├── ssm.patching.association.logs.tf    # Bucket S3 (logs-bucket-nsse) + Bucket Policy restrita
│   ├── modules/
│   │   └── ec2/                            # Módulo reutilizável de computação EC2
│   │       ├── ec2.launch-template.tf      # Launch Template (EBS 20GB, API stop/termination protection)
│   │       ├── ec2.auto-scaling-group.tf   # ASG com instance_maintenance_policy (100%-200%)
│   │       ├── variables.tf
│   │       └── outputs.tf
│   ├── cli/
│   │   ├── control-plane-user-data.sh      # Bootstrap do AWS SSM Agent (Control Plane)
│   │   └── worker-user-data.sh             # Bootstrap do AWS SSM Agent (Workers)
│   ├── outputs.tf
│   ├── variables.tf
│   └── terraform.tfvars.example
│
├── serverless/                             # 04. Camada Serverless e Mensageria (em andamento)
│   ├── main.tf                             # Backend s3 (prod/serverless.tfstate) e provider AWS
│   ├── variables.tf                        # Variáveis de região, assume_role, tags e remote_backend
│   └── outputs.tf                          # Outputs da camada serverless
│
├── docs/
│   └── images/                             # Diagramas técnicos padronizados em estilo canvas (SVG)
│       ├── nsse-target-architecture.svg    # Arquitetura final alvo (5 fluxos end-to-end)
│       ├── nsse-architecture-overview.svg  # Arquitetura atualmente implementada
│       ├── nsse-provisioning-pipeline.svg  # Ordem de execução das stacks Terraform
│       └── nsse-ssm-patching-flow.svg      # Fluxo de Patch Management e auditoria S3
│
└── notes/                                  # Caderno de Estudos, Arquitetura e Diagramas (Obsidian)
    ├── terraform.md
    ├── aws-network.md
    ├── aws-compute.md
    ├── patch-managing.md
    ├── storage.md
    ├── aws-messaging.md
    └── images/                             # Diagramas conceituais dos módulos de estudo
```

---

## 🚀 Como Executar o Projeto

### Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/downloads) instalado (versão `> 1.11.0`, requerida para `use_lockfile = true` no backend S3).
- [AWS CLI](https://aws.amazon.com/cli/) configurado com credenciais ou perfil autorizado a realizar `sts:AssumeRole` (com `ExternalId`).
- [Session Manager Plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) (recomendado para acesso interativo às EC2 privadas e futuro *port forwarding* do `kube-apiserver`).
- Bucket S3 de estado remoto previamente criado na conta AWS de destino.

### Ordem de Provisionamento

Para respeitar as dependências entre camadas (como a leitura da VPC e das subnets privadas via *Data Sources* na stack `server/`), execute as stacks na sequência abaixo:

![Ordem de Provisionamento das Stacks Terraform](docs/images/nsse-provisioning-pipeline.svg)

#### 1. Camada de Backend (`backend/`)

```bash
cd backend
cp terraform.tfvars.example terraform.tfvars
# Edite terraform.tfvars com region, tags e assume_role (arn e external_id)
terraform init
terraform plan
terraform apply
```

#### 2. Camada de Rede (`network/`)

```bash
cd ../network
cp terraform.tfvars.example terraform.tfvars
# Ajuste os blocos CIDR, AZs e credenciais de assume_role em terraform.tfvars
terraform init
terraform plan
terraform apply
```

#### 3. Camada de Servidores e Patching (`server/`)

```bash
cd ../server
cp terraform.tfvars.example terraform.tfvars
# Revise os parâmetros de ASG, Launch Template, Patch Group e assume_role
terraform init
terraform plan
terraform apply
```

#### 4. Camada Serverless (`serverless/`) — *Em andamento*

```bash
cd ../serverless
terraform init
terraform plan
```

### Acesso Seguro às Instâncias (SSM Session Manager)

Com a stack `server/` provisionada, conecte-se às instâncias privadas diretamente pelo terminal sem abrir a porta 22:

```bash
aws ssm start-session --target <instance-id> --region us-east-1
```

### Ordem de Destruição (Teardown)

Para destruir o ambiente sem quebrar dependências entre camadas, execute o `terraform destroy` na **ordem inversa** (`serverless/` → `server/` → `network/`).

---

## 🔐 Segurança, Governança e Patching Automatizado

### Automação de Patching com AWS Systems Manager

A stack `server/` implementa governança contínua de atualizações de segurança para a frota Debian, utilizando **blocos dinâmicos aninhados** (`dynamic "approval_rule"` e `dynamic "patch_filter"`), execução controlada (`max_concurrency = 1`, `max_errors = 0`) e persistência de logs no S3 com *Least Privilege*:

![Fluxo Automatizado de Patch Management com AWS SSM](docs/images/nsse-ssm-patching-flow.svg)

### Pilares de Segurança Implementados

1. **Zero-Trust Operacional via AWS SSM Session Manager**:
   - Acesso remoto às instâncias EC2 via túnel TLS de saída (Outbound 443), eliminando exposição da porta 22 (SSH) e a necessidade de Bastion Hosts.
2. **Eliminação de Segredos Estáticos**:
   - Credenciais permanentes nunca são gravadas no Git (`terraform.tfvars` ignorado no `.gitignore`) nem no sistema operacional.
   - Autenticação do Terraform via `STS AssumeRole` com `external_id` e das instâncias EC2 via **IAM Instance Profile** (`AmazonSSMManagedInstanceCore`).
3. **Isolamento de Cargas em Subnets Privadas Multi-AZ**:
   - Instâncias de Control Plane e Workers operam sem IP público, com saída à internet exclusivamente via NAT Gateways dedicados por Zona de Disponibilidade.
4. **Resiliência e Proteção de Instâncias**:
   - Launch Templates configurados com `disable_api_stop = true` e `disable_api_termination = true`; Auto Scaling Groups com `instance_maintenance_policy` (`100%` a `200%`) garantindo substituição sem degradação de capacidade.
5. **Auditoria Restrita em S3 & State Locking Nativo**:
   - Bucket `logs-bucket-nsse` protegido por Bucket Policy permitindo exclusivamente `s3:PutObject` a partir da `aws_iam_role.instance_role`.
   - Proteção contra execuções concorrentes do Terraform via `use_lockfile = true` nativo do S3, dispensando tabelas DynamoDB legadas.

---

## 📚 Caderno de Estudos e Anotações Técnicas

O diretório [`notes/`](notes/) reúne o caderno técnico do projeto (compatível com Obsidian), documentando fundamentos teóricos, trade-offs de arquitetura e diagramas conceituais estudados durante a construção do repositório:

| Guia | Tópicos Abordados |
| :--- | :--- |
| 📘 [**Terraform & Boas Práticas**](notes/terraform.md) | Remote Backend S3 com `use_lockfile` vs. DynamoDB, gestão de variáveis e segredos, pipeline de dependência de rede, provider TLS e `dynamic blocks`. |
| 🌐 [**Redes na AWS (Networking)**](notes/aws-network.md) | Planejamento CIDR, reserva de 5 IPs da AWS por subnet, VPC, alta disponibilidade Multi-AZ, NAT Gateway (Egress) vs. Internet Gateway (Borda). |
| 💻 [**Computação na AWS (EC2, ASG & SSM)**](notes/aws-compute.md) | Ciclo de vida de AMIs, Launch Templates, Auto Scaling Groups e políticas de manutenção, IAM Instance Profile e acesso Zero-Trust via SSM Session Manager. |
| 🛡️ [**Gerenciamento e Patching com SSM**](notes/patch-managing.md) | Patch Baselines, regras de aprovação automática, Patch Groups, State Manager vs. Run Command, documento `AWS-RunPatchBaseline` e auditoria em S3 vs. CloudWatch. |
| 💾 [**Armazenamento na AWS (Storage)**](notes/storage.md) | Matriz comparativa entre Instance Store, Amazon EBS (gp3/io2), armazenamento compartilhado (EFS/FSx) e Amazon S3 (segurança, versionamento e lifecycle). |
| 📨 [**Mensageria e Filas na AWS**](notes/aws-messaging.md) | Desacoplamento assíncrono em picos de tráfego (Black Friday), protocolos (AMQP/STOMP), idempotência, Dead Letter Queues (DLQ), Redrive Policy e trade-offs entre SQS, SNS, EventBridge e Kinesis/Kafka. |
