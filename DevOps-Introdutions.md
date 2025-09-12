# DevOps: Overview

## O que é DevOps?

- Cultura, práticas e ferramentas que unem Desenvolvimento (Dev) e Operações (Ops).
- Objetivo: entregar software com mais rapidez, qualidade e segurança.

## Princípios fundamentais

- Colaboração entre equipes de dev e ops.
- Automação de build, testes, deploy e monitoramento.
- Integração Contínua (CI): código integrado e testado várias vezes ao dia.
- Entrega Contínua (CD): releases frequentes e confiáveis.
- Feedback contínuo: monitoramento e métricas em tempo real.


# OCI DevOps Service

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




