# Fazendo pull de imagens do registry durante a implantação

Durante a implantação de uma aplicação em um cluster Kubernetes, é comum que imagens de contêiner precisem ser baixadas (pulled) de um container registry.
No OKE (Oracle Kubernetes Engine), essas imagens geralmente vêm do Oracle Cloud Infrastructure Registry (OCIR).

Para que esse processo funcione corretamente, dois passos principais devem ser seguidos:

### 🔑 Passo 1: Criar um Docker Registry Secret

- Use o comando kubectl create secret para criar um segredo com as credenciais da OCI.
- Esse segredo armazenará os dados de autenticação necessários para acessar o OCIR.

Exemplo simplificado do comando:
```bash
kubectl create secret docker-registry ocirsecret \
  --docker-server=phx.ocir.io \
  --docker-username='<tenancy-namespace>/<oci-username>' \
  --docker-password='<oci-auth-token>' \
  --docker-email='<email>'
```

📌 Onde:

- phx.ocir.io → nome do servidor do OCIR (aqui, phx é a região Phoenix).
- tenancy-namespace → namespace de Object Storage do seu tenancy (pode ser um código aleatório ou o nome do tenancy em minúsculas em contas antigas).
- oci-username → usuário OCI usado para autenticação.
- oci-auth-token → token de autenticação gerado no console da OCI. (Atenção: se houver caracteres especiais, coloque entre aspas simples ' ').
- email → endereço de e-mail associado à conta.

### 🔑 Passo 2: Configurar o Manifesto da Aplicação

No arquivo de manifesto da aplicação (geralmente deployment.yaml ou o podspec), é necessário:

1. Definir a imagem no container:
   - Especificar o nome e o local do repositório da imagem no OCIR.
   - Adicionar parâmetros como imagePullPolicy e ports.

Exemplo:
```yaml
containers:
  - name: minha-aplicacao
    image: phx.ocir.io/<tenancy-namespace>/meu-repositorio/minha-imagem:latest
    imagePullPolicy: IfNotPresent
    ports:
      - containerPort: 8080
```

2. Referenciar o segredo criado para autenticação:
```yaml
imagePullSecrets:
  - name: ocirsecret
```

Assim, o Kubernetes saberá qual segredo usar para autenticar no OCIR e puxar a imagem corretamente.

# Rótulos suportados para diferentes casos de uso - I

Este tópico aborda os principais rótulos que o Container Engine for Kubernetes (OKE) usa para controlar a topologia e a distribuição de pods em ambientes Oracle Cloud Infrastructure.

### Conceitos de Região, Availability Domain e Fault Domain

- Região\
É a localização geográfica onde a OCI hospeda data centers. Regiões são independentes e podem ter até três Availability Domains (ADs).

- Availability Domain (AD)\
É um data center dentro de uma região, conectado a outros ADs por rede de baixa latência e alta largura de banda. Cada AD tem infraestrutura isolada (energia, refrigeração).

- Fault Domain (FD)\
É um agrupamento de hardware dentro de um AD. Cada AD pode ter até três FDs, garantindo proteção adicional contra falhas de hardware.

### Principais Rótulos

1. topology.kubernetes.io/zone

- Adicionado automaticamente a cada worker node pelo OKE.
- Controla o agendamento de pods em nós de diferentes Availability Domains.
- Deve usar a versão abreviada do AD no valor, por exemplo:
   - PHX-AD-1, PHX-AD-2 (Phoenix)
   - UK-LONDON-1-AD-1, UK-LONDON-1-AD-2 (Londres)

2. oci.oraclecloud.com/fault-domain

- Atribuído automaticamente a nós (managed e virtual) com base no Fault Domain.
- Permite distribuir pods entre FDs para maior resiliência.
- Essencial em regiões com único AD para garantir alta disponibilidade.

3. node.kubernetes.io/exclude-from-external-load-balancers

- Quando presente em um node, faz com que os Services do tipo LoadBalancer não incluam esse node no backend.
- Útil para isolar nós de manutenção ou testes sem removê-los do cluster.

### Exemplo Prático de Agendamento por Zona e Fault Domain

Neste exemplo, um Deployment de NGINX só será agendado em nós que estejam na Availability Domain PHX-AD-1 e no Fault Domain FAULT-DOMAIN-3. Caso não existam nós nessas combinações, o pod ficará em status Pending.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-az-fd
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-az-fd
  template:
    metadata:
      labels:
        app: nginx-az-fd
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                - PHX-AD-1
              - key: oci.oraclecloud.com/fault-domain
                operator: In
                values:
                - FAULT-DOMAIN-3
            topologyKey: kubernetes.io/hostname
      containers:
      - name: nginx
        image: nginx
```

# Operador de Serviços OCI para Kubernetes

O OCI Service Operator para Kubernetes é um add-on open-source que permite criar, configurar e gerenciar recursos da Oracle Cloud Infrastructure diretamente de dentro do seu cluster Kubernetes, usando apenas comandos kubectl.

### O que é e por que usar

Este operador integra nativamente seu cluster com a OCI, eliminando a necessidade de alternar entre o Console, CLI ou outras ferramentas. Você define recursos OCI como parte do manifesto Kubernetes e o operador cuida do ciclo de vida desses objetos automaticamente.

### Arquitetura e componentes

- Operator Framework\
Fornece a base para desenvolver e executar operadores Kubernetes de forma escalável.

- Operator SDK\
Biblioteca que usa o controller-runtime para abstrair a lógica de controle e facilitar a criação de novos operadores.

- Operator Lifecycle Manager (OLM)\
Gerencia a instalação, atualização e remoção de operadores em modo declarativo.

O OCI Service Operator é distribuído como um bundle OLM, que inclui todos os CRDs, regras RBAC, ConfigMaps e deployments necessários para rodar no seu cluster.

### Serviços OCI suportados

- Autonomous Database\
Provisionamento de bancos transacionais, analíticos e data warehouse com patching e tuning automáticos.

- MySQL HeatWave\
Banco de dados MySQL open-source gerenciado, otimizado para cargas cloud-native.

- OCI Streaming\
Ingestão e consumo de streams de alta taxa de dados em tempo real.

- Service Mesh\
Comunicação centralizada, segura e observável entre microserviços.

# Gerenciando Ingress Controllers

O Ingress Controller no Kubernetes é o componente responsável por aplicar as regras definidas em recursos do tipo Ingress, atuando como balanceador de carga e roteador de tráfego HTTP/HTTPS para os serviços internos do cluster.

### 🧭 O que é um Ingress Resource?

- Um Ingress Resource é um manifesto Kubernetes que define regras de roteamento para tráfego externo.
- Permite consolidar múltiplas rotas em um único ponto de entrada, evitando a criação de vários serviços do tipo LoadBalancer.
- Ideal para gerenciar o acesso público ou privado a múltiplos serviços de forma centralizada.

### ⚙️ Tipos de Ingress Controllers no OKE
- 🔸 OCI Native Ingress Controller
   - Cria automaticamente um OCI Flexible Load Balancer.
   - Integra-se nativamente ao cluster OKE.
   - Aplica atualizações de regras de roteamento em tempo real.
   - Executa como um único pod em um nó de trabalho aleatório, garantindo distribuição equilibrada de carga.

- 🔸 NGINX Ingress Controller
   - Solução de terceiros amplamente utilizada.
   - Especializado em balanceamento e roteamento de tráfego.
   - Pode consumir mais recursos computacionais, especialmente com tráfego HTTPS intenso.
   - Requer configuração manual e atenção à escalabilidade.

### ✅ Benefícios da Consolidação via Ingress

- Reduz o número de serviços expostos externamente.
- Centraliza o controle de acesso e roteamento.
- Facilita a manutenção e escalabilidade de aplicações distribuídas.

# Executando aplicações em nós baseados em ARM

Os nós baseados em ARM no Oracle Kubernetes Engine (OKE) oferecem uma alternativa de infraestrutura com melhor relação custo-desempenho, isolamento de segurança aprimorado e performance consistente, graças ao modelo de núcleo single-threaded dos processadores ARM.

### 🧠 Benefícios dos Nós ARM

- Preço/desempenho superior em comparação com shapes tradicionais
- Isolamento de segurança por núcleo, ideal para workloads sensíveis
- Performance previsível para aplicações em produção

### 🧱 Tipos de Shapes ARM

Você pode escolher entre:

   - Bare Metal ARM (Ampere A1): alta performance e controle total
   - VM Flex ARM: flexibilidade de alocação de OCPUs e memória

Ambos são alimentados pelo processador Ampere Altra, otimizado para cargas cloud-native.

### 🧩 Como configurar nós ARM no OKE

- Os shapes ARM devem ser especificados durante a criação do cluster ou do node pool
- Pode ser feito via Console, CLI ou API
- Clusters devem estar na versão Kubernetes 1.19.7 ou superior
- Após criado, não é possível alterar o shape ARM para outro tipo, nem vice-versa
- A imagem usada no node pool deve ser compatível com ARM

### 📦 Executando Pods em Nós ARM

Em clusters heterogêneos (com nós ARM e x86), use o campo nodeSelector no manifesto do pod para garantir que ele seja agendado apenas em nós ARM:

```yaml
spec:
  nodeSelector:
    kubernetes.io/arch: arm64
```

O nodeSelector compara os rótulos dos nós com os valores definidos no pod, garantindo agendamento preciso.

### 🌐 Imagens Multi-Arquitetura

Para executar aplicações em múltiplas arquiteturas (ARM e x86), use imagens multi-arch (manifest list), armazenadas em registries compatíveis com OCI:

- Criadas a partir de uma única árvore de código
- Contêm variantes para ARM e x86 sob o mesmo tag
- Ferramentas suportadas: Docker buildx, Podman, Builder

Exemplo de imagens:

- golang:alpine
- alpine:latest

### ✅ Considerações Finais

- Escolha shapes ARM com base nas necessidades da aplicação
- Use nodeSelector para agendamento exclusivo em nós ARM
- Utilize imagens multi-arch para compatibilidade entre arquiteturas
- Planeje bem a configuração inicial, pois os shapes não podem ser alterados após criação
- Com essas práticas, você garante uma infraestrutura eficiente, segura e otimizada para aplicações modernas em ambientes Kubernetes.

# Executando aplicações em nós com GPU

Os nós com GPU aproveitam a capacidade de processamento paralelo das placas NVIDIA para workloads intensivos em dados, como machine learning e processamento de imagens. No OKE, esses nós são disponibilizados com shapes especiais e imagens Oracle Linux já pré-carregadas com as bibliotecas CUDA, garantindo integração imediata com sua aplicação.

### 🧩 Shapes e Imagens para GPU

- Shapes de VM com GPU
   - VM.GPU2.1, VM.GPU3.1, VM.GPU3.2, VM.GPU3.4
   - VM.GPU.A10.1, VM.GPU.A10.2

- Shapes Bare Metal com GPU
   - BM.GPU2.2, BM.GPU3.8, BM.GPU4.8
   - BM.GPU.A100-V2.8, BM.GPU.A10.4

- Imagens
   - Selecione sempre a imagem com “GPU” no nome
   - Incluem CUDA (Compute Unified Device Architecture) para uso das GPUs

A disponibilidade de shapes varia por domínio de disponibilidade, limites de serviço e cotas do compartimento.

### ⚙️ Configuração de Nós GPU no OKE

- Requer Kubernetes 1.19.7 ou superior.
- Defina o shape GPU e a imagem Oracle Linux GPU ao criar o node pool (Console, CLI ou API).
- Após provisionar, não é possível alterar entre shapes GPU e não-GPU.
- Assegure-se de que sua VCN permite comunicação com a API do Kubernetes.
- GPU só é suportado em Managed Node Pools; Virtual Node Pools não oferecem essa funcionalidade.

### 📦 Agendando Pods em Nós GPU

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cuda-pod
spec:
  containers:
  - name: cuda-app
    image: nvcr.io/nvidia/cuda:11.0-runtime
    resources:
      limits:
        nvidia.com/gpu: 1
```

- O Kubernetes só agendará este pod em nós que possuam ao menos 1 GPU disponível.
- Ajuste o valor conforme o número de GPUs necessárias pela aplicação.
 
