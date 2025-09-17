# Self-managed node overview and prerequisite

No Oracle Kubernetes Engine (OKE), um nó autogerenciado é, essencialmente, um worker node que você cria e hospeda manualmente em uma instância de compute ou em um instance pool dentro do serviço de OCI Compute.

Diferente dos nós gerenciados (managed nodes) ou nós virtuais (virtual nodes), os nós autogerenciados não são agrupados automaticamente em node pools. Por isso, também são conhecidos como BYON – Bring Your Own Nodes (traga seus próprios nós).
Caso seja necessário simplificar a administração de múltiplos nós autogerenciados, é possível usar o Compute Instance Pool para gerenciar esses nós em conjunto.

### ✅ Cenários de Uso

Os nós autogerenciados trazem benefícios para situações específicas, como:

- Workloads especializadas: permitem configurar instâncias de compute com shapes e combinações de imagens que não estão disponíveis em nós gerenciados ou virtuais.
   - Ex.: GPU shapes para workloads acelerados por hardware.
   - Ex.: CPUs de alta frequência para computação de alto desempenho.

- Controle total da configuração: oferecem liberdade para customizar cada instância conforme os requisitos do workload.
- Redes de cluster com alta performance: ideais para OCI Cluster Networks, que fornecem alta largura de banda e baixa latência com RDMA.
- Tarefas distribuídas complexas: usando instance pools, é possível criar uma infraestrutura eficiente para workloads distribuídos em larga escala.

### 🔑 Pré-requisitos

Antes de integrar um nó autogerenciado a um cluster OKE, é importante observar dois pontos principais:

1. Requisitos do Cluster:
   - O cluster deve ser do tipo Enhanced Cluster.
   - É necessário usar o Flannel CNI Plugin para pod networking (o VCN-Native não é suportado).
   - O control plane deve estar rodando Kubernetes v1.25 ou superior.
   - A diferença entre as versões do Kubernetes do control plane e dos worker nodes não pode ultrapassar duas versões menores (version skew).

2. Requisitos da Imagem:
   - Usar imagens Oracle Linux 7.x ou Oracle Linux 8.x.
   - A imagem deve ter data de lançamento igual ou posterior a 28/03/2023.
   - É necessário obter o OCID da imagem correta (ex.: OKE Worker Node Oracle Linux 7.x ou 8.x).
   - A versão do Kubernetes na imagem precisa estar alinhada à política de version skew do Kubernetes (compatibilidade não é verificada automaticamente pelo OKE).


