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

Aspecto | Managed Nodes | Virtual Nodes
-- | -- | --
Gestão | Usuário administra nós, upgrades e capacidade | OCI gerencia upgrades, patches e capacidade
Alocação | Definida por node pool | Definida por pod (requests/limits)
Load Balancing | Entre nodes | Entre pods
Pod Networking | Suporta Flannel + VCN-Native | Apenas VCN-Native (1 VNIC)
Escalabilidade | Manual + autoscaling opcional | Automática (até 500 pods/virtual node)
Custo | Instâncias de compute provisionadas | Recursos consumidos por pod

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

