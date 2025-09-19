# Managing Worker Node Capacity Types

No Container Engine for Kubernetes (OKE), o tipo de capacidade escolhido para os worker nodes impacta diretamente a disponibilidade dos workloads e os custos de execução. Existem três opções principais:

### Tipos de Capacidade

- On-Demand Capacity (Sob Demanda):
   - Opção padrão.
   - Pagamento pelo uso por segundo.
   - Não há garantia de capacidade em cargas de trabalho muito grandes.

- Reserved Capacity (Reservada):
   - Reserva de capacidade antecipada para garantir disponibilidade.
   - Ideal para eventos críticos ou picos de demanda.
   - A reserva considera tipo de instância, availability domain e fault domain.
   - Instâncias lançadas contra a reserva devolvem a capacidade ao serem encerradas.
   - Possibilidade de múltiplas availability domains em um node pool utilizando reservas diferentes.
   - Alterações em propriedades de worker nodes afetam apenas novos nós criados.

- Preemptible Capacity (Preemptível):
   - Opção mais econômica, voltada para workloads transientes ou tolerantes a falhas.
   - Instâncias funcionam como as regulares, mas podem ser encerradas a qualquer momento quando a capacidade for necessária em outro lugar.
   - OKE trata da remoção segura dos pods e tenta substituir os nós preemptíveis automaticamente.
   - Instâncias recebem labels e taints automáticos:
   - oci.oraclecloud.com/oke-is-preemptible=true → controle sobre agendamento de pods.
   - Pode-se configurar se o boot volume deve ou não ser permanentemente deletado após o término.
   - Limitações e compatibilidades precisam ser consideradas.

### Políticas IAM Necessárias

Para usar capacity reservations, é preciso configurar permissões:

- Permitir que grupos de usuários utilizem reservas:
   - allow group <nome_grupo> to use compute-capacity-reservations in <compartment/tenancy>

- Permitir que o serviço OKE use reservas de capacidade:
   - allow service OKE to use compute-capacity-reservations in tenancy
   - Esta política deve estar configurada no nível raiz (root).

### Resumo

A escolha do tipo de capacidade dos worker nodes no OKE é estratégica para equilibrar custo e disponibilidade:

- Sob demanda → flexibilidade.
- Reservada → garantia de capacidade.
- Preemptível → economia para workloads tolerantes a falhas.

# Using Custom Cloud-init Initialization Scripts to Set Up Managed Nodes

# Kubernetes Metrics Server Overview

# Kubernetes Horizontal POD autoscaler

# Kubernetes Vertical Pod autoscaler

# Upgrading Cluster to Newer Kubernetes Versions

# Configuring DNS Server for Kubernetes Clusters