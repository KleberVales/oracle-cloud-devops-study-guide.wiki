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
# 4. Docker Component 
# 5. Demo: Docker Basic Commands
# 6. Working with Docker Images
# 7. Demo: Working with Docker Images and Repository
# 8. Introduction to Oracle Cloud Infrastructure Registry OCIR
# 9. managing OCIR
# 10. Demo: Managing OCIR
# 11. OCIR Images Concepts
# 12. Demo: Managing OCIR (Create Repo) parte 1
# 13. Demo: Managing OCIR (Push Images) parte 2
# 14. Demo: Managing OCIR (pull Images) parte 3
# 15. Demo: Managing OCIR (Image Management tasks) parte 4