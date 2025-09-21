# 1. Microservices Architecture: Overview

O que são Microservices

- Abordagem de desenvolvimento que divide uma aplicação em componentes independentes, comunicando-se por APIs.
- Cada serviço pode ser desenvolvido, testado e implantado de forma autônoma.
- Permite uso de linguagens diferentes dentro da mesma aplicação (ex.: Node.js, Python, Java).

Principais Características

- Loosely coupled (baixo acoplamento): mudanças em um serviço não impactam os outros.
- Escalabilidade: cada microserviço pode ser escalado individualmente.
- Resiliência: falhas em um serviço não derrubam toda a aplicação.
- Manutenibilidade: fácil de atualizar ou substituir apenas uma parte.

Arquitetura típica

- API Layer: ponto de entrada para requisições externas.
- Logic Layer: foco em tarefas de negócio específicas, podendo usar linguagens diferentes.
- Data Store Layer: cada microserviço pode ter seu próprio banco de dados.
- Containerização: serviços rodam em containers (geralmente gerenciados por Kubernetes).

Microservices vs Monolithic

- Monolítico: aplicação inteira como um único bloco, difícil de escalar, manter e resiliente a falhas.
- Microservices: independentes, flexíveis, escaláveis, com maior reutilização via APIs.

Comunicação entre Microservices

- Pode ser síncrona (HTTP, gRPC) ou assíncrona (mensageria como Kafka, RabbitMQ via AMQP).
- Pode ser para um receptor (command pattern) ou múltiplos receptores (event-driven).
- Protocolos binários como gRPC são eficientes para comunicação interna.

# 2. Design Methodology of Microservices

O Design Methodology of Microservices descreve os princípios, práticas e metodologias que guiam a criação de aplicações baseadas em microserviços, com foco em escalabilidade, resiliência e autonomia.

12-Factor App Methodology

Uma das metodologias mais usadas no design de microservices é a 12-Factor App, criada pela Heroku em 2011. Ela define 12 princípios que alinham diretamente com a filosofia de microservices:

1. Codebase – Cada microserviço deve ter seu próprio repositório de código, o que facilita CI/CD.
2. Dependencies – Dependências devem ser gerenciadas via package managers (Maven, Gradle, etc.) ou Dockerfile.
3. Configuration – Configurações devem ser externalizadas (ex.: variáveis de ambiente), e não hardcoded.
4. Backing Services – Serviços externos (DB, mensageria, cache) devem ser substituíveis apenas via configuração.
5. Build, Release, Run – Separar claramente as fases de build, release e execução.
6. Processes – Serviços devem ser stateless; quando necessário, usar Redis, Memcached etc. para estado.
7. Port Binding – Aplicações devem expor serviços via port binding, sem depender de servidores externos.
8. Concurrency – Escalar horizontalmente, adicionando instâncias de serviços.
9. Disposability – Serviços devem iniciar/parar rapidamente e tolerar falhas sem impacto global.
10. Dev/Prod Parity – Ambientes de desenvolvimento, staging e produção devem ser idênticos (ex.: containers).
11. Logs – Logs devem ser tratados como streams centralizados para monitoramento e observabilidade.
12. Admin Processes – Tarefas administrativas (ex.: limpeza de dados, A/B testing) devem ser separadas do app principal.

Benefícios do Design de Microservices

- Baixo acoplamento: componentes podem ser alterados ou substituídos de forma independente.
- Escalabilidade horizontal: permite adicionar instâncias de serviços sob demanda.
- Tolerância a falhas: falhas em um serviço não derrubam o sistema inteiro.
- Segurança e monitoramento simplificados: isolamento por serviço.
- Equipes autônomas: cada equipe pode ser responsável por um microserviço específico.

Desafios do Design de Microservices

- Complexidade arquitetural: dezenas ou centenas de serviços precisam se comunicar.
- Custos maiores: infraestrutura robusta é necessária (containers, orquestração, monitoramento).
- Depuração difícil: logs distribuídos tornam a análise de erros mais complexa.
- Testes globais complicados: integração de múltiplos serviços é desafiadora.
- Requer maturidade organizacional: cultura ágil e DevOps são pré-requisitos importantes.

Conclusão

O design de microservices, baseado em metodologias como a 12-Factor App, é altamente vantajoso para empresas com sistemas complexos ou que exigem grande escalabilidade. Entretanto, a adoção exige planejamento, investimento em infraestrutura e equipes maduras em DevOps e cultura ágil.


# 3. Introduction to Containerization

Containerização é uma forma moderna de virtualização que permite executar aplicações em ambientes isolados chamados containers, todos compartilhando o mesmo sistema operacional subjacente. O coração dessa tecnologia é o container engine, que atua como ambiente de execução, gerenciando a criação, implantação e execução dos containers.

Um container pode ser comparado a uma mala digital que carrega tudo o que uma aplicação precisa para rodar: binários, bibliotecas, arquivos de configuração e dependências. Essa encapsulação garante que a aplicação seja portável e independente do ambiente, podendo rodar da mesma forma em bare metal, máquinas virtuais ou plataformas em nuvem.

Containerização vs. Virtualização

- Virtualização tradicional: cada máquina virtual (VM) contém um sistema operacional completo, o que gera maior consumo de recursos. É como ter várias casas independentes em um mesmo terreno, cada uma com sua própria estrutura.

- Containerização: todos os containers compartilham o mesmo kernel do sistema operacional, mas possuem seus próprios espaços isolados. É como um prédio onde cada andar representa um container: separados, mas ainda usando a mesma infraestrutura. Isso torna os containers mais leves, rápidos e eficientes.

Benefícios da Containerização

- Portabilidade: containers executam de forma uniforme em qualquer ambiente.
- Agilidade: aplicações iniciam rapidamente e podem ser movidas com facilidade.
- Eficiência: compartilhamento do kernel do SO e reutilização de camadas otimizam o uso de recursos.
- Isolamento de falhas: problemas em um container não afetam os demais.
- Gerenciamento simplificado: ferramentas de orquestração como Kubernetes (OKE na Oracle Cloud) automatizam tarefas como deploy, escalabilidade e monitoramento.
- Segurança: isolamento e permissões bem definidas reduzem riscos de ataques.

# 4. Docker Component 

O Docker é uma plataforma essencial para a containerização, composta por vários componentes que trabalham em conjunto para gerenciar imagens, containers, redes e volumes. Entender essa arquitetura é fundamental para usar Docker de forma eficiente.

Principais Componentes do Docker

- Docker Client
É a interface pela qual desenvolvedores ou profissionais de DevOps interagem com o Docker. O cliente envia comandos (como docker run, docker ps, docker stop) ao Docker Daemon. Essa comunicação acontece via REST APIs, podendo ser local ou remota.

- Docker Daemon (dockerd)
É um processo em segundo plano que gerencia imagens, containers, volumes e redes. Ele escuta as requisições do cliente e executa as ações solicitadas. O Daemon pode se comunicar com múltiplos clientes ao mesmo tempo.

- Docker Registry
Serviço responsável por armazenar e distribuir imagens.
   - Públicos: Docker Hub, Docker Cloud.
   - Privados: podem ser criados e hospedados, por exemplo, no Oracle Cloud Infrastructure Registry (OCIR).
Dentro do registro, existem repositórios, que guardam uma ou mais versões de uma mesma imagem.

Containers vs. Virtual Machines

- Máquinas Virtuais (VMs)
  - Cada VM roda um sistema operacional completo (guest OS).
  - São mais pesadas (vários GBs).
  - Levam minutos para iniciar.
  - Garantem forte isolamento e segurança.
  - Indicadas quando é necessário rodar aplicações que exigem sistemas operacionais distintos.

- Containers
  - Compartilham o kernel do sistema operacional do host.
  - São extremamente leves (alguns MBs).
  - Iniciam em segundos.
  - Permitem rodar muito mais aplicações em um único servidor.
  - Favorecem portabilidade, velocidade e custo reduzido.

Em resumo, containers oferecem uma solução mais ágil e eficiente que VMs em cenários de desenvolvimento e produção modernos.

- Comandos Essenciais do Docker
- docker run <image> → Cria e executa um container.
- docker start <id|name> → Inicia um container parado.
- docker stop <id|name> → Para um container em execução.
- docker restart <id|name> → Reinicia um container.
- docker ps → Lista containers em execução.
- docker ps -a → Lista todos os containers (ativos e parados).
- docker logs <id|name> → Mostra os logs de um container.
- docker inspect <id|name> → Exibe detalhes do container.
- docker rm <id|name> → Remove um container.

Conclusão

O Docker combina cliente, daemon e registries para simplificar o ciclo de vida dos containers. Ele supera as limitações das máquinas virtuais tradicionais, oferecendo uma solução leve, rápida e altamente portátil, essencial para ambientes baseados em microservices e DevOps.



# 5. Demo: Docker Basic Commands
# 6. Working with Docker Images
# 7. Demo: Working with Docker Images and Repository
# 8. Introduction to Oracle Cloud Infrastructure Registry OCIR

What is OCIR?


Oracle Cloud Infrastructure Registry (OCIR) is a fully managed container registry provided by Oracle.
It allows developers to store, manage, and share container images in a secure and scalable environment.
OCIR supports both private and public registries and is fully compliant with Open Container Initiative (OCI) standards, ensuring compatibility with Docker and Kubernetes ecosystems.

Key Features and Benefits

- Scalable and Highly Available: Built on OCI’s resilient infrastructure.
- Private and Public Access: Control image visibility as needed.
- Multi-architecture Support: Handles manifest lists for different platforms (ARM, AMD64).
- Helm Chart Support: Store and manage Helm charts alongside images.
- Integration with OKE: Seamless use with Oracle Kubernetes Engine.
- Secure Access: Supports service gateway for private communication within OCI VCNs.
- IAM Integration: Authentication through OCI Identity for controlled access.
- Regional Availability: Pull and push images from the same region for low latency.
- Repository Quotas: Up to 500 repositories per region, 500GB total storage, and 100,000 images per repository.
- Anywhere Access: Work with container CLI locally, on-premises, or from the cloud.

Core Concepts

- Image: A read-only template with instructions for creating a container, including application code and dependencies.
- Repository: A named collection of related images, often representing different versions of the same application.
- Tag: A label identifying a specific version of an image (e.g., v1.0, latest).
- Region Key: Identifies the OCI region where the registry is hosted (e.g., iad.ocir.io).
- Tenancy Namespace: A unique string assigned to each OCI tenancy, used in registry paths.
- Registry Identifier: Combination of region key and tenancy namespace (e.g., iad.ocir.io/namespace).
- Image Path: Full path to a specific image, including repository name and tag (e.g., iad.ocir.io/namespace/myapp:latest).

### Example

Suppose you have a repository named project01/acme-web-app in the Ashburn region (iad), with tenancy namespace abc123xyz.

The fully qualified image path would be:

```bash
iad.ocir.io/abc123xyz/project01/acme-web-app:4.6.3
```



# 9. managing OCIR
# 10. Demo: Managing OCIR
# 11. OCIR Images Concepts
# 12. Demo: Managing OCIR (Create Repo) parte 1
# 13. Demo: Managing OCIR (Push Images) parte 2
# 14. Demo: Managing OCIR (pull Images) parte 3
# 15. Demo: Managing OCIR (Image Management tasks) parte 4
# 16. Introduction to container instance
# 17. Features and Use Cases of Container Instances
# 18. Working with Container Instance - I
# 19. Working with Container Instance - II
# 20. Demo: Deploying a fully functional wordPress site using Container Instances - part 1
# 21. Demo: Deploying a fully functional wordPress site using Container Instances - part 2
# 22. Demo: Deploying a fully functional wordPress site using Container Instances - part 3
# 23. Demo: Working with Container Instances


