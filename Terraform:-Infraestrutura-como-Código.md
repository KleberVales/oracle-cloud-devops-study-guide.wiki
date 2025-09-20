# What is Infrastructure as code?

### 📌 Visão Geral

Infrastructure as Code (IaC) é a prática de gerenciar e provisionar infraestrutura de TI por meio de arquivos de configuração legíveis por máquina, em vez de ferramentas manuais e interativas. Essa abordagem traz:

- Eficiência: reduz tarefas manuais e otimiza o uso de recursos.
- Consistência: garante uniformidade e previsibilidade em processos e configurações.
- Escalabilidade: permite que sistemas lidem com cargas crescentes sem comprometer desempenho ou confiabilidade.

### 🎯 Objetivo 1 – Fundamentos do Terraform

- O que é o Terraform e por que ele é importante no contexto de IaC.
- Conceitos centrais:
   - Providers (provedores)
   - Resources (recursos)
   - State (estado)
- Fluxo de trabalho básico do Terraform:
   - init → inicializar o ambiente
   - plan → visualizar o plano de execução
   - apply → aplicar as mudanças
   - destroy → remover a infraestrutura

### 🎯 Objetivo 2 – Terraform com Oracle Cloud Infrastructure (OCI)

- Configuração do Terraform para interagir com o OCI.
- Gerenciamento de recursos OCI com Terraform, incluindo:
   - Compute instances
   - Componentes de rede
   - Armazenamento
- Implementação de exemplos práticos e casos de uso reais para consolidar o aprendizado.

### 🎯 Objetivo 3 – OCI Resource Manager

- Introdução ao OCI Resource Manager, serviço gerenciado da Oracle para Terraform.
- Benefícios:
   - Simplificação do gerenciamento de infraestrutura como código.
   - Automação de tarefas com maior confiabilidade.
- Funcionalidades avançadas:
   - Criação e gerenciamento de jobs
   - Drift detection (detecção de desvios entre configuração declarada e estado real)
   - Integração com fluxos de automação corporativos.




# Benefits and overview

### 📌 Visão Geral

O Terraform, desenvolvido pela HashiCorp, é uma das ferramentas mais populares e versáteis de Infrastructure as Code (IaC). Ele permite automatizar o provisionamento, atualização e destruição de recursos de infraestrutura, reduzindo esforço manual e erros humanos.

Com Terraform, é possível:

- Garantir consistência entre ambientes (desenvolvimento, teste e produção).
- Escalar recursos de acordo com a demanda, ideal para workloads dinâmicos.
- Versionar a infraestrutura em sistemas como Git, possibilitando colaboração e rastreabilidade.
- Trabalhar com múltiplos provedores de nuvem e ambientes on-premises de forma unificada.
- Reutilizar configurações por meio de módulos, simplificando arquiteturas complexas.
- Manter um rastro de auditoria claro das mudanças, reforçando transparência e conformidade.

### ⚙️ Conceitos Essenciais do Terraform

🔑 1. Comandos Fundamentais

- terraform init → inicializa o ambiente e baixa os plugins necessários.
- terraform plan → mostra o plano de execução antes de aplicar mudanças.
- terraform apply → aplica as mudanças e provisiona os recursos.
- terraform destroy → remove a infraestrutura criada.

🔌 2. Providers

- Plugins que permitem ao Terraform interagir com provedores de nuvem e APIs.
- Definem os recursos e data sources disponíveis.

🏗️ 3. Resources

- São os blocos centrais da infraestrutura.
- Representam serviços como máquinas virtuais, bancos de dados, redes, storage, entre outros.

📦 4. Variables

- Tornam os arquivos de configuração flexíveis e reutilizáveis.
- Permitem parametrizar valores sem alterar o código principal.

📤 5. Outputs

- Extraem e exibem informações úteis da configuração.
- Facilitam o compartilhamento de dados entre diferentes partes da infraestrutura.

🧩 6. Modules

- Agrupam recursos relacionados em pacotes reutilizáveis.
- Promovem organização, padronização e reaproveitamento de código.

📂 7. State

- Arquivo que mantém o estado atual da infraestrutura.
- Essencial para que o Terraform saiba o que já existe e o que precisa ser alterado.
- Garante consistência entre o código e os recursos provisionados.

### ✅ Conclusão

Compreender esses conceitos fundamentais do Terraform é o primeiro passo para gerenciar e automatizar sua infraestrutura de forma eficiente. Ao dominar comandos, providers, resources, variables, outputs, modules e state, você estará preparado para aplicar boas práticas de IaC em qualquer ambiente.

# Terraform Commands

### 📌 Visão Geral

O Terraform CLI (Command Line Interface) é a ferramenta usada para interagir com o Terraform, permitindo criar, gerenciar e implantar recursos de infraestrutura como código. Ele é essencial para executar fluxos de trabalho de IaC de forma eficiente e automatizada.

### 🔑 Principais Comandos do Terraform

- terraform version
   - Exibe a versão atual do Terraform instalada.
   - Útil para garantir consistência em ambientes de equipe.

- terraform init
   - Prepara o diretório de trabalho para outros comandos.
   - Inicializa a configuração do backend e baixa os providers e módulos necessários.
   - É o primeiro passo antes de qualquer operação.

- terraform validate
   - Verifica se os arquivos de configuração estão sintaticamente válidos e consistentes.
   - Ajuda a identificar erros antes de executar mudanças.

- terraform plan
   - Mostra as mudanças que serão aplicadas com base na configuração atual.
   - Gera um plano de execução para revisão antes da aplicação.

- terraform apply
   - Executa as ações propostas no plano.
   - Cria, atualiza ou remove recursos para alinhar a infraestrutura ao código.

- terraform destroy
   - Remove todos os recursos definidos na configuração.
   - Útil para desmontar ambientes que não são mais necessários.

- terraform output
   - Exibe os valores de saída definidos no módulo raiz.
   - Facilita o compartilhamento de informações entre configurações ou o resumo do estado atual.

- terraform fmt
   - Reorganiza os arquivos de configuração no estilo padrão do Terraform.
   - Mantém consistência e legibilidade no código, facilitando a colaboração.

### ✅ Conclusão

Dominar esses comandos fundamentais do Terraform é essencial para gerenciar infraestrutura como código de forma eficiente, segura e colaborativa. Eles compõem o núcleo do fluxo de trabalho do Terraform, desde a inicialização até a destruição controlada de recursos.

# Variables

### 📌 Visão Geral

As variáveis no Terraform permitem tornar as configurações mais dinâmicas, reutilizáveis e fáceis de manter. Elas possibilitam a parametrização dos arquivos de configuração, simplificando ajustes sem a necessidade de modificar diretamente os blocos de recursos.

### 🏗️ Definição de Variáveis

- Um bloco de variável pode conter:
- description → explica a finalidade da variável.
- type → define o tipo de dado (ex.: string, number, bool).
- default → valor padrão usado caso nenhum outro seja fornecido.
- validation → regras para garantir que o valor fornecido seja válido.

Exemplo:
```Hcl
variable "compartment_ID" {
  description = "OCI compartment OCID"
  type        = string
  default     = "default_compartment_ID"
  validation {
    condition     = length(var.compartment_ID) > 0
    error_message = "compartment_ID must be provided."
  }
}

variable "availability_domain" {
  description = "OCI availability domain name"
}
```

### 📦 Uso de Variáveis em Recursos

As variáveis são referenciadas com o prefixo var. dentro dos blocos de recursos.

Exemplo de uso em um recurso OCI Instance:
```Hcl
resource "oci_core_instance" "example_instance" {
  availability_domain = var.availability_domain
  compartment_id      = var.compartment_ID
  # outros parâmetros...
}

```

Isso garante que a instância seja criada no compartimento e domínio de disponibilidade definidos dinamicamente.

### 📂 Arquivo terraform.tfvars

- O arquivo terraform.tfvars é usado para atribuir valores às variáveis.
- Ele separa os dados de configuração do código da infraestrutura, mantendo os arquivos mais limpos e organizados.

Exemplo de terraform.tfvars:
```Hcl
compartment_ID       = "ocid1.compartment.oc1..aaaaexample"
availability_domain  = "Uocm:PHX-AD-1"
```
Esses valores são automaticamente aplicados às variáveis definidas no código.

### ✅ Benefícios do Uso de Variáveis

- Flexibilidade: fácil adaptação a diferentes ambientes (dev, test, prod).
- Reutilização: evita duplicação de código.
- Manutenção simplificada: mudanças centralizadas em variáveis, sem alterar recursos diretamente.
- Escalabilidade: facilita ajustes em grandes infraestruturas.

# Provider

### 📌 Visão Geral

Um Terraform provider é um plugin que permite ao Terraform interagir com uma plataforma de infraestrutura específica — como Oracle Cloud Infrastructure (OCI), Docker, ou ambientes on-premises. Os providers são componentes essenciais que funcionam como uma ponte entre os arquivos de configuração do Terraform e os serviços que você deseja gerenciar.

Cada provider implementa seu próprio conjunto de recursos, data sources e funcionalidades específicas, permitindo que você controle e automatize infraestrutura de forma consistente e centralizada.

### 🧭 Tipos de Providers

1. Cloud Providers
   - Interagem com plataformas de nuvem como OCI, AWS, Google Cloud, entre outras.
   - Permitem gerenciar VMs, redes, armazenamento e outros recursos de nuvem.

2. On-Premises Providers
   - Suportam infraestrutura local com ferramentas como VMware, OpenStack e Docker.
   - Automatizam recursos físicos e virtuais em data centers privados.

3. Specialized Providers
   - Gerenciam serviços específicos como:
      - DNS
      - Bancos de dados (MySQL, PostgreSQL)
      - CDNs
      - Ferramentas de monitoramento (Prometheus)
   - Expandem o uso do Terraform para além da infraestrutura tradicional.

### ⚙️ Configuração de Providers

- 🔹 Bloco required_providers

Define o nome lógico do provider e sua origem:
```Hcl

terraform {
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = ">= 4.0.0"
    }
  }
}

```

source: indica onde buscar o plugin (Terraform Registry, repositório privado, etc.).

version: garante compatibilidade e estabilidade ao definir a versão desejada.

- 🔹 Bloco provider

Contém os detalhes de autenticação e configuração:
```Hcl

provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  private_key_path = var.private_key_path
  region           = var.region
}

```

- Os valores podem ser definidos diretamente ou referenciados via terraform.tfvars.
- Também é possível usar autenticação baseada em token, alterando os parâmetros conforme necessário.

### ✅ Boas Práticas

- Sempre defina o provider identifier corretamente para garantir que o Terraform localize e utilize o plugin adequado.
- Use versionamento para evitar incompatibilidades em ambientes colaborativos.
- Centralize credenciais e parâmetros sensíveis em arquivos como terraform.tfvars para facilitar a manutenção.

### 🎯 Conclusão

Compreender e configurar corretamente os providers é fundamental para aproveitar todo o potencial do Terraform. Eles permitem que você gerencie uma ampla gama de recursos — em nuvem, local ou serviços especializados — a partir de um único arquivo de configuração, promovendo automação, consistência e escalabilidade.


# Resources

### 📌 Visão Geral

Em Terraform, resources são os blocos fundamentais usados para construir e gerenciar componentes de infraestrutura. Eles representam serviços e elementos como máquinas virtuais, redes, volumes de armazenamento, bancos de dados e muito mais. Cada recurso é definido de forma declarativa, especificando o estado desejado da infraestrutura.

### 🧩 Tipos de Recursos

Os recursos podem ser agrupados em categorias, cada uma com propósitos distintos:

- Compute: instâncias de máquinas virtuais, containers, etc.
- Network: VCNs, subnets, gateways, regras de segurança.
- Storage: volumes de bloco, buckets de objetos, arquivos.
- Esses grupos são frequentemente organizados sob o prefixo core, como em oci_core_instance.

### ⚙️ Estrutura de um Bloco de Recurso

```Hcl

resource "oci_core_instance" "example_instance" {
  availability_domain = var.availability_domain
  compartment_id      = var.compartment_ID
  shape               = "VM.Standard2.1"
  metadata = {
    ssh_authorized_keys = file("~/.ssh/id_rsa.pub")
  }
  # outros atributos...
}

```

- resource: palavra-chave que inicia o bloco.
- "oci_core_instance": tipo do recurso (instância de compute no OCI).
- "example_instance": nome único do recurso dentro da configuração.
- Atributos: pares chave-valor que definem propriedades do recurso.
   - Podem ser obrigatórios ou opcionais, dependendo do tipo.
- metadata: bloco adicional para configurações extras, como chaves SSH.


# Outputs

### 📌 Visão Geral

Em Terraform, o conceito de outputs permite extrair e exibir informações de recursos provisionados após a aplicação das configurações. Os outputs são definidos nos arquivos de configuração para tornar atributos ou valores de recursos acessíveis externamente ou referenciáveis por outras partes da infraestrutura.

### 🧩 Finalidade dos Outputs

- Exibir valores importantes após o provisionamento (ex.: IDs, IPs, nomes).
- Compartilhar dados entre módulos ou entre diferentes configurações.
- Facilitar integrações com scripts externos ou ferramentas de automação.
- Ajudar na depuração e no entendimento do estado atual da infraestrutura.

### ⚙️ Exemplo de Uso

- 🔹 Bloco de Recurso
```Hcl

resource "oci_core_subnet" "example_subnet" {
  # configurações do subnet...
}

resource "oci_core_instance" "example_instance" {
  subnet_id      = oci_core_subnet.example_subnet.id
  compartment_id = var.compartment_ID
  # outras configurações...
}

```

O recurso example_instance referencia dinamicamente o ID do subnet criado, garantindo que o Terraform gerencie dependências corretamente.

- 🔹 Bloco de Output

```Hcl

output "subnet_id" {
  value = oci_core_subnet.example_subnet.id
}

```

- 🔹 Bloco de Output

```Hcl

output "subnet_id" {
  value = oci_core_subnet.example_subnet.id
}

```

- Após aplicar a configuração (terraform apply), o Terraform exibirá o ID do subnet como resultado.
- Isso é útil para resumo pós-provisionamento ou para uso em scripts externos.

### ✅ Benefícios

- Automação: facilita o uso de valores em pipelines CI/CD.
- Organização: separa lógica de infraestrutura da apresentação de dados.
- Flexibilidade: permite reaproveitar valores sem duplicação de código.

### 🎯 Conclusão

Outputs são uma ferramenta poderosa para resumir, compartilhar e conectar recursos dentro e fora do Terraform. Ao usar outputs corretamente, você melhora a manutenção, integração e rastreabilidade da sua infraestrutura como código.

# Modules

### 📌 Visão Geral

Módulos em Terraform são pacotes auto-contidos de configurações que agrupam recursos relacionados. Eles permitem encapsular e reutilizar componentes de infraestrutura, tornando suas configurações mais modulares, organizadas e fáceis de manter.

### 🧩 Estrutura de um Módulo

Um módulo típico contém:

- Variáveis de entrada (variables.tf) → tornam o módulo flexível e reutilizável.
- Recursos (main.tf) → definem os componentes da infraestrutura.
- Outputs (outputs.tf) → expõem informações úteis após o provisionamento.

Exemplo de módulo localizado em modules/compute-instance/main.tf:

- Define variáveis como instance_name, image_ID e subnet_ID.
- Cria uma instância OCI chamada example_instance, usando os valores das variáveis.

### 🔗 Uso de Módulo no Arquivo Principal

No arquivo main.tf da raiz do projeto:
```Hcl

module "compute_instance" {
  source         = "./modules/compute-instance"
  instance_name  = "web-server"
  image_ID       = "ocid1.image.oc1..example"
  subnet_ID      = "ocid1.subnet.oc1..example"
}

``` 

- O bloco module referencia o caminho do módulo.
- Os valores fornecidos são passados para as variáveis do módulo.
- O recurso example_instance será criado com base nesses valores.

### ✅ Benefícios dos Módulos

- Reutilização: use o mesmo módulo em diferentes ambientes (dev, test, prod).
- Padronização: mantém consistência na criação de recursos.
- Manutenção simplificada: alterações no módulo se propagam para todos os usos.
- Escalabilidade: facilita o crescimento da infraestrutura com menos esforço.

### 🎯 Conclusão

Ao encapsular componentes em módulos, você transforma sua infraestrutura em código mais escalável, reutilizável e confiável. Módulos são ideais para equipes que buscam organização e eficiência na gestão de ambientes complexos.

# State 

### 📌 Visão Geral

O Terraform state é uma parte crítica do funcionamento do Terraform. Ele mantém o mapeamento entre os arquivos de configuração e os recursos reais criados na infraestrutura. O arquivo de estado padrão é chamado terraform.tfstate e é essencial para que o Terraform saiba o que já existe, o que precisa ser atualizado e o que deve ser destruído.

### 🧩 Estrutura do State File

O arquivo de estado é um JSON que contém:

- Informações de versão do Terraform.
- Recursos gerenciados e seus atributos.
- Configurações e parâmetros usados na criação.
- Metadados e dependências entre recursos.

Esse detalhamento permite que o Terraform entenda a infraestrutura atual e planeje mudanças de forma precisa.

### 🔄 Funções do State File

- Rastreamento do estado atual: mantém informações sobre todos os recursos criados.
- Gerenciamento de dependências: garante que recursos sejam criados, atualizados ou destruídos na ordem correta.
- Controle de concorrência: utiliza state locking para evitar que múltiplas operações sejam executadas simultaneamente no mesmo arquivo, prevenindo conflitos.

### 🔐 Segurança do State File

- O arquivo pode conter dados sensíveis (atributos de recursos, credenciais, metadados).
- Deve ser protegido contra acesso não autorizado.
- Recomenda-se o uso de armazenamento remoto para maior segurança e colaboração.

### 🌐 Armazenamento Remoto

O Terraform suporta backends para armazenar o state file de forma remota, como:

- OCI Object Storage Buckets
- OCI Resource Manager
- HashiCorp Cloud

Benefícios:

- Segurança aprimorada (criptografia e controle de acesso).
- Colaboração em equipe (acesso compartilhado e seguro).
- Recuperação de desastres (backup e versionamento).

# Preparing the environment 

### 📌 Visão Geral

Antes de criar sua primeira configuração Terraform com Oracle Cloud Infrastructure (OCI), é necessário preparar o ambiente. Esse processo garante que o Terraform esteja instalado corretamente e que a autenticação com o OCI seja configurada de forma segura e eficiente.

### 🖥️ Instalação do Terraform

- Download: obtenha o pacote Terraform adequado para seu sistema operacional.
- Extração: descompacte os arquivos baixados.
- PATH: adicione o binário do Terraform ao PATH do sistema para acesso via terminal.
- Verificação: execute terraform version para confirmar a instalação.

### ☁️ Uso do OCI Cloud Shell

- O Cloud Shell é um ambiente de shell baseado em navegador, já pré-configurado com Terraform.
- Ele vem integrado ao seu tenancy OCI, pronto para uso imediato.
- Neste curso, os exemplos utilizam o Cloud Shell para simplificar a reprodução dos passos.

### 🔑 Ordem de Avaliação de Parâmetros no Terraform

O Terraform verifica os parâmetros de autenticação na seguinte ordem de prioridade:

1. Configuração no provider block → maior prioridade.
2. Variáveis de ambiente (ex.: export OCI_TENANCY_OCID=...).
3. Perfil não padrão no arquivo de configuração do OCI (ex.: dev).
4. Perfil DEFAULT no arquivo de configuração do OCI → usado como fallback.

### 🐧 Exemplo em Linux

- Exportar variáveis de ambiente diretamente:
```bash

export OCI_TENANCY_OCID="ocid1.tenancy.oc1..example"
export OCI_USER_OCID="ocid1.user.oc1..example"
export OCI_REGION="us-ashburn-1"

```
- Também é possível definir essas variáveis em perfis bash para carregamento automático.

### 🪟 Exemplo em Windows

- Definir variáveis de ambiente via PowerShell ou Configurações do Sistema.

### 🔐 Autenticação com Security Token

- O security token pode ser usado em vez de chaves de API.
- O provider block fica mais simples, pois o token já contém as credenciais necessárias.
- O token expira automaticamente após um período, garantindo segurança adicional.

# Terraform Workflow 

### 📌 Visão Geral

Nesta lição, aprendemos a criar a primeira configuração Terraform no Oracle Cloud Infrastructure (OCI) e a navegar pelo workflow básico do Terraform. O processo envolve desde a escrita do arquivo de configuração até a criação e destruição de recursos, garantindo um ciclo completo de provisionamento de infraestrutura como código.

### 🧩 Estrutura do Workflow Terraform

1. Terraform Configuration File (main.tf)
   - Arquivo escrito em HCL (HashiCorp Configuration Language).
   - Contém blocos de provider, resources e variáveis.
   - Exemplo inicial: criação de um VCN (Virtual Cloud Network) no OCI.

2. terraform init
   - Inicializa o ambiente de trabalho.
   - Faz download dos providers necessários (ex.: oracle/oci).
   - Cria a pasta .terraform e arquivos de log.

3. terraform plan
   - Compara a configuração com o estado atual da infraestrutura.
   - Gera um plano de execução mostrando o que será criado, alterado ou destruído.
   - Exemplo: plano indicando a criação de 1 recurso (VCN).

4. terraform apply
   - Aplica as mudanças descritas no plano.
   - Cria, atualiza ou remove recursos para alinhar a infraestrutura ao código.
   - Exige confirmação com "yes".
   - Exibe o OCID do recurso criado (ex.: VCN01).

5. terraform destroy
   - Remove todos os recursos definidos na configuração.
   - Lê o state file e garante a ordem correta de destruição.
   - Exige confirmação com "yes".
   - Exemplo: remoção do VCN criado anteriormente.

### 🖥️ Demonstração no OCI Cloud Shell

- Utilização do Code Editor no Console OCI para criar o diretório iac e o arquivo main.tf.
- Configuração inicial do provider block (com linhas comentadas para Cloud Shell).
- Criação do recurso oci_core_virtual_network com parâmetros:
   - compartment_id (OCID do compartimento iac).
   - cidr_block, dns_label e display_name.
- Execução dos comandos init, plan, apply e destroy diretamente no Cloud Shell.



# Change infrastructure - updating your configuration files

### 📌 Visão Geral

Nesta lição, aprendemos como modificar configurações Terraform para adicionar mais recursos, melhorar a reutilização e aumentar a capacidade de gerenciamento da infraestrutura. O processo envolve:

- Uso de variáveis.
- Separação do arquivo main.tf em múltiplos arquivos (variables.tf, provider.tf, etc.).
- Criação de um arquivo terraform.tfvars para armazenar valores específicos do ambiente.
- Implementação de módulos para encapsular e reutilizar recursos.

### 🗂️ Organização dos Arquivos

- main.tf → contém a configuração principal (providers, recursos, módulos).
- variables.tf → define variáveis como region, compartment_ocid, vcn01_cidr_block, vcn01_display_name.
- provider.tf → armazena o bloco de configuração do provider.
- terraform.tfvars → contém os valores atribuídos às variáveis, permitindo reutilização em diferentes ambientes.

O Terraform combina automaticamente todos os arquivos .tf no diretório antes de aplicar, garantindo a ordem correta.

### 🔧 Uso de Variáveis

- Substituímos valores fixos por variáveis (var.region, var.compartment_ocid, etc.).
- Isso aumenta a flexibilidade e facilita a manutenção.
- O arquivo terraform.tfvars permite definir valores diferentes para cada ambiente (ex.: dev, test, prod).

### 📦 Introdução a Módulos

- Criamos um diretório vcn_module para encapsular a criação de uma VCN (Virtual Cloud Network).
- Estrutura do módulo:
   - main.tf → define o recurso (oci_core_virtual_network).
   - variables.tf → declara variáveis usadas dentro do módulo.
   - outputs.tf → expõe valores que podem ser reutilizados fora do módulo (ex.: OCID da VCN).
- No main.tf da raiz, substituímos o bloco de recurso pela invocação do módulo:

```Hcl
module "vcn01" {
  source              = "./vcn_module"
  compartment_ocid    = var.compartment_ocid
  vcn01_cidr_block    = var.vcn01_cidr_block
  vcn01_display_name  = var.vcn01_display_name
}
```

### 🔄 Execução do Workflow

1. terraform init → reexecutado após introduzir módulos, para validar e baixar dependências.
2. terraform plan → mostra o plano de execução, agora baseado no módulo.
3. terraform apply → cria a VCN conforme definido no módulo.
4. Reuso do módulo → copiamos a invocação do módulo para criar uma segunda VCN (vcn02), desta vez passando valores diretamente no bloco do módulo.

### ✅ Conclusão

- Separar arquivos (main.tf, variables.tf, provider.tf, terraform.tfvars) melhora a organização e legibilidade.
- O uso de variáveis e tfvars permite reutilização e flexibilidade entre ambientes.
- A criação de módulos promove padronização, reuso e escalabilidade da infraestrutura.
- Esse é o primeiro passo para explorar recursos mais avançados, como o OCI Resource Manager.

