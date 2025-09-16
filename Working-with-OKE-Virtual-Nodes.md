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
# Gerenciamento de Nós Virtuais e Pools e Alocação de Recursos