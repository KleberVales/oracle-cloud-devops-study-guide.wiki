# Comparando Nós Virtuais com Nós Gerenciados

Ao criar um node pool no Oracle Container Engine for Kubernetes (OKE), é possível escolher entre Managed Nodes ou Virtual Nodes. Embora ambos suportem a execução de aplicações em contêiner, existem diferenças importantes em termos de gerenciamento, escalabilidade, rede e custos.

### ⚙️ 1. Management Approach

- Managed Nodes
   - Usuários são responsáveis pela gestão dos nós.
   - Controle sobre configurações, upgrades do Kubernetes e gerenciamento de capacidade do cluster.
   - Disponíveis tanto em basic clusters quanto em enhanced clusters.

- Virtual Nodes
   - Experiência serverless: OCI gerencia upgrades de Kubernetes e patches de segurança.
   - Disponíveis apenas em enhanced clusters.
   - O usuário foca apenas nas aplicações, não na infraestrutura.

### 🖥️ 2. Resource Allocation

- Managed Nodes
   - Alocação de recursos no nível do node pool.
   - Usuário define CPU e memória para os nós.

- Virtual Nodes
   - Alocação no nível do pod.
   - Usuário define requests e limits diretamente no pod specification.

### 🔀 3. Load Balancing

- Managed Nodes
   - Balanceamento entre worker nodes.
   - Regras de segurança do Load Balancer devem ser configuradas manualmente.

- Virtual Nodes
   - Balanceamento entre pods (não entre nós).
   - O tráfego é distribuído para endereços IP de pods.
   - Sintaxe: pod-ip:nodeport (vs. node-ip:nodeport).

### 🌐 4. Pod Networking

- Managed Nodes
   - Suporte a VCN-Native Pod Networking e Flannel CNI Plugin.

- Virtual Nodes
   - Apenas VCN-Native Pod Networking é suportado.
   - Cada virtual node tem apenas 1 VNIC.
   - IPs não são pré-alocados antes da criação dos pods.
   - É necessário configurar NAT Gateway e Service Gateway nas tabelas de rota da subnet.

### 📈 5. Scaling

- Managed Nodes
   - Usuário ajusta manualmente a capacidade do cluster (número de nós e pools).
   - Suporte a autoscaling para nós e pods.

- Virtual Nodes
   - Escalabilidade automática gerenciada pela OCI.
   - Cada virtual node suporta até 500 pods.
   - Possibilidade de aumentar pools ou quantidade de virtual nodes conforme necessário.

### 💰 6. Pricing

- Managed Nodes
   - Cobrança baseada nas instâncias de compute provisionadas (nós).

- Virtual Nodes
   - Cobrança baseada no consumo exato de recursos por pod (CPU e memória).

### ✅ Resumo

Management Approach → Como o cluster gerencia os nós virtuais.
Nos Virtual Nodes, o provedor (ex.: OCI Virtual Node Pool) gerencia a infraestrutura, você não precisa cuidar de VMs individuais.

Resource Allocation → Como CPU/memória são provisionados.
Em Virtual Nodes, os recursos são alocados sob demanda para os pods, sem você ter que "pré-reservar" capacidade como faria em um nó físico/VM.

Load Balancing → Como distribuir cargas entre pods que rodam em nós virtuais.
O Kubernetes continua usando Services e Ingress, mas o backend pode ser nós virtuais com escalabilidade elástica.

Pod Networking → Como os pods em Virtual Nodes se conectam entre si e com serviços externos.
Normalmente usam CNI plugin (Container Networking Interface) integrado com a nuvem, para que cada pod receba IP da VCN/Subnet.

Scaling → Virtual Nodes permitem autoescalonamento elástico, porque não há limite fixo de VMs; os pods podem ser agendados sob demanda sem esperar provisionamento de nó físico.

# Pré-requisitos para configurar cluster com Nós Virtuais

A criação de clusters com Nós Virtuais no Oracle Kubernetes Engine exige atenção a três áreas principais: políticas IAM, configuração de node pool e estrutura de rede. A seguir, os requisitos detalhados:

### 🔐 1. Políticas IAM obrigatórias

✅ Para todos os usuários (administradores e não administradores)

É necessário criar uma política no compartimento raiz que autorize o serviço Container Engine for Kubernetes a criar instâncias de container com VNICs conectadas a subnets da VCN.

- Essa política é obrigatória para que os nós virtuais possam ser provisionados corretamente.

### 👤 Para usuários não administradores

Além da política global, usuários não administradores precisam de permissões específicas para:

- Gerenciar pools de nós virtuais
- Ler recursos da família de rede virtual
- Gerenciar VNICs no compartimento

### ⚙️ 2. Configuração do Virtual Node Pool

Ao criar um cluster com nós virtuais, você deve configurar um Virtual Node Pool com os seguintes parâmetros:

- Quantidade de nós virtuais: define quantos nós serão criados
- Domínios de disponibilidade: distribua os nós para garantir alta disponibilidade
- Subnets regionais: recomendadas para melhor desempenho
- Pod Shape: define o tipo de processador e recursos para os pods
- Especificação de recursos: CPU e memória devem ser declarados no manifesto do pod

A precisão na definição de recursos garante desempenho ideal para suas aplicações.

### 🌐 3. Configuração de Rede

- 🔸 Comunicação entre Pods
   - Utiliza VCN-native pod networking
   - Requer uma subnet privada regional para hospedar os pods
   - Oracle recomenda que a subnet de pods e a subnet dos nós virtuais sejam a mesma

- 🔸 Segurança de rede
   - Use Network Security Groups (NSGs) para controlar acesso à subnet de pods
   - É possível associar até 5 NSGs por pool
   - NSGs são recomendados em vez de Security Lists

- 🔸 Comunicação dos Nós Virtuais
   - Configure uma subnet privada regional ou específica por AD
   - Essa subnet deve ser diferente da subnet do Load Balancer
   - Idealmente, deve ser a mesma subnet usada pelos pods

### ✅ Conclusão

Para configurar um cluster com nós virtuais no OKE, você precisa:

- Definir políticas IAM adequadas
- Criar e configurar um Virtual Node Pool com parâmetros precisos
- Planejar a rede com subnets privadas e NSGs bem definidos

# Gerenciamento de Nós Virtuais e Pools e Alocação de Recursos

Este tópico aborda as tarefas essenciais para criar, gerenciar e ajustar pools de nós virtuais no Oracle Kubernetes Engine (OKE), além de explicar como funciona a alocação de recursos (CPU, memória e armazenamento) para pods executados nesses nós.

### 🧩 Gerenciamento de Virtual Node Pools

- 🔹 Criação e Listagem
   - Os Virtual Node Pools são criados exclusivamente em clusters aprimorados (enhanced clusters).
   - Podem ser criados via Console, CLI ou API.
   - Na listagem de pools, são identificados como “virtual” na coluna Node Type.
   - Para visualizar detalhes, acesse a página de clusters, clique no nome do cluster e navegue até a seção de recursos → Node Pools → Virtual Nodes.

- 🔹 Atualização

Você pode:

- Alterar o nome do pool para melhor organização
- Ajustar dinamicamente o número de nós virtuais conforme a carga de trabalho
- Configurar distribuição por domínios de disponibilidade (AD) e domínios de falha (Fault Domains)
- Personalizar:
   - Subnet de comunicação dos nós
   - Subnet de pods
   - Network Security Groups (NSGs)
   - Labels e Taints para controle de agendamento

- 🔹 Exclusão
   - A exclusão de um node pool é permanente e irreversível.
   - Recomenda-se aplicar os comandos cordon (impede novos pods) e drain (realoca pods existentes) antes da exclusão para evitar interrupções.

### 🧠 Gerenciamento de Nós Virtuais

   - Os nós virtuais são criados automaticamente ao configurar um Virtual Node Pool.
   - Podem ser listados e gerenciados via Console, CLI ou API.
   - Para obter detalhes de um nó específico, vá até o cluster → Node Pools → Virtual Nodes → selecione o nó desejado.

### 📊 Alocação de Recursos para Pods

- 🔹 CPU e Memória
   - A alocação é feita por pod, não por nó.
   - Regras de alocação:
      - Se apenas limit for definido → OKE usa o valor de limit
      - Se apenas request for definido → OKE usa o valor de request
      - Se ambos forem definidos → OKE usa o valor de limit
      - Se nenhum for definido → OKE usa 0.125 OCPU e 0.5 GB por container

Recomenda-se definir request = limit para garantir previsibilidade e eficiência.

- 🔹 Capacidade Máxima
   - Depende do shape do Virtual Node Pool.
   - Exemplo: Standard.E3.Flex e Standard.E4.Flex → até 64 cores / 128 vCPUs

### 🌐 Rede e Armazenamento

- 🔸 Banda de Rede
   - Proporcional ao número de OCPUs: 1 Gbps por OCPU
   - Limites:
      - Mínimo: 1 Gbps
      - Máximo: 40 Gbps

- 🔸 Armazenamento
   - Cada pod recebe 15 GB para o sistema de arquivos raiz dos containers
   - Parte é usada por imagens de container
   - O restante pode ser usado como armazenamento temporário da aplicação


