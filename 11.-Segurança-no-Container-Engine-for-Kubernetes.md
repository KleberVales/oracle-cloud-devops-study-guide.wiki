# Adicionando um Token de Autenticação de Conta de Serviço ao Arquivo Kubeconfig

### Visão Geral

Quando você configura o kubeconfig de um cluster, por padrão ele usa um comando da OCI CLI que gera um token de acesso curto e específico para usuários. Ferramentas de CI/CD e outros processos automatizados exigem tokens de longa duração e não atrelados a um usuário. A solução é criar um Service Account no Kubernetes, atribuir a ela permissões de administração de cluster e adicionar o token desse Service Account como um usuário no kubeconfig.

### Passo a Passo

1. Criar o Service Account e o ClusterRoleBinding

- Crie um Service Account no namespace desejado:
```bash
kubectl create serviceaccount my-ci-sa -n default
```

- Vincule esse Service Account a um ClusterRoleBinding com permissões de administrador de cluster:
```bash
kubectl create clusterrolebinding my-ci-sa-binding \
  --clusterrole=cluster-admin \
  --serviceaccount=default:my-ci-sa
```

2. Obter o Token do Service Account

- Liste os Secrets no namespace para identificar o secret gerado:
```bash
kubectl get secret -n default
```
- Extraia o token (substitua <secret-name> pelo nome do Secret relacionado ao Service Account):
```bash
TOKEN=$(kubectl get secret <secret-name> -n default \
  -o jsonpath="{.data.token}" | base64 --decode)
```

3. Adicionar o Token ao Kubeconfig

- Defina as credenciais de usuário no kubeconfig usando o token extraído:
```bash

kubectl config set-credentials ci-user \
  --token="$TOKEN"

```

- Atualize ou crie um contexto que use esse novo usuário:
```bash

kubectl config set-context ci-context \
  --cluster=<nome-do-cluster> \
  --user=ci-user \
  --namespace=default

```

- Ative o contexto:
```bash

kubectl config use-context ci-context

```

### Conclusão

Agora seu kubeconfig inclui um usuário baseado em Service Account, com token de longa duração e permissões de administrador de cluster. Ferramentas de CI/CD podem usar esse contexto para acessar o Kubernetes sem depender de tokens curtos de usuários humanos.

# Controle de Acesso no Container Engine for Kubernetes

### 📌 Visão Geral

O controle de acesso em clusters criados com o Container Engine for Kubernetes (OKE) combina dois mecanismos principais:

- OCI IAM (Identity and Access Management), que define permissões em nível de grupo e políticas.
- Kubernetes RBAC (Role-Based Access Control), que fornece controle refinado dentro do próprio cluster.

Esses dois sistemas trabalham em conjunto para garantir segurança e granularidade no acesso.

### 🏢 IAM (Identity and Access Management)

- Baseado em grupos: permissões são atribuídas a grupos de usuários (incluindo dynamic groups).
- Políticas: determinam quais operações podem ser realizadas, como:
   - Criar ou excluir clusters
   - Adicionar, remover ou modificar node pools
   - Criar, visualizar ou excluir objetos Kubernetes

IAM fornece o controle amplo sobre quem pode interagir com os recursos do OKE.

### ⚙️ Kubernetes RBAC

O RBAC do Kubernetes adiciona controle fino dentro do cluster:

- Roles: definem permissões para recursos dentro de um namespace específico.
- ClusterRoles: definem permissões globais, válidas em todos os namespaces e também para recursos não-namespaced (ex.: endpoints de API).

Associações:

- RoleBinding: vincula uma Role ou ClusterRole a um usuário, grupo ou ServiceAccount em um namespace específico.
- ClusterRoleBinding: vincula uma ClusterRole a usuários, grupos ou ServiceAccounts em todo o cluster.

### 🔄 Como IAM e RBAC Trabalham Juntos

1. Quando um usuário tenta executar uma operação:

- O IAM verifica se o grupo ou dynamic group do usuário possui permissões adequadas.
- Se aprovado, a operação prossegue.

2. Caso a operação também exija permissões adicionais dentro do cluster, o RBAC valida se o usuário possui a Role ou ClusterRole correspondente.

Exceção: operações de criação de Role e ClusterRole não passam pela checagem inicial do IAM.

### 🛡️ Boas Práticas

- Custom RBAC: é comum criar regras personalizadas para atender necessidades específicas.
- Para criar novas Roles ou ClusterRoles, o usuário deve já possuir permissões iguais ou superiores.
- Por padrão, usuários não têm RBAC atribuído, mas existem papéis pré-definidos como cluster-admin ou super-user.

### ✅ Conclusão

- IAM → fornece controle amplo e baseado em políticas de grupo.
- RBAC → adiciona granularidade e controle detalhado dentro do cluster.
- Juntos, garantem segurança, flexibilidade e governança no acesso ao Kubernetes no OKE.

# Gerenciando Segredos no Cluster Kubernetes

### 📌 Visão Geral

Gerenciar segredos em clusters Kubernetes é essencial para proteger informações sensíveis, como credenciais, chaves e certificados. No OCI Container Engine for Kubernetes (OKE), existem duas abordagens principais para armazenar e gerenciar segredos de aplicações:

1. Armazenar segredos em um repositório externo, acessado via Kubernetes Secrets Store CSI Driver.
2. Armazenar segredos como objetos Kubernetes, diretamente no etcd.

### 🔐 Método 1: External Secrets Store com Secrets Store CSI Driver

- O Secrets Store CSI Driver (secrets-store.csi.k8s.io) permite que pods montem múltiplos segredos, chaves e certificados como volumes.
- Integração transparente entre Kubernetes e repositórios externos de segredos.
- OCI Vault é um exemplo de repositório externo suportado.
- A Oracle fornece o Oracle Secrets Store CSI driver provider, que habilita o acesso direto a segredos armazenados no Vault.
- Benefícios:
   - Centralização e padronização da gestão de segredos.
   - Facilidade de rotação e atualização sem alterar os manifests das aplicações.

### 📂 Método 2: Kubernetes Secrets em etcd

- Segredos podem ser armazenados como objetos Kubernetes do tipo Secret.
- Esses objetos são persistidos no etcd, o banco de dados distribuído que mantém o estado do cluster.
- No OKE:
   - O etcd lê e grava dados em volumes de bloco do OCI Block Volume Service.
   - Todos os dados são criptografados em repouso por padrão.
   - A Oracle gerencia automaticamente a chave mestra de criptografia.
   - Usuários podem, opcionalmente, gerenciar suas próprias chaves.

### ✅ Conclusão

- O gerenciamento de segredos é um pilar da segurança em Kubernetes.
- Duas opções robustas estão disponíveis no OKE:
   - External Secrets Store com CSI Driver → ideal para integração com cofres corporativos como o OCI Vault.
   - Kubernetes Secrets em etcd → simples e nativo, com criptografia automática em repouso.
- Ambas as abordagens garantem proteção, integridade e flexibilidade no uso de informações sensíveis em aplicações.


# OKE: Segurança de Imagens

### 📌 Visão Geral

No cenário dinâmico de aplicações conteinerizadas, a segurança das imagens de contêiner é fundamental para proteger workloads em produção. No Oracle Container Engine for Kubernetes (OKE), três características principais garantem a postura de segurança:

1. Gerenciamento de vulnerabilidades (Security First)
2. Integridade inalterada (Unaltered Integrity)
3. Fontes confiáveis (Trusted Sources)

### 🔍 1. Security First – Gerenciamento de Vulnerabilidades

- Imagens de contêiner frequentemente incluem pacotes de sistema operacional com vulnerabilidades conhecidas.
- O Oracle Cloud Infrastructure Registry (OCIR) pode ser configurado para escanear imagens em busca de vulnerabilidades publicadas no banco CVE (Common Vulnerabilities and Exposures).
- O processo utiliza o OCI Vulnerability Scanning Service e a Vulnerability Scanning REST API.
- Funcionalidades:
   - Reescaneamento automático quando novas vulnerabilidades são adicionadas ao CVE.
   - Histórico de 13 meses de relatórios, com visão geral de vulnerabilidades, níveis de risco e links diretos para o CVE.
   - Possibilidade de desativar o scanner em repositórios específicos.

### 🔑 2. Unaltered Integrity – Garantia de Integridade

- Em ambientes de produção, é essencial garantir que a imagem não foi modificada desde sua publicação.
- O OCI Container Registry permite assinar imagens usando uma chave mestra de criptografia armazenada no OCI Vault.
- Características:
   - Uma imagem pode ter múltiplas assinaturas, cada uma vinculada a uma chave mestra distinta.
   - As assinaturas são associadas ao OCID da imagem, garantindo rastreabilidade.
   - O processo de assinatura exige o uso de uma chave RSA assimétrica do OCI Vault, fortalecendo a validação da integridade.

### 🤝 3. Trusted Sources – Fontes Confiáveis

- Administradores precisam garantir que imagens implantadas em produção venham de fontes confiáveis.
- Imagens assinadas permitem verificar tanto a origem quanto a integridade.
- É possível criar políticas de verificação de imagens no cluster, especificando quais chaves de criptografia devem ter sido usadas para assinar imagens.
- Isso garante que apenas imagens assinadas com chaves autorizadas do OCI Registry possam ser implantadas, reforçando a conformidade e a segurança.


# Aplicando o Uso de Imagens Assinadas do OCIR

### 📌 Visão Geral

Garantir a integridade e autenticidade das imagens de contêiner é essencial em ambientes de produção. No Oracle Container Engine for Kubernetes (OKE), é possível forçar o uso de imagens assinadas do Oracle Cloud Infrastructure Registry (OCIR), fortalecendo a segurança do ciclo de vida das aplicações.

### 🗝️ Assinaturas de Imagens no OCIR

- Uma imagem no OCIR pode ter múltiplas assinaturas, cada uma vinculada a uma chave mestra de criptografia diferente.
- Essa associação multichave adiciona camadas extras de segurança ao processo de verificação.

### ⚙️ Políticas de Verificação de Imagens

- Administradores podem definir até cinco chaves mestras de criptografia em uma image verification policy do cluster.
- Se nenhuma chave for especificada:
   - Qualquer imagem assinada pode ser puxada, independentemente da chave usada.
   - Imagens não assinadas também podem ser puxadas, comprometendo a segurança.

### 🖇️ Identificação de Imagens no OCIR

Cada imagem é identificada de forma única por:

1. Nome do repositório
2. Tag
3. Digest alfanumérico

O digest garante precisão e integridade na recuperação da imagem.

- No Image Information tab do OCIR, é possível obter:
   - O full path da imagem.
   - O digest correspondente.

### 🔐 Uso de Digest em Manifests

- Ao habilitar a política de verificação de imagens, todas as referências a imagens em pods e manifests devem usar o digest, e não apenas tags.
- Essa mudança exige a modificação de manifests existentes.
- Para cenários excepcionais, é possível sobrescrever a política adicionando a annotation:

```bash
oracle.image-policy.k8s.io/break-glass: "true"
```

### 🛡️ Permissões Necessárias

Para reforçar a segurança, é necessário conceder permissões específicas:

1. Uso de chaves do OCI Vault
   - Exemplo de política:
   ```bash
     allow any user to use keys in tenancy where request.user.id = '<cluster-ocid>'
   ```

2. Acesso a repositórios no OCIR
    - Exemplo de política:
    ```bash
    allow any user to read repos in tenancy where request.user.id = '<cluster-ocid>'
    ```

### ✅ Conclusão

A segurança de imagens no OKE é um pilar essencial para proteger aplicações conteinerizadas. O processo de enforcement de imagens assinadas garante:

- Integridade (uso de digests e assinaturas).
- Fontes confiáveis (políticas de verificação com chaves específicas).
- Flexibilidade controlada (uso de annotations para exceções).

# Criptografando Dados em Repouso e em Trânsito com o Serviço de Volume em Bloco

### 📌 Visão Geral

O Oracle Cloud Infrastructure (OCI) Block Volume Service garante que todos os volumes de bloco e seus backups sejam criptografados em repouso (at rest) usando AES 256 bits. Por padrão, a criptografia é feita com chaves gerenciadas pela Oracle, mas você pode optar por usar chaves próprias criadas e gerenciadas no OCI Vault.

Além disso, o serviço também oferece criptografia em trânsito (in-transit encryption) para conexões entre instâncias e volumes de bloco, aumentando a segurança dos dados durante a transmissão.

### 🔑 Criptografia em Repouso (Data at Rest)

- Padrão: Oracle-managed keys.
- Opcional: User-managed keys via OCI Vault.
- Se uma chave for desassociada, o volume volta a usar a chave padrão da Oracle.
- O etcd e os segredos do Kubernetes também são criptografados em repouso automaticamente.

### 🔄 Criptografia em Trânsito (Data in Transit)

- Paravirtualized attachments (VMs) → suportam criptografia em trânsito.
- iSCSI attachments (bare metal) → alguns shapes suportam criptografia em trânsito.
- Controlada pela propriedade isPVEncryptionInTransitEnabled em cada node pool.
- Pode ser configurada via Console, CLI ou API.

### ⚙️ Configuração em Kubernetes (PVCs e StorageClasses)

Ao criar Persistent Volume Claims (PVCs) com Block Volume Service, você pode definir:

1. Chave de criptografia (kms-key-id)
   - Define o OCID da chave mestra no Vault.
   - Garante que os dados sejam criptografados com a chave escolhida.

2. Tipo de anexo (attachment-type)
   - paravirtualized ou iSCSI.
   - Necessário definir como paravirtualized quando a criptografia em trânsito estiver habilitada.

3. Criptografia em trânsito (isPVEncryptionInTransitEnabled)
   - Ativa ou desativa a criptografia em trânsito por node pool.

### 📊 Interações entre Configurações

isPVEncryptionInTransitEnabled | attachment-type | kms-key-id definido | Resultado
-- | -- | -- | --
true | paravirtualized | user-managed key | Criptografia em repouso e em trânsito com chave do usuário
true | paravirtualized | não definido | Criptografia em repouso e em trânsito com chave Oracle
true | iSCSI | qualquer valor | Erro (não suportado)
false | paravirtualized | user-managed key | Criptografia apenas em repouso com chave do usuário
false | paravirtualized | não definido | Criptografia apenas em repouso com chave Oracle
false | iSCSI | user-managed key | Criptografia apenas em repouso com chave do usuário
false | iSCSI | não definido | Criptografia apenas em repouso com chave Oracle

### 🛠️ Exemplo de Provisionamento

1. Criar uma StorageClass com:
   - provisioner: blockvolume.csi.oraclecloud.com
   - attachment-type: paravirtualized
   - kms-key-id: <OCID da chave no Vault> (opcional)

2. Criar um PVC usando essa StorageClass.

3. Configurar o node pool com isPVEncryptionInTransitEnabled=true via Console, CLI ou API.

### ✅ Conclusão

- Criptografia em repouso é sempre aplicada (Oracle ou user-managed keys).
- Criptografia em trânsito depende do tipo de anexo e da configuração do node pool.
- OKE oferece flexibilidade para usar chaves próprias no Vault, garantindo maior controle e conformidade.



# Criptografando Dados em Repouso e em Trânsito com o Serviço de Armazenamento de Arquivos

### 📌 Visão Geral

O Oracle Cloud Infrastructure (OCI) File Storage Service (FSS) oferece um sistema de arquivos totalmente gerenciado, altamente disponível e escalável. A segurança é um dos pilares do serviço, garantindo que os dados estejam protegidos tanto em repouso (at rest) quanto em trânsito (in transit).

### 🛡️ Data at Rest Encryption

- Criptografia padrão: Todos os sistemas de arquivos e snapshots são criptografados em repouso usando AES-256.
- Oracle-managed keys: Por padrão, a Oracle gerencia as chaves de criptografia.
- Customer-managed keys (CMK): Você pode optar por usar chaves próprias armazenadas no OCI Vault, garantindo maior controle e conformidade.
- Rotação de chaves: Se você usar CMKs, pode definir políticas de rotação periódica para reforçar a segurança.
- Snapshots: Herdam automaticamente a política de criptografia do sistema de arquivos de origem.

### 🔄 Data in Transit Encryption

- O acesso ao File Storage Service é feito via NFS v3.
- Criptografia em trânsito é garantida por meio de TLS (Transport Layer Security) quando configurado com Kerberos.
- NFS Kerberos Security:
   - Permite autenticação forte e criptografia de tráfego entre clientes e o mount target.
   - Suporta modos de segurança como krb5 (autenticação), krb5i (integridade) e krb5p (privacidade, com criptografia completa).
- Rede segura: Além da criptografia, recomenda-se restringir o acesso ao mount target usando:
   - VCN Security Lists ou Network Security Groups (NSGs).
   - Export Options para limitar acesso por IP, usuário UNIX e permissões específicas.

### ⚙️ Camadas de Segurança no File Storage Service

O FSS aplica múltiplas camadas de segurança, cada uma reforçando a proteção dos dados:

1. IAM Policies – controlam quem pode criar, listar e gerenciar sistemas de arquivos, mount targets e exports.
2. Network Security – define quais IPs ou CIDRs podem acessar o mount target.
3. NFS Export Options – aplicam restrições por IP, usuário e privilégios de root.
4. NFS v3 UNIX Security – permissões de leitura/escrita baseadas em usuários e grupos UNIX.
5. NFS v3 Kerberos Security – autenticação e criptografia de tráfego em nível de protocolo.

### ✅ Boas Práticas

- Sempre habilitar criptografia em repouso (já é padrão).
- Usar CMKs no OCI Vault para workloads críticos ou que exigem conformidade regulatória.
- Habilitar Kerberos com krb5p para garantir criptografia ponta a ponta em trânsito.
- Restringir acesso de rede ao mount target apenas a IPs e sub-redes autorizadas.
- Aplicar export options para limitar privilégios e reforçar isolamento.

### 📊 Resumo

Cenário | Data at Rest | Data in Transit | Recomendação
-- | -- | -- | --
Padrão (Oracle-managed keys) | AES-256 com chaves Oracle | NFS sem criptografia | Usar apenas para ambientes de baixo risco
Customer-managed keys (Vault) | AES-256 com CMKs | NFS sem criptografia | Maior controle sobre chaves
Kerberos habilitado | AES-256 (Oracle ou CMKs) | NFS com krb5/krb5i/krb5p | Melhor prática para produção

### 🚀 Conclusão

O File Storage Service no OCI garante segurança de dados em múltiplos níveis. Com criptografia em repouso habilitada por padrão e a possibilidade de ativar criptografia em trânsito via Kerberos, você pode adaptar a solução às necessidades de conformidade e segurança da sua organização.


