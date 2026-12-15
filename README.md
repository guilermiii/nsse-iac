# NSSE — Not-So-Simple E-commerce (Infrastructure as Code)

![Terraform](https://img.shields.io/badge/Terraform-%3E%201.11.0-7B42BC?logo=terraform&logoColor=white)
![AWS Provider](https://img.shields.io/badge/AWS%20Provider-~%3E%206.0-FF9900?logo=amazonaws&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Multi--AZ%20%7C%20Zero--Trust-0284C7)
![Patching](https://img.shields.io/badge/Ops-AWS%20SSM%20Session%20%26%20Patch%20Manager-059669)

> [!IMPORTANT]
> **Autoria do Código e Uso de Inteligência Artificial**
> - **Desenvolvimento Manual do Código**: Todo o código presente neste repositório (arquivos HCL/Terraform, configurações de infraestrutura e scripts Shell) está sendo escrito e desenvolvido **manualmente** pelo autor à medida que estuda e acompanha as aulas práticas.
> - **Uso Estrito de LLM**: O uso de modelos de linguagem (LLM) neste repositório é restrito **exclusivamente** à geração e melhoria de documentação técnica, revisões gramaticais, elaboração de diagramas conceituais e estruturação pedagógica das anotações de estudo.

Repositório dedicado ao provisionamento e gerenciamento da infraestrutura em nuvem na **Amazon Web Services (AWS)** utilizando **Terraform** para o projeto **NSSE (Not-So-Simple E-commerce)**.

O código-fonte da aplicação de e-commerce será versionado e integrado a esta infraestrutura em etapas futuras.

---

## Sumário

- [Visão Geral da Arquitetura](#-visão-geral-da-arquitetura)
- [Stacks Terraform e Estados Isolados](#-stacks-terraform-e-estados-isolados)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Como Executar o Projeto](#-como-executar-o-projeto)
- [Segurança, Governança e Patching Automatizado](#-segurança-governança-e-patching-automatizado)
- [Caderno de Estudos e Anotações Técnicas](#-caderno-de-estudos-e-anotações-técnicas)

---

## 🏛️ Visão Geral da Arquitetura

A infraestrutura foi projetada seguindo pilares de **isolamento de estado (*blast radius* reduzido)**, **alta disponibilidade Multi-AZ**, **Zero-Trust operacional (sem SSH exposto)**, **escalabilidade via Auto Scaling Groups** e **patching automatizado com auditoria em S3**:

![Arquitetura de Infraestrutura AWS do NSSE](docs/images/nsse-architecture-overview.svg)

---

## 🧱 Stacks Terraform e Estados Isolados

Cada camada possui seu próprio diretório raiz e arquivo `.tfstate` remoto no Amazon S3 com criptografia (`encrypt = true`) e *state locking* nativo (`use_lockfile = true`), evitando acoplamento indesejado entre domínios:

| Ordem | Stack | Chave de Estado Remoto (`S3`) | Principais Recursos Provisionados | Status |
| :---: | :--- | :--- | :--- | :--- |
| **01** | [`backend/`](backend/) | `prod/main.tfstate` | Configuração do Remote Backend S3, `use_lockfile`, provider AWS com `STS AssumeRole` e `default_tags`. | Ativo |
| **02** | [`network/`](network/) | `prod/network.tfstate` | VPC (`10.0.0.0/24`), Internet Gateway, 2 Subnets Públicas + 2 Subnets Privadas (`us-east-1a` / `us-east-1b`), Elastic IPs, 2 NAT Gateways e Route Tables. | Ativo |
| **03** | [`server/`](server/) | `prod/server.tfstate` | Data Sources (VPC, Subnets, AMI Debian), módulo reutilizável `modules/ec2` (Launch Templates + ASGs Control Plane & Worker), IAM Instance Profile, Key Pair TLS, Security Groups e SSM Patch Manager + Bucket S3 de logs. | Ativo |
| **04** | [`serverless/`](serverless/) | `prod/serverless.tfstate` | Fundação da camada serverless (remote state e provider AWS configurados), preparada para evolução com mensageria assíncrona e eventos (SQS/SNS/EventBridge). | Em evolução |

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
├── serverless/                             # 04. Camada Serverless e Mensageria (em evolução)
│   ├── main.tf                             # Backend s3 (prod/serverless.tfstate) e provider AWS
│   ├── variables.tf                        # Variáveis de região, assume_role, tags e remote_backend
│   └── outputs.tf                          # Outputs da camada serverless
│
├── docs/
│   └── images/                             # Diagramas técnicos padronizados em estilo canvas (SVG)
│       ├── nsse-architecture-overview.svg
│       ├── nsse-provisioning-pipeline.svg
│       └── nsse-ssm-patching-flow.svg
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
- [AWS CLI](https://aws.amazon.com/cli/) configurado com credenciais ou perfil autorizado a realizar `sts:AssumeRole`.
- [Session Manager Plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html) (opcional, recomendado para acessar as instâncias EC2 privadas via terminal sem SSH).
- Bucket S3 de estado remoto previamente criado na conta AWS de destino.

### Ordem de Provisionamento

Para respeitar as dependências entre camadas (como a leitura da VPC e das subnets privadas via *Data Sources* na stack `server/`), execute as stacks na sequência abaixo:

![Ordem de Provisionamento das Stacks Terraform](docs/images/nsse-provisioning-pipeline.svg)

#### 1. Camada de Backend (`backend/`)

Valida e inicializa a base do estado remoto e autenticação com `AssumeRole`.

```bash
cd backend
cp terraform.tfvars.example terraform.tfvars
# Edite terraform.tfvars com region, tags e assume_role (arn e external_id)
terraform init
terraform plan
terraform apply
```

#### 2. Camada de Rede (`network/`)

Provisiona a VPC `10.0.0.0/24`, Internet Gateway, subnets públicas e privadas em `us-east-1a` e `us-east-1b`, Elastic IPs, NAT Gateways e tabelas de rotas.

```bash
cd ../network
cp terraform.tfvars.example terraform.tfvars
# Ajuste os blocos CIDR, AZs e credenciais de assume_role em terraform.tfvars
terraform init
terraform plan
terraform apply
```

#### 3. Camada de Servidores e Patching (`server/`)

Descobre a VPC e as subnets privadas via *Data Sources*, busca a AMI Debian, provisiona os Launch Templates e Auto Scaling Groups (Control Plane e Workers), configura o IAM Instance Profile, injeta o SSM Agent via `user_data` e ativa o ciclo de Patch Management com auditoria em S3.

```bash
cd ../server
cp terraform.tfvars.example terraform.tfvars
# Revise os parâmetros de ASG, Launch Template, Patch Group e assume_role
terraform init
terraform plan
terraform apply
```

#### 4. Camada Serverless (`serverless/`) — *Em evolução*

Atualmente contém a estrutura inicial de backend remoto (`prod/serverless.tfstate`) e provider AWS, pronta para receber os recursos de mensageria e processamento assíncrono nas próximas aulas.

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
