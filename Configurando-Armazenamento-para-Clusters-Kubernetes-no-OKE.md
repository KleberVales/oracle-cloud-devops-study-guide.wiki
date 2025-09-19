# Configurando Armazenamento para Clusters Kubernetes 

### 🌐 Visão Geral

No Kubernetes, os contêineres utilizam por padrão o sistema de arquivos raiz. Porém, esse espaço é efêmero: quando o contêiner é deletado ou recriado, todos os dados são perdidos.

Para resolver isso, utilizamos o conceito de volumes persistentes (Persistent Volumes – PVs), que garantem que as informações armazenadas sobrevivam à vida útil dos contêineres.

### 🛡️ Volumes Persistentes (PV)

- Representam um espaço de armazenamento estável e durável, independente da existência de um pod ou contêiner.
- Mantêm os dados acessíveis mesmo que os pods sejam destruídos ou recriados.

### 📥 Persistent Volume Claim (PVC)

- É a forma como os usuários ou aplicações solicitam armazenamento dentro do cluster.
- Funciona como um "pedido de espaço", que o Kubernetes atende vinculando o PVC a um PV disponível.
- Abstrai a complexidade do armazenamento, facilitando o consumo pelos desenvolvedores.

### 🧩 Storage Classes

- Permitem a criação dinâmica de volumes persistentes.
- Cada storage class define um "perfil de provisionamento" (ex.: tipo de disco, desempenho, replicação).
- Automatizam o processo, dispensando configuração manual de volumes.

### ☁️ Opções de Armazenamento no OCI

No Oracle Cloud Infrastructure (OCI), temos duas opções principais para configurar volumes persistentes em clusters Kubernetes (OKE):

1. OCI Block Volume Service
   - Oferece volumes em bloco que podem ser anexados aos pods.
   - Ideal para cenários que exigem alto desempenho e armazenamento de baixo nível.

2. OCI File Storage Service (FSS)
   - Fornece sistemas de arquivos totalmente gerenciados, acessíveis por múltiplos pods.
   - Indicado para workloads compartilhados e que necessitam de acesso simultâneo.

### 🔄 Fluxo de Provisionamento

- Criar um PVC dentro do cluster Kubernetes.
- O Kubernetes busca um PV compatível ou cria dinamicamente com base na storage class configurada.
- O PVC é vinculado ao PV, garantindo que os pods possam acessar o armazenamento persistente.
- O OCI fornece os recursos de bloco ou arquivo conforme especificado.

# Provisionamento de PVCs no Serviço de Volume em Bloco

### 🔎 Visão Geral

O OCI Block Volume Service fornece armazenamento durável e de alto desempenho, que pode ser consumido pelos pods através de PersistentVolumeClaims (PVCs).

Esse processo garante que os workloads do Kubernetes tenham volumes persistentes conectados de forma eficiente e segura.

### 🔌 Conectividade e Plugins

Para integrar o Block Volume Service ao Kubernetes, existem dois plugins disponíveis:

- CSI Volume Plugin (recomendado)
   - Em constante desenvolvimento e evolução.
   - StorageClass padrão para clusters a partir da versão Kubernetes 1.24 (oci-bv).

- FlexVolume Plugin (legado)
   - StorageClass associado: oci.
   - Mantido por compatibilidade, mas não recomendado para novos clusters.

### 🔐 Políticas e Permissões

Quando o cluster está em um compartimento diferente dos nós de trabalho, é necessário configurar permissões adicionais:

- Conceder permissão para que o tipo cluster gerencie volumes.
- Conceder permissão para que o tipo cluster gerencie volume attachments (anexos de volume).

Essas políticas asseguram que os worker nodes consigam acessar os volumes do Block Volume Service.

### 📏 Tamanho e Expansão

- Mínimo de 50GB: qualquer solicitação abaixo desse valor é arredondada para 50GB.
- Expansão de PVCs: habilitada adicionando o campo allowVolumeExpansion: true na definição da StorageClass.
- Tags: podem ser definidas na criação do cluster para facilitar organização, agrupamento e anotações de metadados.

### 📝 Exemplo de Manifesto PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mynginxclaim
spec:
  storageClassName: oci-bv
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi
```

- apiVersion: versão da API Kubernetes (v1).
- kind: tipo de recurso, aqui PersistentVolumeClaim.
- metadata: informações do PVC (ex.: nome).
- spec: estado desejado do PVC:
   - storageClassName: oci-bv (CSI).
   - accessModes: ReadWriteOnce → leitura/escrita por um único nó.
   - resources.requests.storage: capacidade solicitada (50Gi).

### ⚡ Comandos de Criação e Verificação

- Criar PVC:
```bash
kubectl create -f pvc.yaml
```

- Verificar status do PVC:
```bash
kubectl get pvc
```

### 🧩 Uso em Pods

Após criado, o PVC pode ser consumido em pods, por exemplo:

- Declarando o volume no pod.
- Associando o volume ao PVC (mynginxclaim).
- Montando-o em um caminho (mountPath) dentro do contêiner.

Esse mecanismo garante que o armazenamento seja provisionado sob demanda, evitando desperdício de recursos.


# Expandindo um Volume em Bloco
# Especificando o Desempenho do Volume em Bloco
# Especificando Tipos de Sistema de Arquivos para Volumes em Bloco
# Provisionamento de PVCs no Serviço de Armazenamento de Arquivos