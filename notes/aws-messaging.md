# AWS Messaging — Filas, Mensageria e Eventos

Conceito de filas e mensageria: é uma maneira de mantermos a resiliência pensando em cenários de pico — por exemplo, uma Black Friday. Filas são utilizadas em cenários de trabalhos assíncronos, que não precisam de um retorno imediato. Um exemplo disso em uma aplicação real é a compra em um e-commerce: a nota fiscal chega bem depois de realizarmos a compra, ou seja, a partir do momento que o pagamento é confirmado, é dado baixa no estoque, o status do pedido é trocado de pendente para pago e a nota fiscal entra em uma fila que será disparada de tempos em tempos contendo pedidos de nota fiscal de diferentes clientes. Nisso o sistema já seguiu seu fluxo normalmente; se fosse de forma síncrona, o usuário ficaria aguardando na tela enquanto todo o backend processa, o que elevaria os gastos absurdamente com escalabilidade e poder computacional — em um cenário de Black Friday nem se fala. O diagrama apresentado no curso propõe que seja desacoplado e escalável.

## Mensageria

Em termos simples, refere-se à troca de mensagens entre sistemas através de um intermediário, ou seja, um *middleware*, o que permite a comunicação entre diferentes sistemas em diferentes linguagens. Baseia-se no conceito de produtor e consumidor. Pra definir isso de uma maneira mais simples, seria como aquelas notificações que recebemos no e-mail quando assinamos um jornal virtual (por exemplo, o *The News*): eu sou um consumidor do *The News*, que faz suas publicações, ou seja, sou um microsserviço que está "escutando", esperando ele publicar para que eu possa consumir aquela mensagem/conteúdo, que nesse caso seria a notícia enviada no e-mail. Esse exemplo da newsletter ilustra bem o modelo **Push** (o serviço empurra a notificação para os assinantes, como o SNS), diferente do modelo **Pull** de filas tradicionais (onde o consumidor vai ativamente buscar a mensagem na fila, como no SQS).

Levando para o rumo comercial, eu poderia ter o caso do e-commerce, em que quando o cliente paga, o sistema faz várias coisas de maneira assíncrona que o cliente não vê, como emissão de nota fiscal, envio do pedido pra logística atuar, atualização do estoque — tem várias coisas que podem ser utilizadas como exemplo.

Fidelis em seu blog fala: *"Estabelecer um canal comum entre o destinatário e o remetente da mensagem é uma premissa para que esse tipo de abordagem funcione bem."*

Ou seja, pra funcionar bem, os dois lados têm que utilizar um protocolo igual. Existem vários como JMS, AMQP, MQTT, STOMP e MSMQ. Os legais aqui são o **AMQP**, que é pra ser um protocolo universal (então basta verificar se a linguagem tem suporte; uma solução que utiliza desse protocolo é o RabbitMQ). Já o **STOMP** é um protocolo textual usado em brokers tradicionais como ActiveMQ e RabbitMQ (via plugin). O **Kafka**, por outro lado, não usa STOMP: ele utiliza seu próprio protocolo binário proprietário sobre TCP (*Kafka Wire Protocol*), otimizado para alto throughput e *zero-copy*.

Detalhes sobre os protocolos você encontra aí na internet — tem um artigo muito bom que fala sobre mensageria e os protocolos: <https://www.sensedia.com.br/post/o-que-e-mensageria-tudo-o-que-voce-precisa-saber>

> Aqui são minhas anotações de estudo de várias fontes diferentes; aqui está detalhado o que eu acho importante pra mim revisitar depois.

É comum ouvir o nome **Broker**, que seria o *middleware*, ou seja, alguma dessas soluções como Kafka e RabbitMQ.

O modelo de mensageria **point-to-point (ponto a ponto)** é sim muito utilizado — inclusive é o modelo do próprio Amazon SQS —, permitindo o envio de 1 para 1, onde cada mensagem entra na fila e é processada por um único consumidor por vez.

Outro modelo muito comum em sistemas de colegas e materiais de estudo é o **publish/subscribe (1 para N)**. Na GCP tem um recurso gerenciado de mensageria que chama Cloud Pub/Sub e implementa exatamente esse padrão; na AWS, o equivalente mais direto é o Amazon SNS (ou a combinação SNS + SQS), enquanto o SQS sozinho atua no modelo de fila ponto a ponto.

Para escalar esse serviço, é preciso utilizar vários servidores, onde a tecnologia vai gravar em vários servidores pra não perder a mensagem. Então, na hora do envio, pode ser que vá algo duplicado — não espere ordem aqui, pelo menos não no serviço **Standard**. Na AWS o SQS é **Standard** ou **FIFO**: o FIFO aplica aquela estrutura de dados que aprendemos na faculdade (*First In, First Out*). Quando trabalhamos com filas e mensageria, é praticamente obrigatório que a aplicação seja **idempotente**, ou seja, ela tem que conseguir lidar com mensagens que chegaram duplicadas, fora de ordem, etc.

O conceito de **Dead Letter Queues (DLQ)** é uma fila secundária destinada a erros: caso ocorra qualquer problema com alguma mensagem, deixamos configurado para mandar pra essa fila secundária; nela tomamos ações para investigar, tentar resolver e reprocessar componentes que estão com erros. Ajuda bastante no troubleshooting.

Na AWS é mais simples: traz *commodity* em algumas coisas, como esse processo da fila secundária, que é bem mais simples de criar e gerenciar utilizando o serviço deles do que fazer tudo na mão.

![Diagrama de arquitetura com fila principal e Dead Letter Queue (DLQ) na AWS](image.png)

Ah, vale não confundir dois nomes parecidos na AWS: a **Redrive Policy** (configurada na fila principal) é a regra que manda mensagens com falha da fila principal para a DLQ após atingir o limite de tentativas (`maxReceiveCount`); já o **DLQ Redrive** (recurso *"Start DLQ redrive"*, habilitado pela *Redrive Allow Policy* na DLQ) é o que permite reencaminhar as mensagens da DLQ de volta para a fila principal (ou outra fila) para tentar processar novamente depois de corrigir o erro.

---

## Guia Técnico e Trade-Offs (ajuda do geminelson)

### 1. O Ecossistema de Mensageria na AWS: Escolhendo a Ferramenta Correta

O primeiro erro comum em projetos iniciantes é tentar usar uma única ferramenta para resolver padrões de comunicação completamente distintos.

- **Amazon SQS (Fila Ponto a Ponto)**
  - **Conceito:** Comunicação 1 para 1 (modelo *Pull*). Uma mensagem entra na fila e apenas um único consumidor deve pegá-la, processá-la e removê-la.
  - **Quando usar:** Distribuição de tarefas assíncronas em segundo plano (*background jobs*), controle de fluxo e nivelamento de carga (*load leveling*).

- **Amazon SNS (Publicação/Assinatura — Pub/Sub)**
  - **Conceito:** Comunicação 1 para N (*Fan-out*, modelo *Push*). Um produtor envia uma mensagem para um tópico, e todos os múltiplos assinantes interessados (filas SQS, endpoints HTTP, Lambdas, e-mails, SMS) recebem cópias simultâneas.
  - **Quando usar:** Notificações em massa e quando vários subsistemas independentes precisam reagir ao mesmo evento.

- **Amazon EventBridge (Barramento de Eventos)**
  - **Conceito:** Roteador inteligente de eventos (*Event Bus*). Capaz de inspecionar o conteúdo (*payload*) do JSON e direcionar o evento para dezenas de serviços diferentes com base em regras detalhadas.
  - **Trade-off frente ao SNS:** O EventBridge oferece maior flexibilidade de roteamento, esquema estruturado (*Schema Registry*), *Archive & Replay* e integração nativa com centenas de serviços SaaS e AWS, porém tem latência ligeiramente superior ao SNS e limites de taxa de transferência mais baixos por padrão.

- **Amazon Kinesis / Amazon MSK (Managed Streaming for Apache Kafka)**
  - **Conceito:** Log sequencial *append-only* particionado (*Event Streaming*). As mensagens não são apagadas após o consumo; os dados persistem pelo tempo de retenção configurado e consumidores leem via ponteiros (*offsets*). Na AWS, o serviço gerenciado de Kafka é o **Amazon MSK** (inclusive no modo **MSK Serverless**).
  - **Trade-off frente ao SQS:** Kinesis e MSK suportam ordenação por partição em altíssima escala e permitem que novos consumidores leiam dados do passado (*replay*), mas exigem gestão mais complexa de *shards*/partições e balanceamento de consumidores.

- **Amazon MQ (Broker Gerenciado de Protocolos Abertos)**
  - **Conceito:** Serviço gerenciado para **Apache ActiveMQ** e **RabbitMQ**, com suporte nativo a protocolos abertos (**AMQP, MQTT, STOMP, OpenWire, JMS**).
  - **Quando usar:** Migrações *lift-and-shift* de aplicações legadas que já dependem desses protocolos e não podem ser reescritas para a API proprietária do SQS/SNS. Para projetos novos (*greenfield*) na AWS, prefira SQS/SNS pela escalabilidade serverless e menor carga operacional.

- **Orquestração vs. Coreografia (AWS Step Functions)**
  - **Coreografia (SQS / SNS / EventBridge):** Cada serviço reage de forma independente a eventos. Ótimo para baixo acoplamento, mas o fluxo global fica espalhado entre vários serviços.
  - **Orquestração (AWS Step Functions):** Um orquestrador central coordena etapas, retries, ramificações, timeouts e compensações (padrão *Saga*). Ideal quando o processo de negócio tem muitas etapas interdependentes e exige visibilidade centralizada do estado.

---

### 2. Boas Práticas e Trade-offs no Amazon SQS

#### A. Long Polling vs. Short Polling
- **Como funciona:** No *Short Polling* (`ReceiveMessageWaitTimeSeconds = 0`), a aplicação consulta o SQS e a AWS responde imediatamente, mesmo se a fila estiver vazia. No *Long Polling* (`ReceiveMessageWaitTimeSeconds` configurado entre `1` e `20` segundos), a conexão permanece aberta aguardando novas mensagens chegarem antes de responder.
- **Boa prática:** Configure sempre o **Long Polling** (idealmente em **20 segundos**).
- **O ganho:** Redução expressiva na fatura da AWS (o SQS cobra por requisição da API `ReceiveMessage`) e eliminação de consumo inútil de CPU nas aplicações consumidoras gerado por consultas vazias em loop.

#### B. Visibility Timeout (Tempo de Visibilidade)
- **Como funciona:** Quando um consumidor lê uma mensagem, o SQS não a apaga imediatamente; ele a torna invisível temporariamente para que outros consumidores não a peguem ao mesmo tempo.
- **O trade-off do dimensionamento:**
  - **Curto demais:** Se o processamento demorar 40 segundos e o tempo de visibilidade for de 30 segundos, a mensagem voltará a ficar visível enquanto o primeiro consumidor ainda está trabalhando nela. Um segundo consumidor pegará a mesma mensagem, gerando processamento duplicado desnecessário.
  - **Longo demais:** Se o consumidor falhar ou a máquina cair logo no início do processamento, a mensagem ficará travada e invisível durante todo esse período antes de outro consumidor poder tentar novamente.
- **Regra prática:** Defina o *Visibility Timeout* para pelo menos **6 vezes** o tempo médio de resposta da sua aplicação (ou do timeout da função Lambda), ou faça a aplicação estender o tempo via API (`ChangeMessageVisibility`) caso detecte tarefas mais longas.

#### C. Dead Letter Queue (DLQ) e Mensagens Venenosas (*Poison Pills*)
- **O problema:** Uma mensagem malformatada (ex.: um JSON corrompido que lança uma exceção não tratada) fará o consumidor quebrar repetidamente. O SQS recoloca a mensagem na fila, outro consumidor a lê, quebra novamente, e isso se repete infinitamente, travando recursos e poluindo métricas.
- **A solução:** Vincular obrigatoriamente uma **DLQ** (*Dead Letter Queue*) à fila principal com uma **Redrive Policy**.
- **Definição do `maxReceiveCount`:** Configura quantas vezes uma mensagem pode falhar antes de ser expulsa para a DLQ (geralmente entre **3 e 5 tentativas**). Números muito baixos (como 1) enviam mensagens para a DLQ em oscilações momentâneas de rede; números muito altos retardam o isolamento de falhas sistêmicas.
- **Regras importantes da DLQ no SQS:**
  - **Compatibilidade de tipo:** Uma fila **FIFO** só pode usar uma DLQ **FIFO**; uma fila **Standard** só pode usar uma DLQ **Standard**.
  - **Relógio de retenção:** O tempo de retenção da mensagem na DLQ conta **a partir da data em que ela entrou na fila principal** (não quando chegou à DLQ). Por isso, configure a retenção da DLQ para o máximo (**14 dias**) para não perder evidências durante a investigação.

#### D. Idempotência do Consumidor
- Em filas **SQS Standard**, a AWS garante a entrega pelo menos uma vez (*at-least-once delivery*). Isso significa que, por questões de redundância interna de servidores, a mesma mensagem vai chegar duplicada em algum momento da operação.
- **Princípio fundamental:** O consumidor precisa ser **idempotente**. Processar a mesma mensagem duas vezes deve produzir exatamente o mesmo efeito de processá-la uma vez só (ex.: salvar um identificador único de transação em cache/banco com verificação prévia antes de efetivar pagamentos ou envios).

#### E. Limites, Retenção e Delay Queues
- **Tamanho máximo da mensagem:** Atualmente **1 MiB** (1.048.576 bytes) tanto em Standard quanto em FIFO (historicamente era **256 KiB**, valor que ainda aparece em cursos e provas mais antigos). A cobrança é feita em **blocos de 64 KB** por operação.
  - **Padrão Claim Check:** Para payloads acima do limite (ex.: PDFs, vídeos, XMLs grandes), armazene o arquivo no **Amazon S3** e envie na fila apenas a referência/ponteiro (ou use a *SQS Extended Client Library*).
- **Retenção de mensagens:** Padrão de **4 dias**, configurável entre **1 minuto e 14 dias**.
- **Delay Queues e Message Timers:** Permitem atrasar a visibilidade inicial das mensagens entre **0 e 15 minutos** (útil quando você quer dar um tempo antes do primeiro processamento, na fila inteira ou por mensagem).

#### F. SQS FIFO na Prática
- **Nomenclatura:** O nome da fila precisa obrigatoriamente terminar com `.fifo`.
- **`MessageGroupId`:** Define o escopo de ordenação. As mensagens são entregues em ordem estrita **dentro do mesmo `MessageGroupId`**, enquanto grupos diferentes são processados em paralelo (ex.: usar `pedido_id` ou `cliente_id` como grupo evita gargalo global).
- **`MessageDeduplicationId` (ou *Content-Based Deduplication*):** Evita duplicatas na entrada durante uma janela fixa de **5 minutos**. Atenção: isso não substitui idempotência eterna na aplicação (uma mensagem reenviada após 6 minutos será aceita normalmente).
- **Throughput:** Padrão de **300 msg/s** sem batching (ou **3.000 msg/s** com lotes de 10 mensagens). Com o modo **High Throughput FIFO** habilitado, a escala sobe para dezenas de milhares de mensagens por segundo por região.

#### G. Batching e Tratamento de Falha Parcial (*Partial Batch Failure*)
- **Batching:** As APIs `SendMessageBatch`, `ReceiveMessage` e `DeleteMessageBatch` aceitam até **10 mensagens por chamada**, reduzindo custos em até **10x** e aumentando o throughput.
- **Falha parcial com AWS Lambda:** Ao conectar SQS ao Lambda (*Event Source Mapping*), habilite **`ReportBatchItemFailures`**. Sem essa opção, se 1 mensagem de um lote de 10 falhar, todas as 10 voltam para a fila e são reprocessadas; com ela, apenas o item com erro retorna para retry.

---

### 3. O Padrão Fan-Out e Recursos do Amazon SNS

Um dos erros mais comuns de acoplamento é fazer o serviço de origem enviar a mesma mensagem individualmente para 4 filas SQS diferentes de 4 equipes distintas. Se uma 5ª equipe precisar do dado, o código do serviço de origem precisa ser modificado e redeployado.

```text
                  +-------------------+
                  |  Serviço Produtor |
                  +---------+---------+
                            |
                   (Publica 1 vez só)
                            v
                  +-------------------+
                  |    Tópico SNS     |
                  +---------+---------+
                            |
          +-----------------+-----------------+
          |                                   |
          v                                   v
+-------------------+               +-------------------+
|     Fila SQS      |               |     Fila SQS      |
|  (Time de Vendas) |               |  (Time Antifraude)|
+---------+---------+               +---------+---------+
          |                                   |
          v                                   v
+-------------------+               +-------------------+
| Worker de Vendas  |               | Worker Antifraude |
+-------------------+               +-------------------+
```

- **Benefício:** O produtor só conhece o tópico do SNS. Novos times adicionam novas filas SQS como assinantes do tópico diretamente na infraestrutura, sem tocar em uma linha do código de quem envia a mensagem.
- **Isolamento de falhas (*Blast Radius*):** Se o time Antifraude tiver uma pane e parar de consumir da sua fila SQS, a fila do time de Vendas continua funcionando normalmente, sem acúmulo nem impacto cruzado.
- **Message Filtering (*Filter Policies*):** Permite configurar regras JSON por assinatura no SNS (filtrando por atributos ou pelo corpo da mensagem) para que cada fila SQS receba **apenas** os eventos relevantes para aquele serviço — reduzindo drasticamente custo de SQS e desperdício de CPU descartando mensagens no consumidor.
- **SNS FIFO:** Oferece ordenação estrita e deduplicação no fan-out, porém **só aceita filas Amazon SQS (FIFO ou Standard) como assinantes** — não entrega diretamente para Lambda, HTTP/HTTPS, e-mail ou SMS (para acionar Lambda em modo FIFO, conecte `SNS FIFO -> SQS FIFO -> Lambda`).

---

### 4. Boas Práticas de Segurança, Rede e Políticas de Acesso

- **Criptografia em Repouso (SSE-SQS vs. SSE-KMS):**
  - Por padrão, o SQS já habilita **SSE-SQS** (*Server-Side Encryption* usando chaves gerenciadas pelo próprio SQS), que é gratuito e não gera chamadas ao KMS. Quando há requisitos mais rígidos de governança/auditoria, utiliza-se **SSE-KMS** (AWS KMS).
  - **Trade-off:** SSE-SQS é gratuito e sem fricção de configuração. Já o SSE-KMS com a chave gerenciada pela AWS (`alias/aws/sqs`) **NÃO é gratuito** — ele cobra pelas chamadas de API ao KMS (custo que pode ser bastante reduzido configurando o *Data Key Reuse Period*). Usar uma chave gerenciada pelo cliente (**CMK**) adiciona o custo mensal da chave além das chamadas de API, mas é obrigatório quando você precisa de acesso *cross-account*, políticas de chave mais granulares, rotação customizada e auditoria fina no CloudTrail sobre quem lê e descriptografa mensagens.
- **Criptografia em Trânsito (TLS):**
  - Sempre adicione uma regra de `Deny` na *Queue Policy* / *Topic Policy* condicionada a `aws:SecureTransport: false` para garantir que todas as comunicações trafeguem exclusivamente via HTTPS/TLS.
- **Isolamento de Rede (VPC Endpoints / AWS PrivateLink):**
  - Para consumidores rodando em subnets privadas (EC2, ECS, EKS, Lambda em VPC), configure **Interface VPC Endpoints** para SQS e SNS. Isso evita que o tráfego saia pela internet pública e elimina custos de transferência de dados pelo NAT Gateway.
- **IAM Roles vs. Resource-based Policies:**
  - No SQS e SNS, as permissões são controladas tanto pelas permissões do consumidor (*IAM Role/Policy*) quanto pela própria política anexada à fila/tópico (*Queue Policy / Topic Policy*).
  - Sempre restrinja o bloco `Principal` na política do recurso para permitir apenas as Roles específicas dos pods/instâncias autorizadas, evitando o uso de `Principal: "*"` mesmo em contas internas.

---

### 5. Observabilidade, Escala e Padrões de Produção

Trabalhar com mensageria muda a forma de escalar e monitorar aplicações. Escalar uma frota de consumidores baseando-se apenas em uso de CPU ou Memória é insuficiente, pois a CPU pode estar baixa enquanto milhares de mensagens acumulam na fila.

#### Métricas Críticas no CloudWatch
- **`ApproximateNumberOfMessagesVisible`:** Quantidade de mensagens prontas para serem processadas. Serve para avaliar a profundidade do acúmulo.
- **`ApproximateAgeOfOldestMessage` (a métrica mais importante para SRE):** Informa a idade (em segundos) da mensagem mais antiga que ainda não foi consumida.
  - **Por que ela é crucial:** Se a fila tem 500 mensagens, mas a mensagem mais velha tem apenas 2 segundos de vida, o sistema está saudável. Se a fila tem 10 mensagens, mas a mais velha tem 45 minutos de vida, seus consumidores estão travados ou a taxa de saída é inferior à taxa de entrada.
- **Alarmes na DLQ:** Qualquer mensagem caindo em uma *Dead Letter Queue* (`ApproximateNumberOfMessagesVisible > 0`) deve disparar um alarme imediato, pois indica mensagens que falharam após todas as tentativas.

#### Auto Scaling Orientado à Fila
- **EC2 Auto Scaling Group:** Use a métrica recomendada pela AWS de **Backlog per Instance** (`ApproximateNumberOfMessagesVisible / Número de instâncias saudáveis`) como *Target Tracking* em vez de escalar só por CPU.
- **Kubernetes / EKS:** Utilize **KEDA** (*Kubernetes Event-driven Autoscaling*), que escala Pods de 0 até N consultando diretamente o tamanho da fila SQS no CloudWatch.

#### Padrões Arquiteturais Essenciais em Produção
- **Transactional Outbox Pattern:** Resolve o problema de *dual-write* (muito comum no cenário de e-commerce): se a aplicação atualiza o pedido no banco de dados e, logo depois, tenta publicar a mensagem no SQS/SNS, uma falha no meio deixa o banco atualizado sem o evento publicado. Com o *Outbox*, você grava a mudança de negócio e o evento na tabela `outbox` **na mesma transação ACID do banco**, e um processo assíncrono (ou CDC, como Debezium / DynamoDB Streams) lê essa tabela e publica na mensageria com garantia de entrega.
- **Rastreabilidade Distribuída (*Distributed Tracing*):** Como a comunicação assíncrona quebra o *stack trace* linear, propague sempre um **`Correlation ID` / `Trace ID`** nos *Message Attributes* da mensagem e integre produtores e consumidores com **AWS X-Ray** ou **OpenTelemetry** para enxergar o fluxo completo ponta a ponta.

---

### Resumo dos Trade-Offs Fundamentais

| Decisão | Vantagem | Preço a Pagar / Desvantagem |
| :--- | :--- | :--- |
| **SQS Standard vs. FIFO** | Standard tem throughput quase ilimitado e menor custo. | Exige tolerância a mensagens fora de ordem e deduplicação idempotente no consumidor. |
| **SQS vs. Streaming (Kinesis / MSK)** | SQS gerencia tudo e escala automaticamente do zero sem provisionamento de nós/*shards*. | Não permite reprocessar dados passados (*replay*) nem múltiplos consumidores lendo o mesmo item sem Fan-out. |
| **SNS + SQS vs. Chamada Direta HTTP** | Desacoplamento total, isolamento de falhas e proteção contra quedas de serviços *downstream*. | Introduz consistência eventual e exige rastreabilidade distribuída (*Correlation ID* / X-Ray / OTel). |
| **Amazon MQ vs. SQS/SNS** | Compatibilidade imediata com protocolos abertos (AMQP, STOMP, MQTT, JMS) para migrações *lift-and-shift*. | Menor elasticidade serverless e maior esforço operacional (sizing de brokers, manutenção, patches). |
| **Coreografia (Eventos) vs. Orquestração (Step Functions)** | Coreografia oferece máximo desacoplamento e independência entre times. | Fluxos longos com compensação (*Saga*) ficam difíceis de visualizar e depurar sem um orquestrador central. |

---

Bom, neste curso essas anotações são o bastante. Se quiser ir mais a fundo tem o mestre Fidelis, com o seguinte artigo: <https://fidelissauro.dev/mensageria-eventos-streaming/>

Aqui tá bem detalhado, bem foda o conteúdo dele. Eu tenho o livro digital, que é um dump do blog, porém organizado e com algumas partes reescritas — o conteúdo de um não é o conteúdo do outro, palavras do próprio Fidelis. A produção do livro tá bem foda, e na data desse commit aqui ainda é possível comprar na pré-venda a edição física. Espero que minha namorada me dê o livro físico de presente.
