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