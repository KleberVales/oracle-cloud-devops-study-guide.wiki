# 1.  module overview
# 2.  Introduction to Kubernetes

Kubernetes (também chamado de K8s) é uma plataforma open-source para gerenciar workloads e serviços containerizados, oferecendo configuração declarativa e automação.

Ele resolve os principais desafios encontrados ao rodar microservices em ambientes distribuídos, como:

- Containers falhando ou travando.
- Agendamento de containers em máquinas específicas.
- Dificuldade em atualizar ou reverter aplicações containerizadas.
- Escalar containers para cima ou para baixo de acordo com a demanda.

🚩 O problema

- Desenvolvedores criam aplicações em containers (como fez Jamal).
- Funcionam bem em ambiente de teste, mas quando chegam à produção, a equipe de operações (Tricia) precisa lidar com centenas de containers.
- Gerenciar isso manualmente é inviável → necessidade de automação.

🎼 A solução: Kubernetes

Kubernetes atua como um maestro de orquestra:

- Define quantos containers de cada tipo devem rodar.
- Decide em quais servidores (nodes) eles devem ser executados.
- Monitora a saúde dos containers e substitui os que falham.
- Escala automaticamente conforme a carga.

🖥️ Arquitetura básica

- Master Node → Componente de controle, responsável por manter o “estado desejado” da aplicação.
- Worker Nodes → Máquinas que rodam os containers.
- Pods → A menor unidade no Kubernetes, composta por um ou mais containers que trabalham juntos.

⚙️ Exemplo prático

- Tricia define que quer rodar:
  - 3 containers do microservice A
  - 2 containers do microservice B
  - 2 containers do microservice C

➡ Kubernetes distribui automaticamente esses pods nos worker nodes disponíveis.\
➡ Se um nó falhar, novos pods são criados em nós saudáveis.

🌟 Benefícios principais do Kubernetes

- Self-healing → Se um container falhar, ele é recriado automaticamente.
- Escalabilidade automática → Ajusta recursos conforme a carga de trabalho.
- Zero downtime → Permite rodar atualizações e implantações contínuas sem indisponibilidade.
- Eficiência de recursos → Usa de forma otimizada a infraestrutura de nuvem.
- Automação simplificada → Operações complexas podem ser feitas com alguns comandos.



# 3.  📌 Kubernetes Architecture 

A arquitetura do Kubernetes é composta por dois planos principais que trabalham juntos para garantir o funcionamento e a escalabilidade do cluster.

### 🏗️ 1. Cluster Architecture

#### 🔹 Control Plane

- kube-apiserver
- etcd
- kube-scheduler
- kube-controller-manager

#### 🔹 Data Plane (Worker Nodes)

O Data Plane é a parte do cluster responsável por executar as aplicações.
Os worker nodes são máquinas virtuais (VMs) ou físicas, gerenciadas em node pools no OKE.

Cada worker node:

- Executa Pods → unidades básicas de execução no Kubernetes.
- Dentro dos Pods rodam os containers.
- Os containers são criados a partir de imagens armazenadas em registries (ex.: Oracle Container Registry – OCIR, Docker Hub, GitHub Container Registry).

Além disso, cada node contém componentes essenciais:

- Kubelet → garante que os pods definidos no manifesto estejam rodando.
- Kube-proxy → cuida da rede e do balanceamento de tráfego entre pods e services.
- Container Runtime (ex.: Docker, containerd) → executa os containers.

### 🧭 Implantação

- Um cluster pode conter um master node (Control Plane) e vários worker nodes (Data Plane)
- Pode ser implantado on-premises ou em provedores de nuvem, como a Oracle Cloud Infrastructure (OCI)

Responsável por gerenciar e orquestrar o cluster, garantindo que o estado atual dos recursos corresponda ao estado desejado. Ele inclui componentes como:

# 4 Kubernetes Components

### Aplicação no cluster (objetos lógicos)

#### 1. Node
- Menor unidade de hardware no Kubernetes.
- Representa uma máquina de trabalho (VM ou física).
- Contém o runtime de containers e pode executar múltiplos pods.

#### 2. Pod
- Unidade básica do Kubernetes.
- Agrupa containers, armazenamento e IP de rede.
- Normalmente contém um container principal, mas pode ter sidecars (ex: logs, proxy).
- Cada pod tem um IP privado, mas são efêmeros → se morrem, recebem novo IP.

#### 3. Service
- Cria um endpoint estável para acessar pods que mudam constantemente de IP.
- Tipos de Service:
    - ClusterIP → Padrão, acessível apenas dentro do cluster.
    - NodePort → Expõe o serviço via IP do node + porta fixa.
    - LoadBalancer → Cria um balanceador de carga externo (ex.: OCI Load Balancer).

#### 4. Ingress
- Controla o roteamento de tráfego externo para múltiplos serviços.
- Permite mapear domínios e rotas (ex.: /placeorder → Service A, /cancelorder → Service B).
- Suporta protocolos seguros (HTTPS) e múltiplos serviços sob o mesmo IP.

#### 5. Deployment
- Objeto do Kubernetes para gerenciar réplicas de pods.
- Permite:
   - Criar e atualizar pods automaticamente.
   - Escalar horizontalmente.
   - Fazer rollback de versões anteriores.
   - Fazer rolling updates sem downtime.

#### 6. ConfigMap
- Armazena variáveis de configuração em formato key-value.
- Evita a necessidade de rebuildar imagens sempre que uma config muda.
- Ex.: URLs de banco de dados, variáveis de ambiente.

#### 7. Secret
- Similar ao ConfigMap, mas para dados sensíveis.
- Ex.: senhas, tokens, chaves SSH.
- Armazenados em formato base64 e usados com criptografia no cluster.

#### 8. Volumes
- Permitem persistência de dados, já que pods são efêmeros.
- Dados armazenados em volumes sobrevivem à reinicialização de pods.
- Usados, por exemplo, em bancos de dados.

#### 9. StatefulSets
- Usados para aplicações stateful (com estado), como MySQL, PostgreSQL, Oracle DB.
- Garantem:
  - Identificadores de rede estáveis.
  - Armazenamento persistente.
  - Escalonamento e atualizações ordenadas.
- Ex.: em um cluster MySQL, apenas o pod primário recebe escritas, e os secundários são sincronizados.

--- 
### 🔑 Control Plane Components

O Control Plane contém os principais serviços de gestão do cluster:

#### 1. API Server

  - Porta de entrada de todas as requisições externas (kubectl, REST API).
  - Faz autenticação e roteia chamadas para os demais componentes internos.

#### 2. etcd

  - Banco de dados key-value que armazena todo o estado do cluster.
  - Guarda configs, métricas e metadados de pods, serviços e deployments.

#### 3. Kube-scheduler

  - Responsável por alocar pods em nodes.
  - Analisa limites de recursos, disponibilidade e requisitos declarados no manifesto YAML.

#### 4. Controller Manager

- Executa vários controladores que monitoram o estado do cluster:
  - Replication Controller
  - Endpoint Controller
  - Namespace Controller
  - Service Account Controller
  - DaemonSet Controller
  - Job Controller
- Corrige divergências entre estado atual e estado desejado.

#### 5. Cloud Controller Manager

- Introduzido no Kubernetes 1.6 (ainda em fase alpha).
- Permite integração direta com provedores de nuvem (como OCI, AWS, GCP).
- Executa controladores específicos do provedor.

--- 

### 🔑 Worker Node Components

Os nodes executam os pods e têm três serviços principais:

#### 1. Kubelet
- Gerencia os pods dentro do node.
- Garante que os containers definidos nos manifestos estejam rodando e saudáveis.

#### 2. Kube-proxy
- Atua como proxy de rede e load balancer interno.
- Garante a comunicação entre pods e também entre pods e serviços.

#### 3. Container Runtime
- Responsável por executar os containers.
- Kubernetes suporta runtimes compatíveis com OCI: Docker, CRI-O, rkt.




# 5.  📌 Kubernetes Features

⚙️ Kubernetes Features

Kubernetes oferece diversos recursos avançados para gerenciar aplicações em containers:

- Health Checks:
  - Readiness Probes → verifica se o app está pronto para receber tráfego.
  - Liveness Probes → detecta se o app está vivo, substituindo pods inativos.
- Networking → conecta containers, isola workloads e expõe serviços.
- Service Discovery → permite que containers encontrem e se conectem entre si.
- Load Balancing → distribui tráfego entre réplicas de containers.
- Logging → gera logs por pod, permitindo monitorar o comportamento da aplicação.
- Rolling Updates → atualiza containers em produção com mínimo downtime.
- Automatic Bin Packing → distribui containers de forma inteligente nos nodes, levando em conta recursos e restrições.
- Replication & Autoscaling → mantém o número desejado de réplicas, aumentando ou reduzindo conforme CPU ou métricas customizadas.
- Volume Management → garante persistência de dados mesmo que os pods sejam reiniciados.
- Resource Usage Monitoring → monitora consumo de CPU, memória e custo associado.

# 6.  Demo: Kubernetes Basic Commands - I

Ao trabalhar com Kubernetes, utilizamos principalmente a ferramenta de linha de comando kubectl.
Com ela, é possível interagir com o cluster, inspecionar recursos, criar ou remover objetos e realizar operações de manutenção.

Aqui estão os comandos básicos mais utilizados:

1. Informações sobre o cluster

- kubectl version → mostra a versão do cliente e do servidor Kubernetes.
- kubectl cluster-info → exibe informações sobre o cluster em execução.
- kubectl get nodes → lista todos os nós do cluster e seu status.

2. Trabalhando com Pods

- kubectl get pods → lista os pods em execução no namespace padrão.
- kubectl get pods -n <namespace> → lista pods em um namespace específico.
- kubectl describe pod <nome-do-pod> → mostra detalhes de um pod, incluindo eventos e status.
- kubectl logs <nome-do-pod> → exibe os logs de um pod.
- kubectl exec -it <nome-do-pod> -- /bin/sh → acessa o terminal interativo de um pod.

3. Trabalhando com Deployments

- kubectl get deployments → lista os deployments existentes.
- kubectl create deployment <nome> --image=<imagem> → cria um deployment simples.
- kubectl scale deployment <nome> --replicas=<n> → escala um deployment para o número desejado de réplicas.
- kubectl rollout status deployment/<nome> → verifica o status de uma atualização.
- kubectl rollout undo deployment/<nome> → desfaz a última atualização.

4. Trabalhando com Services

- kubectl get services → lista os serviços configurados.
- kubectl expose deployment <nome> --type=NodePort --port=80 → expõe um deployment como serviço.

5. Trabalhando com Configurações e Arquivos YAML

- kubectl apply -f <arquivo.yaml> → aplica a configuração definida em um arquivo YAML.
- kubectl delete -f <arquivo.yaml> → remove o recurso definido no arquivo.
- kubectl get all → lista todos os recursos do namespace atual.

6. Namespaces

- kubectl get namespaces → lista todos os namespaces.
- kubectl create namespace <nome> → cria um novo namespace.
- kubectl delete namespace <nome> → remove um namespace.

7. Depuração

- kubectl describe <recurso> <nome> → mostra informações detalhadas de um recurso.
- kubectl top pods → exibe uso de CPU e memória por pod (necessário metrics-server).
- kubectl top nodes → exibe uso de CPU e memória por nó.

# 6.  Demo: Kubernetes Basic Commands - II
# 7.  Demo: Kubernetes Basic Commands - III
# 8.  Demo: Kubernetes Basic Commands - IV
# 9.  Demo: Kubernetes Basic Commands - V
# 10. Demo: Kubernetes Basic Commands - VI
# 11. Demo: Kubernetes Basic Commands - VII
# 12. Demo: Kubernetes Basic Commands - VIII
# 13. Demo: Kubernetes Basic Commands - IX
# 14. Demo: Kubernetes Basic Commands - X
# 15. Demo: Kubernetes Basic Commands - XI