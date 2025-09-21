# DevOps: Overview

O DevOps surge como solução para superar os desafios da separação entre desenvolvimento (Dev) e operações (Ops), que tradicionalmente trabalhavam em silos e geravam atrasos, falhas em produção e conflitos internos.

Ele promove colaboração, automação e uma cultura contínua, permitindo entregas rápidas e estáveis. O ciclo de vida DevOps é composto por 8 fases integradas: plan, code, build, test, release, deploy, operate e monitor.

Diferente apenas do ágil ou da integração contínua, o DevOps cobre todo o processo, garantindo entrega contínua (CI/CD), monitoramento constante e feedback rápido.

Entre os benefícios estão:

- Maior qualidade de software e estabilidade.
- Redução de custos e tempo de entrega.
- Melhor engajamento e colaboração entre equipes.
- Inovação mais rápida e previsível.


# OCI DevOps Service

O OCI DevOps Service é a solução da Oracle Cloud para CI/CD (Continuous Integration e Continuous Delivery), que simplifica o ciclo de vida de entrega de software. Ele permite armazenar, versionar, compilar, testar e implantar aplicações de forma automatizada, integrada e segura.

Principais recursos:

- Code Repositories: repositórios privados no OCI ou integração com GitHub, GitLab e Bitbucket.
- Build Pipelines: pipelines automatizados que compilam e testam código a cada commit ou pull request.
- Deployment Pipelines: orquestram implantações em OCI Compute, Functions e OKE (Oracle Kubernetes Engine).
- Deployment Strategies: suporte a blue-green, canary e rolling updates, reduzindo riscos e evitando downtime.
- Integração com OCI Services: funciona com VMs, Kubernetes, Functions, Vault, Artifact Repositories e outros.

Benefícios:

- Automação completa do ciclo de entrega de software.
- Escalabilidade, com runners gerenciados para builds paralelos.
- Integração nativa com serviços OCI e interoperabilidade com Git.
- Segurança e confiabilidade, com menos erros manuais e correção rápida de falhas.
- Baixo custo, pagando apenas pelos recursos de destino usados na implantação.

### Serviços abordados

**OCI Compute**

É um dos serviços fundamentais da Oracle Cloud Infrastructure (OCI) — e funciona como o “motor” que permite executar aplicações, sistemas e cargas de trabalho na nuvem.

O OCI Compute permite que você provisione e gerencie instâncias de computação — ou seja, servidores virtuais ou físicos que rodam seus aplicativos, bancos de dados, APIs, etc. Você pode escolher o tipo de instância ideal para sua necessidade, configurar recursos como CPU, memória, rede e armazenamento, e escalar conforme o uso

🧩 Tipos de instância disponíveis

Tipo de Instância | Descrição
-- | --
Bare Metal | Acesso direto ao servidor físico. Ideal para alto desempenho e isolamento.
Máquina Virtual (VM) | Ambiente virtualizado que compartilha o hardware físico com outras VMs.
Instâncias Expansíveis | VMs que aumentam temporariamente o desempenho da CPU em picos de uso.




# Case Study – I: Migrando e Modernizando o site Vision Stays no OCI

## Contexto

- Cliente Tricia (rede de hotéis Vision Stays) → quer migrar seu site estático para a nuvem e adicionar novas funcionalidades como reserva online e integração com terceiros.
- Consultor Steve → apresenta os benefícios de migrar para Oracle Cloud Infrastructure (OCI) usando uma abordagem cloud native.

## O que é cloud native

- Aplicações desenhadas para explorar escalabilidade, elasticidade, resiliência e flexibilidade da nuvem.
- Tecnologias envolvidas: microserviços, containers, Kubernetes (OKE), functions, APIs, DevOps (CI/CD).

## Etapas do projeto

1. Migração inicial

- Hospedar o site estático em OCI Compute (VM).
- Usar OCI Load Balancer para distribuir tráfego, melhorar disponibilidade, segurança (SSL, roteamento, persistência de sessão).
- Criar IAM Policies para controle de acesso seguro.

2. Introdução de novas funcionalidades com microserviços

- Quebrar monólito em microservices.
- Usar OKE (Kubernetes) para gerenciar containers.
- Implementar funções serverless com OCI Functions.
- Armazenar imagens e artefatos no OCI Container Registry e Artifact Registry.

3. Integração e comunicação

- Usar OCI API Gateway para expor APIs e integrar com sistemas externos.
- Aplicar Service Mesh para comunicação segura e observável entre microserviços.

4. Banco de dados e segurança

- Utilizar Autonomous Database (serverless) para dados persistentes.
- Configurar Web Application Firewall (WAF) para proteção contra ataques.
- Usar OCI Vault para gestão de chaves e segredos.

5. Automação e Observabilidade

- Automatizar ciclo de desenvolvimento com OCI DevOps Projects e OCI Resource Manager (Terraform).
- Monitoramento com OCI Logging, Monitoring e Notifications.

# Case Study - II: Vision Stays Application

O Vision Stays é um estudo de caso que demonstra como projetar e implantar uma aplicação escalável na Oracle Cloud Infrastructure (OCI), utilizando práticas de Cloud Native e DevOps.

Arquitetura principal:

- Microservices: customer service, hotel service e booking service, containerizados e implantados no OCI Container Engine for Kubernetes (OKE).
- Serverless Functions: criadas para integração com terceiros, expostas e protegidas via OCI API Gateway.
- Banco de dados: uso do Autonomous JSON Database para armazenar dados gerados pelos microsserviços.
- Front-end: hospedado em OCI Compute VM com Load Balancer e proteção do Web Application Firewall (WAF).

DevOps e CI/CD:

- Integração com OCI DevOps Project, utilizando Code Repository, Build Pipelines e Deployment Pipelines.
- Criação de artefatos armazenados em OCI Artifact/Container Registry.
- Estratégias de deploy: Blue-Green e Canary, garantindo confiabilidade e menor impacto.

Serviços complementares:

- Notifications & Streaming: envio de alertas (e.g., novas reservas).
- Vault: armazenamento seguro de credenciais.
- Observability (Monitoring, Logging, Events, Alerts): métricas em tempo real, automação de respostas e análises detalhadas para manter performance e segurança.

Conclusão:

Essa arquitetura ilustra como combinar microsserviços, containerização, serverless e práticas de DevOps na OCI para entregar aplicações modernas, seguras, escaláveis e com alta disponibilidade.




