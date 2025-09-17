# 1.  Introdução ao OKE

Oracle Cloud Infrastructure Container Engine for Kubernetes (OKE) é um serviço totalmente gerenciado, escalável e altamente disponível que permite implantar aplicações conteinerizadas na nuvem de forma simples e segura.

Ele é construído sobre o Kubernetes — um sistema open source que facilita a implantação, o escalonamento e a gestão de aplicações em containers. OKE utiliza versões do Kubernetes certificadas pela CNCF (Cloud Native Computing Foundation), garantindo conformidade e confiabilidade. Além disso, o serviço é ISO-IEC 27001, 27017 e 27018 compliant, o que reforça os padrões de segurança.

### Características principais:

- Flexibilidade: escolha entre executar aplicações em virtual nodes (serverless) ou em managed nodes.
- Facilidade de criação: clusters podem ser criados pelo Console OCI ou via REST API.
- Gestão simplificada: use ferramentas como kubectl, Kubernetes Dashboard e Kubernetes API para gerenciar os clusters.
- Controle distribuído: os master/control plane nodes (etcd, API server, controller manager, etc.) são totalmente gerenciados pela Oracle, garantindo alta disponibilidade e autorrecuperação. Já os worker nodes ficam sob controle do usuário, que pode escolher os compute shapes e personalizar conforme sua necessidade.
- Integração: OKE conecta-se com registries de containers, frameworks de CI/CD, soluções de rede, armazenamento e segurança.

### Benefícios:

- Simplifica a criação e manutenção de clusters Kubernetes, eliminando complexidade e custos de gestão de infraestrutura.
- Garante visibilidade, controle e segurança para times DevOps.
- Facilita a colaboração ao permitir gestão de acessos granulares em clusters de produção.
- Integra a orquestração de containers com a infraestrutura avançada da Oracle Cloud, oferecendo desempenho consistente.

# 2. Cluster Kubernetes Básico e Avançado

Ao criar um cluster no Oracle Container Engine for Kubernetes (OKE), você deve escolher entre dois tipos de cluster: Basic Cluster ou Enhanced Cluster. Cada um oferece níveis diferentes de funcionalidades, suporte e garantias.

### Basic Cluster

- Suporta todas as funcionalidades essenciais do Kubernetes e do OKE.
- Inclui um Service Level Objective (SLO), ou seja, a Oracle garante um nível mínimo de disponibilidade, mas não há SLA financeiro (sem compensação em caso de falha).
- Não suporta:

  - Virtual Node Pools.
  - Configuração granular e gestão avançada de cluster add-ons.
  - Workload Identity para segurança avançada.
  - Escalabilidade para número maior de worker nodes.
  - SLA financeiro para o Kubernetes API Server.

### Enhanced Cluster

  - Suporta todas as funcionalidades dos Basic Clusters e ainda adiciona recursos avançados:
     - Virtual Nodes: simplificam o gerenciamento da infraestrutura, eliminando a necessidade de gerenciar manualmente worker nodes.
     - Cluster Add-ons gerenciados: controle granular sobre add-ons (CoreDNS, kube-proxy, Kubernetes Dashboard, etc.), escolha de versões, ativação/desativação e updates automáticos.
     - Escalabilidade aumentada: permite um número maior de worker nodes no mesmo cluster, reduzindo sobrecarga operacional e melhorando utilização de recursos.
     - Workload Identity: integração com OCI IAM policies para que aplicações em pods possam acessar recursos OCI diretamente com permissões específicas.
     - Monitoramento de segurança: OCI Audit registra todas as chamadas de API feitas pelos workloads Kubernetes.
     - SLA financeiro: garante disponibilidade e uptime do Kubernetes API Server, com compensação em caso de falhas.

### Pontos importantes na criação de clusters
  - Via Console: por padrão, um novo cluster é criado como Enhanced, a menos que seja explicitamente configurado como Basic.
  - Via CLI ou API: por padrão, novos clusters são Basic, a menos que você especifique Enhanced.
  - É possível atualizar um Basic Cluster para Enhanced, mas não é possível fazer downgrade de Enhanced para Basic.



# 3. Kubernetes Serverless com Nós Virtuais

O OKE (Oracle Kubernetes Engine) oferece a possibilidade de executar Kubernetes em modo serverless através dos Virtual Nodes. Essa funcionalidade elimina a necessidade de gerenciar manualmente a infraestrutura de nós, permitindo que as equipes foquem exclusivamente nas aplicações.

### Managed Nodes (para comparação)

Antes de entender os Virtual Nodes, é importante lembrar como funcionam os Managed Nodes:

  - São instâncias de compute (VMs ou bare metal) dentro do tenancy do usuário.
  - Exigem que o time configure, atualize e gerencie o Kubernetes nos nós.
  - Incluem componentes como:
    - Kubelet: o "cérebro" do host.
    - Container Runtime (CRI-O ou containerd).
  - Permitem configurações personalizadas (ex: GPUs, NVMe, ARM/x86), mas exigem conhecimento técnico e manutenção constante.

### Virtual Nodes

  - São nós totalmente gerenciados e altamente disponíveis, que se apresentam ao Kubernetes como nós reais.
  - Baseados no projeto Virtual Kubelet da CNCF, que traduz a integração entre Kubernetes e OCI.
  - A Oracle é o primeiro grande provedor cloud a oferecer uma solução serverless Kubernetes totalmente gerenciada.
  - Localizados dentro de um único Availability Domain e Fault Domain no OCI.

### Componentes principais:

1. Pod Management → gerenciamento do ciclo de vida dos pods é feito pelo Virtual Kubelet.
2. Container Instance Management → execução dos containers utilizando instâncias de container do OCI.

### Características e Benefícios

  - Escalabilidade simplificada: suporta até 1.000 pods por Virtual Node (com expectativa de aumentar esse limite).
  - Custo otimizado: você paga apenas pelos recursos consumidos pelas aplicações, sem custos com infraestrutura ociosa.
  - Alta densidade de pods: suporta mais de 10 vezes o número de pods em comparação a um nó tradicional.
  - Foco no aplicativo: elimina a preocupação com upgrades, troubleshooting ou capacidade de nós.
  - Serverless Kubernetes Experience: oferece elasticidade nativa e isolamento forte através das Container Instances do OCI.

# 4. Imagens e Shapes Suportados para Nós de Trabalho

Ao criar um cluster no Oracle Kubernetes Engine (OKE), você pode personalizar os worker nodes escolhendo tanto a imagem do sistema operacional quanto a shape (configuração de CPU e memória). Essa flexibilidade permite adaptar o cluster às necessidades específicas da aplicação.

### Imagens suportadas para Managed Nodes

OKE suporta diferentes tipos de imagens de Oracle Linux:

1. Platform Images

  - Imagens fornecidas pela Oracle contendo apenas o sistema operacional.
  - Durante o primeiro boot, o OKE instala e configura o software necessário.
  - Exemplos: Oracle Linux 8.5, Oracle Linux 7.9.
  - Não trazem referência explícita a Kubernetes ou “OKE” no nome.

2. OKE Images

  - Baseadas nas platform images, mas otimizadas para uso em clusters OKE.
  - Já vêm pré-configuradas com os pacotes necessários.
  - Reduzem significativamente o tempo de provisionamento de nós (até pela metade comparado às platform images).
  - Nome segue o formato:

  ```php-template
    <platform-image-name>-OKE-<kubernetes-version>-<OKE-build-number>
  ```
    Exemplo: Oracle-Linux-8.7-Gen2-GPU-OKE-1.25.4-549.
    - Devem sempre corresponder à versão do Kubernetes usada no node pool.

3. Custom Images

  - Criadas pelo usuário a partir de platform ou OKE images.
  - Permitem incluir configurações adicionais, software específico ou personalizações.
  - Devem conter Oracle Linux como base e acesso a um repositório yum.
  - O Kubernetes é instalado pelo OKE durante o provisionamento, podendo alterar algumas configurações do kernel.
  - Suporte apenas para imagens retornadas pelo comando:

  ```pgsql
    oci ce node-pool-options get
  ```

### Shapes suportadas

As shapes definem o poder computacional dos worker nodes (CPU, memória e tipo de hardware).

- Managed Nodes

  - Suportadas:
    - Flexible shapes (exceto burstable como VM.Standard.E3.Flex)
    - Bare metal shapes (standard e GPU)
    - HPC shapes (exceto RDMA networks)
    - VM shapes (standard, GPU e Dense I/O)

  - Não suportadas:
    - Dedicated VM host shapes
    - Micro VM shapes
    - Bare metal HPC shapes em RDMA networks
    - Burstable flexible shapes (VM.Standard.E3.Flex)

- Virtual Nodes

   - Suportadas:
     - Pod.Standard.A1.Flex
     - Pod.Standard.E3.Flex
     - Pod.Standard.E4.Flex

  - Não suportadas:
    - Todas as outras shapes fora da lista acima.

Para consultar as shapes disponíveis no seu tenancy:

```bash

oci ce node-pool-options get --node-pool-options-id all

```

# 5. Pré-requisitos para Criar um Cluster OKE

Antes de criar um OKE (Oracle Kubernetes Engine) Cluster, alguns pré-requisitos fundamentais precisam ser atendidos para garantir uma configuração bem-sucedida.

1. Tenancy no Oracle Cloud Infrastructure (OCI)

- É necessário possuir acesso a um tenancy (conta Oracle Cloud).
- O OKE está disponível em todas as regiões da OCI, então pode ser utilizado independentemente da localização.
- O tenancy serve como a base de toda a configuração e implantação do cluster.

2. Quotas (Service Limits)

É fundamental verificar se o tenancy possui limites de recursos suficientes para suportar o cluster. Entre os principais:

- Compute Instance Quota: quantidade de núcleos de CPU e memória disponíveis para instâncias de compute.

  - Para um cluster básico, é necessário ao menos 1 instância compute.
  - Para um cluster altamente disponível em uma região com 3 ADs (Availability Domains), são necessárias ao menos 3 instâncias compute (uma em cada AD).

- Block Volume Quota: necessária para criar Persistent Volumes no Kubernetes.
 
  - Cada persistent volume claim deve solicitar no mínimo 50 GB.

- Load Balancer Quota: requerida caso serviços do cluster precisem expor aplicações por meio de balanceadores de carga.
- VCN e Subnet Quota: deve haver disponibilidade de redes virtuais e sub-redes no tenancy para suportar a infraestrutura de cluster.

3. Compartimento Dedicado (Compartment)

- É recomendável criar um compartimento dedicado para os recursos do OKE.
- Esse compartimento irá conter elementos como:

  - Virtual Cloud Network (VCN)
  - Subnets
  - Internet Gateways
  - Route Tables
  - Security Lists

- Boa prática: criar um compartimento por equipe, para facilitar organização e governança.

4. Recursos de Rede (Networking)

- A rede deve estar configurada antes da criação do cluster.
- Inclui VCNs, subnets regionais (preferencial para alta disponibilidade), gateways, rotas e regras de segurança.
- Durante a criação do cluster, pode-se optar por:

  - Deixar o OKE criar e configurar automaticamente a rede.
  - Utilizar recursos de rede já existentes (pré-configurados).

5. Políticas e Permissões (IAM Policies)

- O usuário precisa estar em um grupo com permissões adequadas para gerenciar OKE.
- Opções:

  - Fazer parte do grupo de Administradores do Tenancy.
  - Fazer parte de um grupo com políticas específicas para o Container Engine for Kubernetes.

- As políticas são fundamentais para definir quem pode criar, gerenciar e acessar clusters.

6. Ferramentas de Acesso ao Cluster

- É necessário o kubectl (Kubernetes CLI).

  - Pode ser usado pelo OCI CloudShell ou instalado localmente.

- Cada usuário deve configurar seu kubeconfig file para o cluster (não é compartilhável entre usuários).
- Além disso, o usuário precisa de permissões adequadas (definidas via políticas IAM) para operar no cluster.

# 6. Configuração de Políticas para Criação e Implantação de Clusters

Para criar e gerenciar clusters no Oracle Kubernetes Engine (OKE), é necessário configurar políticas no OCI Identity and Access Management (IAM). Essas políticas definem quais grupos de usuários podem realizar ações específicas em recursos relacionados ao cluster.

### 1. Admin Group (Padrão do Tenancy)

- Quando um tenancy é criado, o grupo Administrators é configurado automaticamente.
- Usuários desse grupo possuem permissões amplas e podem gerenciar recursos sem a necessidade de políticas adicionais.

### 2. Políticas para Usuários Fora do Grupo Administrators

- Caso seja necessário conceder permissões a outros grupos, devem ser criadas políticas específicas.
- Essas políticas permitem que grupos:

  - Criem, atualizem e excluam clusters e node pools.
  - Gerenciem instâncias, redes e IPs.
  - Configurem recursos de rede associados ao OKE.

### 3. Políticas Obrigatórias (Required Policies)

Exemplos de políticas essenciais:

- Allow group <group-name> to manage instance-family in <location>
- Allow group <group-name> to use subnets in <location>
- Allow group <group-name> to read virtual-network-family in <location>
- Allow group <group-name> to use network-security-groups in <location>
- Allow group <group-name> to use vnics in <location>
- Allow group <group-name> to inspect compartments in <location>
- Allow group <group-name> to use private-ips in <location>
- Allow group <group-name> to manage public-ips in <location>

📌 Observações:

- <group-name> deve ser substituído pelo nome do grupo de usuários.
- <location> pode ser tenancy (raiz) ou um compartimento específico.
- Para VCN-native clusters: use private-ips é obrigatório.
- Para clusters com API endpoint público, também são necessárias permissões de use vnics, use private-ips e manage public-ips.

### 4. Política Global (Catch-all Policy)

Uma política mais ampla pode ser configurada para simplificar permissões:

- Allow group <group-name> to manage cluster-family in <location>

Essa política garante acesso administrativo completo aos recursos relacionados a clusters.

### 5. Permissões para Criação Automática de Rede (Quick Create)

Se for permitido que usuários criem clusters com rede automática via Quick Create, é necessário conceder:

- Allow group <group-name> to manage vcns in <location>
- Allow group <group-name> to manage subnets in <location>
- Allow group <group-name> to manage internet-gateways in <location>
- Allow group <group-name> to manage nat-gateways in <location>
- Allow group <group-name> to manage route-tables in <location>
- Allow group <group-name> to manage security-lists in <location>

### 6. Políticas Opcionais (Optional Policies)

Além das obrigatórias, algumas políticas podem ampliar o controle e segurança:

- Cloud Shell:
  - Allow group <group-name> to use cloud-shell in tenancy

- Vault e Criptografia:
  - Allow group <group-name> to read vaults in <location>
  - Allow group <group-name> to read keys in <location>

- Clusters e Node Pools:
  - Allow group <group-name> to inspect clusters in <location>
  - Allow group <group-name> to use cluster-node-pools in <location>
  - Allow group <group-name> to read cluster-work-requests in <location>

- Service Gateway:
  - Allow group <group-name> to manage service-gateways in <location>
  - Permite que os nós do cluster acessem recursos dentro da região sem expor tráfego à internet pública.

- Capacity Reservation:
  - Allow group <group-name> to use compute-capacity-reservations in <location>

# 7.  Criando Clusters Kubernetes Usando Workflows do Console

A criação de clusters Kubernetes no Oracle Kubernetes Engine (OKE) pode ser feita de diferentes formas, dependendo do nível de controle e personalização desejado. O processo pode ser realizado via Console, CLI, API ou ainda com Resource Manager/Terraform.

### 1. Pré-requisitos de Permissão

- É necessário ser membro do grupo Administrators do tenancy ou estar em um grupo com as permissões adequadas configuradas por meio de políticas IAM.

### 2. Quick Create Workflow

O Quick Create é a maneira mais rápida de criar um cluster Kubernetes.

  - Usa configurações padrão para acelerar o processo.
  - Cria automaticamente os recursos de rede necessários:
     - Sub-redes regionais para o endpoint da API do Kubernetes,
     - Sub-redes para worker nodes,
     - Sub-redes para load balancers.
   - O load balancer recebe uma sub-rede pública.
   - Para o endpoint da API e worker nodes, é possível escolher se as sub-redes serão públicas ou privadas.

  👉 Esse método é ideal para quem deseja rapidez no provisionamento sem precisar configurar manualmente todos os recursos.

### 3. Custom Create Workflow

O Custom Create oferece maior controle e personalização.

  - Permite configurar propriedades detalhadas do cluster, incluindo:
     - Recursos de rede existentes (VCN, subnets, gateways etc.),
     - Escolha entre sub-redes públicas ou privadas,
     - Criptografia com chaves do Vault,
     - Definições de node pools no momento da criação ou posteriormente.
   - É possível criar um cluster sem node pools inicialmente, e adicioná-los depois.
     - Essa abordagem é recomendada quando se deseja instalar Calico ou outro network policy provider antes da criação de pods, evitando retrabalho.

  👉 Esse método é ideal para cenários mais complexos que exigem flexibilidade e controle total.

### 4. Outras Formas de Criação de Clusters

Além do console, é possível criar clusters por:

  - CLI (Command Line Interface):
     - Oferece comandos para configurar e gerenciar OKE diretamente pelo terminal.
  - API (Application Programming Interface):
     - Permite a criação de clusters por meio de chamadas a serviços REST.
     - Compatível com vários SDKs (Java, Python, etc.).
   - Terraform Modules / Resource Manager:
     - OCI fornece módulos Terraform oficiais para OKE.
     - Automatizam a configuração do cluster, reduzindo tempo e esforço.
     - Podem ser usados via Resource Manager Stack no Console.


# 8. Configuração de Recursos de Rede para Criação e Implantação Personalizada de Clusters

Ao criar um cluster customizado no Oracle Kubernetes Engine (OKE), é essencial configurar corretamente os recursos de rede. Esses recursos garantem conectividade, segurança e funcionamento eficiente do ambiente.

Os principais componentes incluem:

### 1. VCN Configuration

- Base do cluster: O VCN (Virtual Cloud Network) precisa ter um CIDR block amplo o suficiente (ex.: 10.0.0.0/16) para comportar API endpoint, worker nodes, pods e load balancers.
- Subnets regionais: simplificam failover entre domínios de disponibilidade.
- DNS: habilitar resolução de nomes no VCN é essencial para comunicação.
- Gateways: dependendo de subnets públicas/privadas, serão necessários Internet Gateway, NAT Gateway ou ambos.
- Route Tables: direcionam tráfego para gateways conforme necessário.

### 2. Subnet Configuration

  - Cada cluster precisa de múltiplas subnets:
     - Subnet para Kubernetes API endpoint
     - Subnet para worker nodes
     - 1 ou 2 subnets para load balancers (públicas ou privadas)
     - Subnet para pods
     - Opcional: subnet para bastion
   - As CIDR blocks das subnets não devem sobrepor o espaço dos pods.

### 3. Internet Gateway

  - Necessário quando subnets públicas (worker nodes, API endpoint, load balancers) precisam de acesso à internet.
  - Configurado na route table com destino 0.0.0.0/0.

### 4. NAT Gateway

  - Usado por subnets privadas que ainda precisam acessar a internet (ex.: para updates).
  - Permite saída segura para internet, sem expor recursos internos.
  - Adicionado na route table com destino 0.0.0.0/0.

### 5. Service Gateway

  - Essencial para clusters com subnets privadas que precisam acessar serviços da Oracle (ex.: Object Storage).
  - Configurado na mesma VCN do cluster, apontando para All region services in Oracle Services Network.
  - Route table deve incluir regra direcionando tráfego de serviços para o Service Gateway.

### 6. Route Table Configuration

  - Subnets públicas (worker nodes, load balancers, API endpoint): rota para Internet Gateway (0.0.0.0/0).
  - Subnets privadas: rota para NAT Gateway (0.0.0.0/0) + Service Gateway (Oracle services).
  - Pods: se estiverem em subnets privadas com VCN-native CNI plugin, precisam de rota para NAT Gateway e Service Gateway.

### 7. DHCP Options

  - Configurar DHCP com DNS type = Internet and VCN resolver.
  - Configuração padrão já atende a maioria dos casos.

### 8. Security Rules

  - Definidas em Network Security Groups (NSG) (recomendado) ou em Security Lists.
  - Necessário garantir regras de ingress e egress adequadas para:
     - Kubernetes API endpoint
     - Worker nodes
     - Pods (com VCN-native networking)
     - Load balancers
     - Bastion (quando aplicável)
  - As regras podem ser somadas caso sejam configuradas em NSG + Security Lists.

# 9. Entendendo a Conectividade de Rede para Pods em Nós de Trabalho – Parte I

No Kubernetes, os pods precisam de endereços IP únicos e roteáveis para se comunicar:

  - Entre si,
  - Com o control plane do cluster,
  - Com pods em outros clusters,
  - Com serviços como armazenamento,
  - E, em alguns casos, com a internet.

Essa comunicação é viabilizada pelo Container Network Interface (CNI).

### 1. O que é CNI?

  - CNI (Container Network Interface) é uma especificação e conjunto de bibliotecas para configuração de redes em containers Linux.
  - Ele permite que diferentes plugins sejam usados para atribuir IPs e configurar conexões de rede em pods.

### 2. Papel dos CNI Plugins no Kubernetes

  - Configuram interfaces de rede para os pods.
  - Atribuem endereços IP e mantêm as conexões ativas.
  - Cada tipo de rede usa um CNI plugin específico:
     - VCN-native pod networking → OCI VCN-native CNI plugin
     - Overlay network (ex.: Flannel) → Flannel CNI plugin

⚠️ Importante: um cluster (ou node pool dentro dele) deve usar um único tipo de CNI plugin, e essa escolha não pode ser alterada após a criação do cluster.

### 3. Gestão de versões do CNI Plugin

  - Ao criar o cluster, ele usa a versão mais recente do plugin.
  - É possível:
     - Deixar a Oracle gerenciar automaticamente as atualizações, ou
     - Optar por atualizações manuais, assumindo a responsabilidade de manter a versão alinhada com as necessidades do cluster.

### 4. Flannel CNI Plugin

  - Fornece uma rede overlay privada para pods.
  - Não utiliza IPs do CIDR do VCN, permitindo melhor aproveitamento de endereços.
  - Garante que pods se comuniquem dentro do cluster com isolamento e segurança.
  - Compatibilidade:
     - Funciona com managed node pools
     - ❌ Não funciona com virtual node pools

### 5. Como funciona o Flannel na prática

  - Ao criar um cluster com Flannel:
     - Você especifica CIDR block para os serviços Kubernetes.
     - Também especifica CIDR block para os pods.
  - Restrições importantes:
     - O CIDR dos pods não pode sobrepor o CIDR de API endpoint, worker nodes ou load balancers.
     - Cada worker node recebe um /25 CIDR block (128 endereços).
         - 1 IP é reservado → 127 IPs disponíveis para pods por nó.
         - Isso é suficiente, pois o limite de pods por nó é 110.

### 6. Cluster Pod CIDR Block

  - Define o espaço total de endereços disponíveis para pods no cluster.
  - É configurado:
     - Automaticamente no quick create, ou
     - Explicitamente no custom create.
   - Não pode ser alterado após a criação do cluster.
   - Valor padrão: /16 CIDR block. 
     - Suporta até 512 nós no cluster.
   - Para mais de 512 nós → usar custom create com CIDR maior.


# 10. Entendendo a Conectividade de Rede para Pods em Nós de Trabalho – Parte II

### OCI VCN-native Pod Networking CNI Plugin

O VCN-native pod networking CNI plugin da Oracle Cloud Infrastructure (OCI) é usado para otimizar a conectividade de rede dos pods em clusters Kubernetes. Ele permite que os pods usem endereços IP privados exclusivos diretamente das subnets da VCN, facilitando a comunicação entre pods, serviços e recursos OCI.

### Estrutura de Sub-redes

#### 1. Dual Subnet Configuration

  - Worker nodes são conectados a duas subnets diferentes na configuração do node pool.
  - Cria um ambiente de rede mais flexível.

#### 2. Worker Node Subnet

  - Facilita comunicação entre processos do control plane (kube-apiserver, kube-controller-manager, kube-scheduler) e processos do worker node (kubelet, kube-proxy).
  - Pode ser pública ou privada.

#### 3. Pod Subnet

  - Habilita comunicação pod-to-pod e acesso direto a pods via private pod IPs.
  - Deve ser uma subnet regional.
  - Permite comunicação com serviços OCI (via Service Gateway) e com a internet (via NAT Gateway).

### Funcionamento

  - Cada worker node tem uma primary VNIC com endereço IP principal.
  - Pode possuir secondary VNICs, cada uma com múltiplos secondary IPs.
  - Pods usam secondary IPs atribuídos a partir de uma VNIC.
  - Cada VNIC suporta até 31 secondary IPs, o que impacta diretamente o número de pods por nó.

### Considerações Importantes

  - Suportado em node pools virtuais e gerenciados.
  - Requer Kubernetes 1.22 ou superior.
  - OKE images lançadas antes de junho de 2022 não devem ser usadas.
  - Compatível com service meshes como OCI Service Mesh, Istio e Linkerd (atualmente suportado em Oracle Linux 7, suporte ao OL8 está planejado).
  - Worker nodes precisam estar em Kubernetes 1.26+ para service mesh.

### Segurança

  - É necessário configurar security rules específicas para subnets de pods e worker nodes.
  - As regras de ingress e egress devem ser definidas conforme a documentação oficial da OCI.

### Atualizações do Plugin

  - O plugin recebe atualizações periódicas.
  - Atualização pode ser:
      - Automática (padrão, feita pela Oracle).
      - Manual (administrador escolhe a versão).
  - Atualizações só são aplicadas após reinicialização dos worker nodes.
  - Para verificar se há updates pendentes:
   ```bash
     kubectl logs -n kube-system daemonset/vcn-ip-native-cni
   ```
  - Se houver saída → updates pendentes (serão aplicados no próximo reboot).
  - Se não houver saída → nenhuma atualização pendente.

# 11. Examples-Network Resource Configuration for Cluster Creation and Deployment
# 12. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-I
# 13. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-II
# 14. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-III