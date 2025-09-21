# 1. Acessando um cluster usando Kubectl

O kubectl é a principal ferramenta de linha de comando para gerenciar clusters Kubernetes criados com o OCI Container Engine for Kubernetes (OKE).

### 📌 Pré-requisitos

- Ter o kubectl instalado localmente ou utilizar o Cloud Shell, que já vem com o kubectl configurado.
- Configurar o kubeconfig file, responsável por armazenar os detalhes de acesso ao cluster.

### 📂 O kubeconfig file

- Arquivo padrão: ~/.kube/config.
- Contém as informações necessárias para acessar o cluster.
- Permite gerenciar múltiplos clusters por meio de contexts.
- O campo current-context define para qual cluster os comandos kubectl serão direcionados.

🔑 Ponto importante:

O kubeconfig file inclui um comando OCI que gera dinamicamente um token de autenticação sempre que um comando kubectl é executado.

- Esse token é:
   - De curta duração
   - Específico para o cluster
   - Específico para cada usuário

### ⚙️ Integração com perfis da OCI CLI

- O comando presente no kubeconfig utiliza o perfil atual da OCI CLI para gerar tokens.
- Caso utilize múltiplos perfis (multi-tenancy), é possível especificar qual perfil usar:

```bash

export OCI_CLI_PROFILE=<profile-name>

```

- Onde <profile-name> corresponde ao nome definido no arquivo de configuração da OCI CLI.

### ✅ Verificando acesso ao cluster

Após configurar o kubeconfig corretamente:

```bash

kubectl get nodes

```

- O comando deve retornar a lista de nodes disponíveis no cluster.

### 🔐 Integração com CI/CD e MFA

- Para automação com ferramentas de CI/CD, é necessário utilizar Service Accounts com tokens de autenticação no kubeconfig.
- Em ambientes protegidos com MFA (Multi-Factor Authentication):
   - Atualize o kubeconfig com parâmetros extras (--profile, --auth, security token).
   - Configure a variável de ambiente OCI_CLI_PROFILE para o perfil verificado por MFA.

Exemplo:
```bash

export OCI_CLI_PROFILE=<mfa-profile>

```

# 2. Acessando um cluster usando o Cloud Shell e o terminal local

Para gerenciar um cluster Kubernetes no OCI (OKE), usamos o kubectl, que precisa estar configurado para se conectar ao cluster correto por meio do kubeconfig file. Existem duas formas principais de acesso: Cloud Shell e Local Shell.

### ☁️ 1. Cloud Shell Access

- Se o endpoint da API do Kubernetes do cluster possuir IP público, é possível acessar via Cloud Shell.
- No OKE Console, clique em Access Cluster.

    - Será exibida uma janela com o comando exato para configurar o kubeconfig file.
    - Se já existir um arquivo kubeconfig no local padrão, as informações do novo cluster serão adicionadas como um novo contexto.

- Caso você queira salvar o kubeconfig em outro local ou com outro nome, é necessário configurar a variável de ambiente KUBECONFIG apontando para esse arquivo.
- Para validar o acesso:

```bash

kubectl get nodes

```
→ Deve listar os nós do cluster.

### 💻 2. Local Terminal Access

- Se o endpoint da API do Kubernetes não possuir IP público, ainda é possível acessar localmente, desde que sua rede esteja peered com o VCN do cluster.
- Passos principais:

   - Gerar um par de chaves API Signing Key e registrar a chave pública no OCI Console do usuário.
   - Instalar e configurar a OCI CLI, que será usada para interagir com o cluster.
   - Garantir que o kubectl esteja instalado na sua máquina e que sua versão seja compatível com a versão do Kubernetes no control plane.
   - Configurar o kubeconfig file usando a OCI CLI, salvando-o no diretório padrão (~/.kube/config) ou especificando outro caminho via variável KUBECONFIG.

- Para validar o acesso:

```bash

kubectl version
kubectl get nodes

```
   - kubectl version → mostra a versão local do kubectl e a versão do Kubernetes no control plane.
   - kubectl get nodes → retorna os nós do cluster.

### ✅ Resumo:

- Cloud Shell → acesso simplificado quando o cluster tem IP público.
- Local Terminal → requer configuração adicional (API keys + OCI CLI + kubeconfig), mas permite acesso mesmo sem IP público, desde que a rede esteja conectada ao VCN do cluster.

# 3. Conectando-se a nós gerenciados usando SSH

Durante o ciclo de vida de um cluster Kubernetes, pode ser necessário acessar os worker nodes para tarefas como manutenção, inspeção de configuração, coleta de logs ou troubleshooting. Esse acesso deve ser habilitado quando necessário e desabilitado após o uso, garantindo segurança.

O acesso via SSH pode ser feito tanto pelo Cloud Shell quanto pelo terminal local, mas traz riscos adicionais, pois expõe os nós de trabalho a conexões externas.

### 🔑 Pré-requisitos

- Se uma chave pública SSH foi informada durante a criação do managed node pool, ela já está instalada em todos os worker nodes desse pool.
- Apenas worker nodes podem ser acessados via SSH (virtual nodes não permitem SSH).

### 🌐 1. Worker Nodes em Public Subnet

- Antes de conectar, é necessário criar uma ingress rule no Network Security Group (NSG) ou na Security
   - List da subnet:
      - Permitir SSH (porta 22).
      - Escopo da regra: 0.0.0.0/0 (permitindo acesso de qualquer origem).
- Obtenção do IP público do worker node:
   - Via comando:
   ```bash
     kubectl get nodes -o wide
   ```
   - Ou pelo OKE Console → Node Pool → Nodes.
- Conexão via SSH a partir de um sistema Unix/Linux:
```bash
ssh opc@<node_IP_address>
```
- Se a chave privada não estiver em ~/.ssh/id_rsa, usar a opção -i:
```bash
ssh -i /caminho/para/minha_chave opc@<node_IP_address>
```
- Alternativamente, a chave privada pode ser configurada no arquivo de configuração do SSH (~/.ssh/config ou /etc/ssh/ssh_config):
```bash
Host mynode
    HostName <node_IP_address>
    User opc
    IdentityFile /caminho/para/minha_chave
```
- Permissões corretas da chave privada:
```bash
chmod 600 /caminho/para/minha_chave
```

### 🔒 2. Worker Nodes em Private Subnet

- Esses nós possuem apenas IP privado, acessíveis apenas dentro do VCN.
- Formas de acesso:
   - Cloud Shell private access, conectando-se sem expor os nós à internet.
   - OCI Bastion Service (recomendado pela Oracle), que cria uma camada segura para conexões externas.

### ✅ Resumo

- Public Subnet → acesso via SSH direto com IP público (mediante regra de segurança).
- Private Subnet → acesso restrito; recomendado o uso do OCI Bastion Service ou Cloud Shell Private Access.

Sempre proteger a chave privada e aplicar as permissões corretas.


# 4. Configurando um Bastion para Acesso ao Cluster – Parte I

### 📌 Por que usar Bastion?

- Para executar operações no cluster com kubectl ou acessar os worker nodes, é necessário acesso ao Kubernetes API endpoint.
- Quando o endpoint e os nós estão em private subnets, regras de segurança podem impedir o acesso direto.
- O OCI Bastion Service resolve isso, oferecendo um gateway seguro, controlado e auditado para acessar recursos no VCN.

### 🔑 O que é o OCI Bastion Service?

- Implanta um bastion host dentro do VCN, funcionando como intermediário para conexões SSH.
- Permite acesso seguro a:
   - Compute Instances
   - OKE Clusters (API Endpoint e Worker Nodes)
   - Databases
- Suporta Private Endpoints, garantindo que recursos em private subnets sejam acessíveis com segurança.
- Possui controles granulares de acesso, permitindo que apenas usuários autorizados utilizem o bastion.

### 👥 Responsabilidades

- VCN Administrator
   - Criação de VCN, subnets e security rules (para o cluster e para o bastion).

- Cluster Administrator
  - Criação e gerenciamento do bastion.
  - Configuração de acesso ao Kubernetes API endpoint e worker nodes.
  - Criação de bastion sessions.

- Cluster User
  - Criação de bastion sessions para acessar o Cluster API endpoint.

⚠️ IAM Policies são fundamentais para permitir que cada grupo execute suas operações.

### 🔐 IAM Policies – Exemplos

- Security Admins (gerenciam o bastion):
  - manage bastion-family
  - manage virtual-network-family
  - read instance-family
  - read instance-agent-plugins
  - inspect work-requests

- Bastion Users (criam e usam sessões):
  - use bastions in tenancy
  - read instances
  - read vcn
  - manage bastion-session
  - read subnets
  - read instance-agent-plugins
  - read vnic-attachments
  - read vnics

- Fine-grained policies (ex.: acesso restrito a um host com um usuário específico):
  - Exemplo: restringir sessão ao usuário do SO (session_username) em um compute instance alvo.

- Security Auditors (somente leitura):
  - read bastion-family
  - inspect tenancy

### ⚙️ Configuração de Rede

- Criar uma private subnet para o bastion no mesmo VCN do cluster.
- Adicionar regras de segurança:
   - Egress → TCP/6443 do bastion para o subnet do Kubernetes API endpoint.
   - Ingress → TCP/6443 no subnet do API endpoint para permitir tráfego do bastion.
- Isso garante comunicação entre o bastion e o Kubernetes API endpoint.

### 🛠️ Passos do Administrador do Cluster

- Criar um bastion no OCI Console.
- Definir propriedades:
  - CIDR Block Allow List (ex.: 0.0.0.0/0 ou faixas restritas de IPs).
- Compartilhar o OCID do bastion com os cluster users.
- Configurar IAM Policies para limitar os recursos acessíveis (ex.: apenas API endpoint, sem acesso SSH aos worker nodes).

### 📄 Exemplo de Policy para Cluster Users

Permite criar, conectar e encerrar sessões de bastion para acessar o Kubernetes API endpoint na porta 6443:

```text

Allow group cluster-users to manage bastion-session in compartment ABC 
where target.subnet.id = 'ocid1.subnet.oc1..xxxxx' 
and target.port = 6443

```

### 👩‍💻 Passos do Cluster User

- Criar o kubeconfig file para o cluster (via OCI CLI).
- Editar o kubeconfig → atualizar a linha server: com o IP e porta (6443).
- Criar uma bastion session (via Console ou CLI).
- Obter o comando SSH Tunnel (inclui chave privada, porta local, session IP e porta).
- Executar o comando SSH Tunnel no local terminal ou Cloud Shell.

➡️ A partir daí, comandos kubectl podem ser executados até o timeout da sessão.

### ✅ Resumo

- O OCI Bastion Service garante acesso seguro ao API endpoint e aos worker nodes em private subnets.
- Administradores configuram a rede, políticas e bastion.
- Usuários criam sessões seguras via bastion para operar no cluster com kubectl.


# 5. Configurando um Bastion para Acesso ao Cluster – Parte II

### 📌 Contexto

Nesta segunda parte, o foco está em habilitar o acesso SSH aos worker nodes do cluster por meio do OCI Bastion Service.
Enquanto a primeira parte abordou o acesso ao Kubernetes API endpoint, agora veremos como configurar o bastion para permitir a gestão direta dos nós.

### 👥 Responsabilidades e Etapas

#### 🔹 VCN Administrator

Responsável por configurar a rede de forma que o bastion possa intermediar conexões SSH para os worker nodes.

Passos:

- Criar uma subnet para o bastion dentro do mesmo VCN do cluster.

  - Se já existir uma subnet configurada para o bastion acessar o API endpoint, ela pode ser reutilizada.

- Configurar regras de segurança:

  - Egress Rule (TCP/22) → Permitir tráfego da subnet do bastion para a subnet dos worker nodes (SSH).
  - Ingress Rule (TCP/22) → Permitir tráfego de entrada na subnet dos worker nodes proveniente do bastion.

#### 🔹 Cluster Administrator

Responsável por habilitar os nós e criar o bastion.

Passos:

- Habilitar o bastion agent no worker node (via Console).
  - Aguardar até 10 minutos para que o plugin seja ativado.
  - Confirmar que o status do Bastion Plugin esteja como Running antes de prosseguir.

- Criar o bastion:
  - Definir nome, VCN, subnet e CIDR Block Allow List.
  - Compartilhar o OCID do bastion com os usuários do cluster.

- Configurar IAM Policies para que os usuários tenham permissão de criar sessões e utilizar o bastion.
  - Caso necessário, restringir as permissões para limitar o escopo de acesso aos recursos.

#### 🔹 Cluster User

Responsável por iniciar sessões bastion e realizar o acesso via SSH.

Passos:

- Criar bastion session (via Console ou CLI).
  - Sessão será vinculada ao bastion e ao worker node alvo.

- Obter o comando SSH Tunnel (Console ou CLI).
  - O comando inclui parâmetros como chave privada, endereço de destino e porta (22).

- Executar o comando SSH Tunnel:
  - Pode ser rodado na estação de trabalho local ou no Cloud Shell.
  - Se necessário, substituir a chave privada no comando pelo caminho correto do arquivo .pem utilizado.

- Após estabelecer o túnel, o usuário terá acesso direto via SSH ao worker node, válido até o timeout da sessão.

### ✅ Benefícios

- O bastion atua como intermediário seguro para SSH.
- Permite auditoria e controle de acesso aos worker nodes.
- Garante que somente usuários autorizados consigam interagir com os nós, reduzindo exposição da infraestrutura.

### 📌 Resumo Final

- VCN Admin → Configura a rede e regras de segurança.
- Cluster Admin → Ativa bastion agent, cria o bastion e define políticas IAM.
- Cluster User → Cria sessão, executa SSH Tunnel e acessa os worker nodes.

