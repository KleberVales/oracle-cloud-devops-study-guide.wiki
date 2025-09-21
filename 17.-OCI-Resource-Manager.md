# Resource Manager Introduction and concepts

O OCI Resource Manager é um serviço gerenciado da Oracle Cloud Infrastructure (OCI) que automatiza o provisionamento e a gestão de recursos de nuvem utilizando Terraform. Ele permite que equipes de DevOps e administradores de infraestrutura gerenciem ambientes de forma consistente, segura e eficiente, sem precisar executar comandos do Terraform manualmente.

### Conceitos-Chave

- Configuration Source Provider
Permitem acessar configurações externas e integrá-las com a OCI. Suportam provedores como Bitbucket, Bitbucket Cloud, GitHub e GitLab, garantindo integração com sistemas de controle de versão.

- Configuration
Refere-se ao conjunto de arquivos Terraform que definem variáveis, recursos e provedores. É a base de toda a infraestrutura gerenciada pelo Resource Manager.

- Stacks
Representam uma coleção de configurações Terraform que definem e organizam recursos de infraestrutura como uma unidade única, facilitando consistência e reutilização.

- Actions (Ações disponíveis em um Stack)
   - Plan: mostra as mudanças que seriam aplicadas antes de executar.
   - Apply: cria ou atualiza os recursos definidos na configuração.
   - Destroy: remove os recursos previamente criados.
   - Edit: permite alterar a configuração.
   - Drift Detection: detecta diferenças entre a configuração declarada e a infraestrutura real.
   - Import State: importa o estado atual de recursos já existentes para o Terraform.

- Jobs
Representam as operações executadas em stacks (criação, atualização ou destruição).

   - Accepted: requisição recebida.
   - In Progress: em execução.
   - Succeeded: concluído com sucesso.
   - Failed: execução falhou.
   - Cancelling: em processo de cancelamento.
   - Canceled: operação cancelada.

- Templates
Modelos padronizados de configuração que permitem reutilizar padrões de infraestrutura em diferentes ambientes. Garantem consistência, reduzem erros e aceleram o processo de provisionamento.


# Creating your first stack

Nesta seção, veremos como criar o primeiro stack no OCI Resource Manager, passo a passo, utilizando uma configuração Terraform existente.

### Passo 1 – Preparar a configuração Terraform

1. Localize os arquivos .tf do seu projeto (sem incluir terraform.tfstate ou *.tfvars).
2. Crie um arquivo .zip contendo apenas os arquivos de configuração e módulos necessários.
   - Exemplo de comando:
      ```bash

         zip -ur myconf.zip *.tf

      ```
   - O parâmetro -r garante inclusão recursiva (para módulos).

3. Verifique o conteúdo do arquivo compactado:

```bash

unzip -l myconf.zip

```

### Passo 2 – Upload no OCI Resource Manager

1. Acesse o console OCI → Developer Services → Resource Manager → Stacks.
2. Clique em Create Stack e selecione a opção Zip File como fonte de configuração.
3. Faça upload do arquivo .zip.
   - Também seria possível usar Object Storage ou Git Provider, mas o .zip é mais simples neste caso.
4. Defina:
   - Nome do stack (ex.: My First Stack).
   - Descrição (opcional).
   - Compartimento onde será criado.
   - Versão do Terraform (ex.: 1.2 – a última suportada).

### Passo 3 – Variáveis

Após o upload, o wizard pedirá os valores das variáveis definidas no código Terraform:

- Algumas podem ser preenchidas automaticamente (ex.: compartment OCID, region).
- Outras exigem entrada manual, como:
   - subnet_cidr_block → exemplo: 10.0.1.0/24
   - vcn_name → exemplo: vcn01

### Passo 4 – Revisão e Criação do Stack

- Revise as informações.
- Clique em Create (sem selecionar Run Apply automatically para ver todos os passos).
- Agora o stack está criado e pronto para execução.

### Passo 5 – Executando o Plan

- Vá até o stack e selecione Plan.
- O Resource Manager exibirá os logs em tempo real.
- O resultado mostrará:
   - Resources to add
   - Resources to change
   - Resources to destroy
- Exemplo de saída:
   - 2 recursos a serem adicionados
   - Nada para modificar ou destruir

### Passo 6 – Executando o Apply

- Após revisar o plan, clique em Apply.
- Os logs são exibidos, e ao final você verá a mensagem Apply Complete.
- Agora os recursos definidos no Terraform foram criados na OCI.

### Passo 7 – Verificação dos Recursos

- Navegue até Networking → Virtual Cloud Networks.
- Confirme que as VCNs e subnets foram criadas conforme a configuração.

### Passo 8 – Editando um Stack

Existem duas formas principais de editar um stack:

1. Upload de novo .zip
   - Clique em Edit Stack.
   - Faça upload de um novo .zip com alterações no Terraform.
   - Exemplo: alterar o VCN Name de vcn01 para vcn02.
   - Execute novamente Plan → Apply.

2. Editar diretamente no Code Editor da OCI
   - Acesse Edit Terraform Configuration in Code Editor.
   - Modifique arquivos diretamente no console (ex.: mudar vcn02 para vcn03).
   - Salve as alterações.
   - Rode Plan ou Apply diretamente do editor.




# Using Source Providers

O OCI Resource Manager permite usar Terraform Source Providers como repositórios de configuração. Isso garante integração com sistemas de versionamento de código e facilita o gerenciamento centralizado das suas configurações IaC.

### Provedores Suportados

O OCI suporta os seguintes serviços como Configuration Source Providers:

- GitHub
- GitLab
- Bitbucket Cloud
- Bitbucket Server

### Fluxo de Trabalho

1. Criar o repositório
   - Configure um repositório no provedor de sua escolha (ex.: GitHub) contendo seus arquivos Terraform (.tf).
   - Configure um arquivo .gitignore para evitar o versionamento de arquivos indesejados, como terraform.tfstate e *.tfvars.

2. Gerenciar autenticação
   - No caso do GitHub, você pode:
      - Adicionar uma SSH Key à sua conta (usando a chave pública do Cloud Shell).
      - Criar um Personal Access Token (classic) com permissões:
         - repo
         - repo_status
         - repo_deployment
         - public_repo

3. Criar o Source Provider no OCI
   - Acesse: Developer Services → Resource Manager → Configuration Source Providers.
   - Informe:
      - Nome do provider (ex.: iac_github).
      - Compartimento.
      - Endpoint (github.com para contas públicas).
      - Token de acesso.
   - Valide a conexão para confirmar que o provedor foi configurado corretamente.

4. Criar o Stack usando o Source Provider
   - Vá para Resource Manager → Stacks → Create Stack.
   - Selecione Source Code Control System.
   - Escolha o provedor configurado (ex.: GitHub) e selecione o repositório/branch.
   - Informe os valores de variáveis definidas no Terraform (ex.: VCN name, CIDR block).
   - Finalize a criação do stack.

5. Executar Plan e Apply
   - Como em qualquer stack, rode:
      - Plan → mostra os recursos a serem criados, modificados ou destruídos.
      - Apply → aplica as mudanças e cria/atualiza os recursos na OCI.

### Atualizando a Configuração

1. Para mudar recursos, basta:
   - Alterar os arquivos Terraform localmente (ex.: renomear vcn01 para vcn02).
   - Fazer commit e push para o repositório remoto.
   - Rodar Plan ou Apply no Resource Manager.

2. O OCI detectará as mudanças automaticamente e aplicará os ajustes (criando, alterando ou destruindo recursos conforme necessário).



# Importing existing infrastructure  

O OCI Resource Manager permite importar infraestrutura já existente em um compartimento e gerar automaticamente a configuração Terraform correspondente. Esse processo é útil quando você deseja começar a gerenciar recursos existentes como código, sem precisar recriá-los manualmente.

### 🔹 Passos principais do processo

1. Seleção do Compartimento
   - Durante a criação de um novo stack, é possível escolher um compartimento existente que contém os recursos que serão importados.

2. Varredura dos Recursos
   - O Resource Manager escaneia o compartimento e identifica os recursos existentes.
   - É possível limitar a importação apenas a determinadas categorias (ex.: Core para redes VCN).

3. Criação da Configuração
   - Após a descoberta, o Resource Manager gera os arquivos Terraform automaticamente:
      - vars.tf → contém as variáveis do projeto.
      - provider.tf → define as informações do provedor (Oracle).
      - core.tf → inclui os recursos descobertos, como VCNs e sub-recursos criados automaticamente.

4. Inclusão no Stack
   - Toda a configuração gerada é adicionada ao stack, permitindo que a infraestrutura existente passe a ser gerenciada como código (IAC – Infrastructure as Code).

# Drift Detection

Drift Detection é um recurso do OCI Resource Manager que identifica diferenças (drift) entre a infraestrutura definida nos arquivos Terraform e o estado real dos recursos na nuvem.

O drift ocorre quando alterações manuais são feitas diretamente na infraestrutura, fora do Terraform, causando inconsistência, riscos de conformidade e perda de controle da infraestrutura como código (IaC).

### 🔹 Como funciona o Drift Detection
   1. Execução da Drift Detection
      - O Terraform analisa o estado atual da infraestrutura e o compara com o estado definido nos arquivos de configuração.
      - Um relatório é gerado caso sejam encontradas diferenças.

   2. Análise do Relatório
      - O relatório destaca quais recursos estão diferentes do esperado.
      - Exemplo: se uma regra de segurança foi adicionada manualmente em uma lista de segurança (Security List), o relatório mostrará a regra ausente nos arquivos Terraform.

   3. Correção da Configuração
      - Com base no relatório, o próximo passo é atualizar os arquivos Terraform (por exemplo, adicionando a regra manualmente criada).
      - Isso garante que os arquivos reflitam corretamente o estado atual da infraestrutura.

   4. Execução do Terraform Plan
      - O terraform plan exibe as mudanças que serão aplicadas para alinhar a infraestrutura com os arquivos de configuração.

   5. Execução do Terraform Apply
      - O terraform apply aplica as mudanças, garantindo que a infraestrutura corresponda ao estado esperado.

   6. Nova Execução da Drift Detection
      - Após aplicar as alterações, recomenda-se executar novamente o drift detection para confirmar que não há mais divergências.


# Templates 

No OCI Resource Manager, os templates fornecem configurações padronizadas que simplificam e automatizam o provisionamento e a gestão de recursos na nuvem.

Eles permitem definir padrões de infraestrutura comuns e reutilizá-los em diferentes ambientes, garantindo consistência, escalabilidade e eficiência.

### 🔹 Tipos de Templates
   - Oracle-provided templates: modelos prontos oferecidos pela Oracle, incluindo quickstarts, service templates e architecture-based templates.
   - Private templates: criados pelos próprios usuários a partir de suas configurações Terraform.

### 🔹 Como funcionam os Templates
   - 1. Definição da configuração
      - Você inicia com seus arquivos Terraform (.tf) que definem variáveis, recursos e provedores.

   - 2. Criação do Template
      - Os arquivos são agrupados em um template privado, que encapsula toda a configuração necessária.

   - 3. Reutilização do Template
      - Com um único template, é possível criar vários stacks (stack01, stack02, stack03...).
      - Isso acelera a criação de ambientes padronizados em diferentes compartimentos ou regiões.

   - 4. Uso do schema.yaml (opcional)
      - Permite personalizar os diálogos de entrada de variáveis exibidos ao usuário na criação do stack.
      - Melhora a usabilidade e deixa os templates mais profissionais, exibindo nomes amigáveis e campos organizados em grupos lógicos.

   - 5. Criação de um Stack a partir do Template
      - Navegue até Developer Services → Stacks → Create Stack → Template.
      - É possível escolher entre Oracle Templates ou Private Templates.
      - Ao selecionar um template privado, basta preencher os parâmetros (ex.: CIDR Blocks, nomes de VCNs) e criar o stack.


# Remote-exec and endpoints

O Resource Manager permite executar comandos em instâncias provisionadas por meio do provisioner remote-exec. Essa funcionalidade é útil para configurar automaticamente recursos após o provisionamento.

### 🔹 Execução em Instâncias Públicas
   - Quando a instância é criada em uma sub-rede pública com IP público e regras corretas de Security Lists ou NSGs, o remote-exec consegue se conectar via SSH diretamente.
   - Dessa forma, comandos podem ser executados de forma automática após o provisionamento.

### 🔹 Desafio em Instâncias Privadas
   - Para instâncias criadas em sub-redes privadas, o remote-exec não consegue acessar diretamente via SSH.
   - Nesse caso, é necessário configurar um Resource Manager Private Endpoint.

### 🔹 Private Endpoints
   - Permitem que o Resource Manager se conecte a instâncias em sub-redes privadas, garantindo segurança e isolamento de rede.
   - Podem ser criados:
      - Pelo Console OCI
      - Como parte da stack Terraform, adicionando o recurso de Private Endpoint no código.
   - Requisitos:
      - Uma VCN e uma sub-rede já definidos na configuração.

### 🔹 Configuração Terraform
1. Recurso Private Endpoint – define o endpoint privado na sub-rede escolhida.
2. Data Block – relaciona a instância privada ao endpoint que será usado.
3. Remote-exec Provisioner – utiliza o host do data block e executa os comandos desejados na instância privada.






