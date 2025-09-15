# 1.  Introduction OKE

Oracle Cloud Infrastructure Container Engine for Kubernetes (OKE) é um serviço totalmente gerenciado, escalável e altamente disponível que permite implantar aplicações conteinerizadas na nuvem de forma simples e segura.

Ele é construído sobre o Kubernetes — um sistema open source que facilita a implantação, o escalonamento e a gestão de aplicações em containers. OKE utiliza versões do Kubernetes certificadas pela CNCF (Cloud Native Computing Foundation), garantindo conformidade e confiabilidade. Além disso, o serviço é ISO-IEC 27001, 27017 e 27018 compliant, o que reforça os padrões de segurança.

Características principais:

- Flexibilidade: escolha entre executar aplicações em virtual nodes (serverless) ou em managed nodes.
- Facilidade de criação: clusters podem ser criados pelo Console OCI ou via REST API.
- Gestão simplificada: use ferramentas como kubectl, Kubernetes Dashboard e Kubernetes API para gerenciar os clusters.
- Controle distribuído: os master/control plane nodes (etcd, API server, controller manager, etc.) são totalmente gerenciados pela Oracle, garantindo alta disponibilidade e autorrecuperação. Já os worker nodes ficam sob controle do usuário, que pode escolher os compute shapes e personalizar conforme sua necessidade.
- Integração: OKE conecta-se com registries de containers, frameworks de CI/CD, soluções de rede, armazenamento e segurança.

Benefícios:

- Simplifica a criação e manutenção de clusters Kubernetes, eliminando complexidade e custos de gestão de infraestrutura.
- Garante visibilidade, controle e segurança para times DevOps.
- Facilita a colaboração ao permitir gestão de acessos granulares em clusters de produção.
- Integra a orquestração de containers com a infraestrutura avançada da Oracle Cloud, oferecendo desempenho consistente.

# 2.  Basic and Enhanced Kubernetes Cluester

Ao criar um cluster no Oracle Container Engine for Kubernetes (OKE), você deve escolher entre dois tipos de cluster: Basic Cluster ou Enhanced Cluster. Cada um oferece níveis diferentes de funcionalidades, suporte e garantias.

Basic Cluster

- Suporta todas as funcionalidades essenciais do Kubernetes e do OKE.
- Inclui um Service Level Objective (SLO), ou seja, a Oracle garante um nível mínimo de disponibilidade, mas não há SLA financeiro (sem compensação em caso de falha).
- Não suporta:

  - Virtual Node Pools.
  - Configuração granular e gestão avançada de cluster add-ons.
  - Workload Identity para segurança avançada.
  - Escalabilidade para número maior de worker nodes.
  - SLA financeiro para o Kubernetes API Server.

- Enhanced Cluster

  - Suporta todas as funcionalidades dos Basic Clusters e ainda adiciona recursos avançados:
     - Virtual Nodes: simplificam o gerenciamento da infraestrutura, eliminando a necessidade de gerenciar manualmente worker nodes.
     - Cluster Add-ons gerenciados: controle granular sobre add-ons (CoreDNS, kube-proxy, Kubernetes Dashboard, etc.), escolha de versões, ativação/desativação e updates automáticos.
     - Escalabilidade aumentada: permite um número maior de worker nodes no mesmo cluster, reduzindo sobrecarga operacional e melhorando utilização de recursos.
     - Workload Identity: integração com OCI IAM policies para que aplicações em pods possam acessar recursos OCI diretamente com permissões específicas.
     - Monitoramento de segurança: OCI Audit registra todas as chamadas de API feitas pelos workloads Kubernetes.
     - SLA financeiro: garante disponibilidade e uptime do Kubernetes API Server, com compensação em caso de falhas.

- Pontos importantes na criação de clusters
  - Via Console: por padrão, um novo cluster é criado como Enhanced, a menos que seja explicitamente configurado como Basic.
  - Via CLI ou API: por padrão, novos clusters são Basic, a menos que você especifique Enhanced.
  - É possível atualizar um Basic Cluster para Enhanced, mas não é possível fazer downgrade de Enhanced para Basic.



# 3.  Serverless Kubernetes with virtual nodes

O OKE (Oracle Kubernetes Engine) oferece a possibilidade de executar Kubernetes em modo serverless através dos Virtual Nodes. Essa funcionalidade elimina a necessidade de gerenciar manualmente a infraestrutura de nós, permitindo que as equipes foquem exclusivamente nas aplicações.

- Managed Nodes (para comparação)

Antes de entender os Virtual Nodes, é importante lembrar como funcionam os Managed Nodes:

  - São instâncias de compute (VMs ou bare metal) dentro do tenancy do usuário.
  - Exigem que o time configure, atualize e gerencie o Kubernetes nos nós.
  - Incluem componentes como:
    - Kubelet: o "cérebro" do host.
    - Container Runtime (CRI-O ou containerd).
  - Permitem configurações personalizadas (ex: GPUs, NVMe, ARM/x86), mas exigem conhecimento técnico e manutenção constante.

- Virtual Nodes

  - São nós totalmente gerenciados e altamente disponíveis, que se apresentam ao Kubernetes como nós reais.
  - Baseados no projeto Virtual Kubelet da CNCF, que traduz a integração entre Kubernetes e OCI.
  - A Oracle é o primeiro grande provedor cloud a oferecer uma solução serverless Kubernetes totalmente gerenciada.
  - Localizados dentro de um único Availability Domain e Fault Domain no OCI.

Componentes principais:

1. Pod Management → gerenciamento do ciclo de vida dos pods é feito pelo Virtual Kubelet.
2. Container Instance Management → execução dos containers utilizando instâncias de container do OCI.

- Características e Benefícios

  - Escalabilidade simplificada: suporta até 1.000 pods por Virtual Node (com expectativa de aumentar esse limite).
  - Custo otimizado: você paga apenas pelos recursos consumidos pelas aplicações, sem custos com infraestrutura ociosa.
  - Alta densidade de pods: suporta mais de 10 vezes o número de pods em comparação a um nó tradicional.
  - Foco no aplicativo: elimina a preocupação com upgrades, troubleshooting ou capacidade de nós.
  - Serverless Kubernetes Experience: oferece elasticidade nativa e isolamento forte através das Container Instances do OCI.

# 4.  Supported Images and Shapes for Worker Nodes

Ao criar um cluster no Oracle Kubernetes Engine (OKE), você pode personalizar os worker nodes escolhendo tanto a imagem do sistema operacional quanto a shape (configuração de CPU e memória). Essa flexibilidade permite adaptar o cluster às necessidades específicas da aplicação.
# 5.  Prerequisite to Create an OKE Cluster
# 6.  Policy Configuration for Cluster Creation and Deployment
# 7.  Creating Kubernetes clusters Using Console Workflows
# 8.  Network Resource Configuration for Custom Cluster Creation and Deployment
# 9.  Understanding network connectivity for pods running on worker nodes-I
# 10. Understanding network connectivity for pods running on worker nodes-II
# 11. Examples-Network Resource Configuration for Cluster Creation and Deployment
# 12. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-I
# 13. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-II
# 14. Demo: Create Cluster using custom settings in the 'Custom Create' workflow - Managed Nodes-III