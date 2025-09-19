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

# Variables

# Provider

# Resources

# Outputs

# Modules

# State 

# Preparing the environment 

# Terraform Workflow 

# Change infrastructure - updating your configuration files