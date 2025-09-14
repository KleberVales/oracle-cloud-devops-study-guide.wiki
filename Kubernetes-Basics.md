# 1.  module overview
# 2.  Introduction to Kubernetes

Kubernetes (também chamado de K8s) é uma plataforma open-source para gerenciar workloads e serviços containerizados, oferecendo configuração declarativa e automação.

Ele resolve os principais desafios encontrados ao rodar microservices em ambientes distribuídos, como:

- Containers falhando ou travando.
- Agendamento de containers em máquinas específicas.
- Dificuldade em atualizar ou reverter aplicações containerizadas.
- Escalar containers para cima ou para baixo de acordo com a demanda.

🚩 O problema

- Desenvolvedores criam aplicações em containers (como fez Jamal).
- Funcionam bem em ambiente de teste, mas quando chegam à produção, a equipe de operações (Tricia) precisa lidar com centenas de containers.
- Gerenciar isso manualmente é inviável → necessidade de automação.

🎼 A solução: Kubernetes

Kubernetes atua como um maestro de orquestra:

- Define quantos containers de cada tipo devem rodar.
- Decide em quais servidores (nodes) eles devem ser executados.
- Monitora a saúde dos containers e substitui os que falham.
- Escala automaticamente conforme a carga.

🖥️ Arquitetura básica

- Master Node → Componente de controle, responsável por manter o “estado desejado” da aplicação.
- Worker Nodes → Máquinas que rodam os containers.
- Pods → A menor unidade no Kubernetes, composta por um ou mais containers que trabalham juntos.

⚙️ Exemplo prático

- Tricia define que quer rodar:
  - 3 containers do microservice A
  - 2 containers do microservice B
  - 2 containers do microservice C

➡ Kubernetes distribui automaticamente esses pods nos worker nodes disponíveis.\
➡ Se um nó falhar, novos pods são criados em nós saudáveis.

🌟 Benefícios principais do Kubernetes

- Self-healing → Se um container falhar, ele é recriado automaticamente.
- Escalabilidade automática → Ajusta recursos conforme a carga de trabalho.
- Zero downtime → Permite rodar atualizações e implantações contínuas sem indisponibilidade.
- Eficiência de recursos → Usa de forma otimizada a infraestrutura de nuvem.
- Automação simplificada → Operações complexas podem ser feitas com alguns comandos.



# 3.  Overview fo Kubernete Architecture and it´s main components
# 4.  Components of Kubernetes Architecture and its features
# 5.  Demo: Kubernetes Basic Commands - I
# 6.  Demo: Kubernetes Basic Commands - II
# 7.  Demo: Kubernetes Basic Commands - III
# 8.  Demo: Kubernetes Basic Commands - IV
# 9.  Demo: Kubernetes Basic Commands - V
# 10. Demo: Kubernetes Basic Commands - VI
# 11. Demo: Kubernetes Basic Commands - VII
# 12. Demo: Kubernetes Basic Commands - VIII
# 13. Demo: Kubernetes Basic Commands - IX
# 14. Demo: Kubernetes Basic Commands - X
# 15. Demo: Kubernetes Basic Commands - XI