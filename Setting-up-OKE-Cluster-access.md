# 1. Accessing a Cluster Using Kuberctl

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

# 2. Accessing a Cluster Using cloud shell and local terminal

Para gerenciar um cluster Kubernetes no OCI (OKE), usamos o kubectl, que precisa estar configurado para se conectar ao cluster correto por meio do kubeconfig file. Existem duas formas principais de acesso: Cloud Shell e Local Shell.
# 3. Connecting to Managed Nodes Using SSH
# 4. Setting Up a Bastion for Cluster Access-I
# 5. Setting Up a Bastion for Cluster Access-II