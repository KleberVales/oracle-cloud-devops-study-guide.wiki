# Gerenciando Tipos de Capacidade dos Worker Nodes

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

# Usando Scripts Personalizados de Inicialização Cloud-init para Configurar Manage Nodes

### 📌 Visão Geral

Cloud-init é o padrão da indústria para inicialização de instâncias em nuvem, amplamente suportado por provedores como a Oracle Cloud Infrastructure (OCI). Ele permite a provisionamento automatizado de sistemas, tanto em ambientes de nuvem privada quanto em instalações bare metal.

No contexto do Container Engine for Kubernetes (OKE), o cloud-init é essencial para configurar as instâncias de computação que hospedam os nós gerenciados. Cada instância recebe um script de inicialização padrão, executado na primeira inicialização, que contém a lógica crítica fornecida pelo OKE para garantir integração perfeita com o ambiente Kubernetes.

### ✏️ Personalização do Script de Inicialização

Você pode customizar o script padrão adicionando sua própria lógica antes ou depois da lógica fornecida pelo OKE. Essa personalização permite:

- Configurar políticas de SELinux para segurança e conformidade.
- Desassociar IPs públicos efêmeros e atribuir IPs públicos reservados.
- Configurar proxies corporativos ou personalizados.
- Instalar antivírus obrigatórios e outras ferramentas de segurança.

⚠️ Importante: Não modifique a lógica padrão do OKE, apenas adicione sua lógica complementar.

### 🧰 Métodos de Customização

Você pode aplicar scripts customizados ao:

- Criar um novo cluster
- Criar ou modificar node pools

E pode fazer isso via:

- Console
- CLI
- API

### 🔐 Exemplo: Configurando SELinux com Cloud-init

O SELinux é uma camada robusta de segurança para Linux, permitindo definir regras de acesso a recursos. Ele pode operar em:

- Permissive mode: registra eventos sem aplicar restrições.
- Enforcing mode: bloqueia ações que violam a política.

Por padrão, os nós gerenciados usam o modo permissivo. Para ativar o modo enforcing, você pode incluir linhas específicas abaixo do script padrão no cloud-init, garantindo que o SELinux aplique as regras de segurança definidas.

### ✅ Benefícios

- Segurança reforçada com SELinux e antivírus
- Controle de rede via proxies e IPs reservados
- Flexibilidade total na configuração de nós gerenciados
- Conformidade corporativa com políticas específicas

# Visão Geral do Metrics Server do Kubernetes

### 🧠 O que é o Metrics Server?

O Kubernetes Metrics Server é o componente responsável por agregar dados de uso de recursos (CPU, memória) de cada nó de trabalho por meio do kubelet. Esses dados são expostos via a Kubernetes Metrics API, permitindo que outros componentes do cluster tomem decisões baseadas em métricas em tempo real.

### 🔗 Integração com Add-ons de Autoscaling

O Metrics Server é essencial para o funcionamento de mecanismos de escalabilidade automática:

- Horizontal Pod Autoscaler (HPA)
Ajusta dinamicamente o número de pods em um deployment com base no uso de recursos, garantindo eficiência e desempenho.

- Vertical Pod Autoscaler (VPA)
Otimiza os valores de requests e limits de CPU/memória dos containers, com base nas métricas coletadas, melhorando a alocação de recursos.

### ⚙️ Características principais

- Versatilidade: Compatível com node pools gerenciados e node pools virtuais, oferecendo flexibilidade na arquitetura do cluster.
- Foco em autoscaling:
   - Projetado especificamente para escalabilidade automática.
   - Não recomendado como fonte primária para soluções de monitoramento ou exportação de métricas para ferramentas externas.

### ✅ Conclusão

O Metrics Server é um componente crítico para ambientes Kubernetes modernos, especialmente em clusters Oracle Cloud Infrastructure (OCI), onde a escalabilidade e o uso eficiente de recursos são essenciais. Embora não substitua ferramentas de observabilidade como Prometheus, ele é indispensável para habilitar HPA e VPA com dados confiáveis.

# Autoscaler Horizontal de Pods no Kubernetes

### 📌 Visão Geral

O Horizontal Pod Autoscaler (HPA) é uma ferramenta poderosa do Kubernetes que permite escalar automaticamente o número de pods em um cluster com base em métricas de uso de recursos. Ele é essencial para garantir que aplicações se ajustem dinamicamente à demanda, mantendo desempenho e eficiência.

### 📊 Fonte de Métricas

Para funcionar corretamente, o HPA depende de uma fonte de métricas, como o Kubernetes Metrics Server, que coleta dados de uso de CPU, memória e outros recursos diretamente dos nós de trabalho.

### ⚙️ Recursos e Funcionalidades

- Escalabilidade dinâmica de:
   - Deployments
   - ReplicaSets
   - ReplicationControllers
   - StatefulSets

- Baseado em métricas como:
   - Utilização de CPU
   - Utilização de memória
   - Custom metrics (via extensões da API de métricas)

- Configuração de metas:
   - Você pode definir percentuais alvo de uso de recursos para orientar o comportamento de escalonamento.

### 🧩 Flexibilidade

- Compatível com:
   - Node pools gerenciados
   - Node pools virtuais

- Escalonamento manual também é possível:
   - Atualizando arquivos de manifesto diretamente
   - Sem depender do HPA

### ⚠️ Considerações

- O HPA é focado em automação de escalabilidade, mas não substitui ferramentas de monitoramento.
- Para observabilidade completa, recomenda-se usar soluções como Prometheus e Grafana em conjunto.

### ✅ Conclusão

O Horizontal Pod Autoscaler é uma solução versátil e eficiente para escalar aplicações Kubernetes de forma inteligente e automatizada. Ele se integra perfeitamente ao Container Engine for Kubernetes (OKE), oferecendo controle refinado sobre o uso de recursos e a resiliência das aplicações.

# Autoscaler Vertical de Pods no Kubernetes

### 📌 Visão Geral

O Vertical Pod Autoscaler automatiza o ajuste de requests e limits de CPU e memória dos containers em pods de um Deployment, StatefulSet ou ReplicaSet. Seu objetivo é garantir que cada pod disponha exatamente da quantidade de recursos necessária, nem mais, nem menos.

### 🔍 Componentes Principais

- Recommender\
Monitora o consumo atual e histórico de recursos, gerando valores recomendados de requests de CPU e memória.

- Updater\
Identifica pods cujos recursos estão desalinhados com as recomendações, deleta esses pods e recria-os com os novos valores de requests.

- Admission\
Plugin Intercepta a criação de novos pods por controladores e insere automaticamente os valores de requests corretos antes que eles sejam agendados.

### ⚙️ Como Funciona

- Analisa o uso real de CPU e memória dos containers.
- Scale down: reduz requests de pods que solicitam recursos em excesso.
- Scale up: aumenta requests de pods que estão subdimensionados.
- Mantém a proporção definida entre requests e limits, respeitando as configurações iniciais do container.

### 🛠️ Configuração

Para habilitar o VPA, é necessário:

1. Instalar uma fonte de métricas no cluster (por exemplo, Kubernetes Metrics Server).
2. Aplicar um VerticalPodAutoscaler Custom Resource Definition (CRD), especificando:
   - Os pods-alvo (por label selector).
   - As políticas de atualização (quando e como aplicar as recomendações).
3. Ajustar parâmetros opcionais, como modo de operação (Off, Auto, Initial) e intervalos de atualização.

### 🎯 Benefícios

- Otimização de recursos: evita sub ou superaprovisionamento.
- Eficiência de custos: reduz necessidade de over-provisioning de nó.
- Manutenção automática: sem intervenção manual para reenfileirar pods.
- Melhor desempenho: containers com recursos adequados têm menor latência e mais estabilidade.

# Atualizando o Cluster para Versões Mais Recentes do Kubernetes

### 🧠 Visão Geral

Ao criar um cluster no Container Engine for Kubernetes (OKE), você escolhe a versão do Kubernetes tanto para os nós de control plane quanto para os nós de trabalho. Cada node pool pode operar em uma versão própria, e dentro de um mesmo pool os nós também podem ter versões diferentes, respeitando as regras de compatibilidade.

### 🔢 Formato de Versionamento

O Kubernetes adota o formato de versão x.y.z:

- x: major release (quebra de compatibilidade)
- y: minor release (novos recursos e melhorias)
- z: patch release (correções de bugs)

Exemplo: 1.27.2 indica major 1, minor 27 e patch 2.

### ⚖️ Política de Skew de Versão

O Kubernetes permite que os nós de trabalho estejam atrasados em relação ao control plane, desde que não ultrapassem o limite máximo de diferença:

- Até duas versões menores de defasagem para releases anteriores ao 1.28
- Até três versões menores de defasagem a partir do 1.28 

Se a diferença for maior ou se o nó de trabalho estiver em versão superior ao control plane, a comunicação torna-se incompatível.

### 🔄 Atualizando os Nós de Control Plane

1. Inicie o processo de upgrade pelo OKE, selecionando a nova versão de Kubernetes.
2. O serviço aplica a atualização de forma orquestrada e automática em todos os control plane nodes.
3. Graças à alta disponibilidade, não há downtime perceptível nas aplicações durante o upgrade.

### 🛠️ Atualizando os Nós de Trabalho

Após o sucesso do control plane, você pode:

- Criar novos node pools já na versão atualizada.
- Atualizar pools existentes, desde que a versão ainda siga a política de skew.
- Manter pools legados até que atinjam compatibilidade, sem impactar o cluster.

### ✅ Resumo e Boas Práticas

- Planeje upgrades respeitando a política de skew para evitar incompatibilidades.
- Priorize sempre o upgrade do control plane antes dos nós de trabalho.
- Aproveite a capacidade de múltiplos node pools para migrar workloads gradualmente.
- Valide o funcionamento das aplicações e ajuste limites de recursos depois de cada upgrade.

# Configurando o Servidor DNS para Clusters Kubernetes

### 🌐 Visão Geral

Todo cluster Kubernetes inclui um servidor DNS embutido para resolução de nomes. Até a versão 1.14, o padrão era o kube-dns; a partir da 1.14 o CoreDNS passa a ser o DNS padrão em clusters criados pelo Container Engine for Kubernetes (OKE). Em clusters básicos, personalizações do CoreDNS podem ser removidas durante atualizações internas, enquanto em clusters aprimorados elas persistem.

### ⚙️ CoreDNS no Cluster

O CoreDNS roda como um Deployment com réplicas (por padrão 3), no namespace kube-system. Ele depende de um Service para expor as consultas DNS ao cluster, de acesso ao API Server e de um ConfigMap contendo o Corefile, que define o comportamento do servidor DNS.

### 📝 Personalizando o CoreDNS

1. Crie um arquivo YAML com um ConfigMap:
   - apiVersion: v1
   - kind: ConfigMap
   - metadata:
      - name: coredns-custom
      - namespace: kube-system
   - data:
      - <domínio>.server: bloco de configurações personalizado (arquivo deve ter extensão .server)

2. No bloco de configuração, use diretivas do CoreDNS. Por exemplo, para encaminhar consultas de example.com:

```yaml
example.com.server: |
  example.com:53 {
    forward . 1.1.1.1
  }
```

### 🚀 Aplicando e Validando

- Aplique o ConfigMap:

```bash
kubectl apply -f coredns-custom.yaml

```

- Verifique se o ConfigMap está correto:

```bash
kubectl get configmap coredns-custom -n kube-system -o yaml

```

- Forçe o reload do CoreDNS deletando os pods:

```bash
kubectl delete pod -n kube-system -l k8s-app=kube-dns

```

### 🌍 External DNS

O External DNS é um add-on que automatiza a criação e atualização de registros DNS em provedores externos (por exemplo, OCI DNS). Ele não é um servidor DNS, mas uma ferramenta de configuração. Para expor serviços, basta adicionar a annotation:

```yaml
metadata:
  annotations:
    external-dns.alpha.kubernetes.io/hostname: meuapp.exemplo.com

```


