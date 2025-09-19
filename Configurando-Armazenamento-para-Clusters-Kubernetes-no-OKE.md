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

### 🔎 Visão Geral

No Container Engine for Kubernetes (OKE), é possível aumentar dinamicamente o tamanho de um volume em bloco utilizando o CSI Volume Plugin (blockvolume.csi.oraclecloud.com), sem gerar downtime para os pods que utilizam esse volume.

### ⚙️ Pré-requisitos e Suporte

- Kubernetes 1.19 ou superior.
- O StorageClass oci-bv (padrão do CSI plugin) já vem configurado com allowVolumeExpansion: true.
- Apenas expansão é permitida → não é possível reduzir (shrink) o tamanho de um volume.
- Boa prática: criar um backup antes de realizar a expansão.

### 📝 Configuração de StorageClass

Para habilitar expansão em uma StorageClass personalizada, é necessário incluir:

```yaml
allowVolumeExpansion: true
```

O oci-bv padrão já possui este campo configurado.

### 🔧 Processo de Expansão

1. Editar PVC:
   - No manifesto do PVC, dentro de resources.requests.storage, atualizar o valor para o novo tamanho.
   - Exemplo: de 100Gi → 200Gi.

2. Aplicar alterações:

```bash
kubectl apply -f pvc.yaml
```

3. Aguardar rescan:
   - O sistema operacional do worker node faz o rescan do disco (pode levar alguns minutos).
   - O novo tamanho se torna disponível automaticamente aos pods, sem necessidade de reinício.

4. Confirmar expansão:
```bash
kubectl get pvc <nome_pvc> -o yaml
```

### 📌 Pontos Importantes

- Expansão é dinâmica e sem downtime.
- Não é possível reduzir o tamanho de um volume (somente aumentar).
- Backups são recomendados antes da operação.
- A funcionalidade depende da versão do cluster (Kubernetes ≥ 1.19).



# Especificando o Desempenho do Volume em Bloco

### 🔎 Visão Geral

No OCI Block Volume Service, os volumes podem ser configurados com diferentes níveis de desempenho, definidos em Unidades de Desempenho por Volume (VPUs – Volume Performance Units). Essa configuração permite ajustar custo e performance de acordo com os requisitos de I/O (Input/Output) da aplicação.

### 🎯 Níveis de Desempenho

- 0 VPUs → Baixo custo (menor desempenho).
- 10 VPUs → Equilibrado (Balanced Performance, configuração padrão).
- 20 VPUs → Alto desempenho, indicado para workloads que exigem maior taxa de IOPS e baixa latência.

⚠️ Outros valores além de 0, 10 e 20 não são suportados.

### 📝 Configuração no StorageClass

A definição do desempenho é feita no StorageClass utilizado pelo CSI Volume Plugin (blockvolume.csi.oraclecloud.com).

Exemplo:
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: oci-high
provisioner: blockvolume.csi.oraclecloud.com
parameters:
  vpusPerGB: "20"
allowVolumeExpansion: true
```
Nesse caso, o oci-high define um volume com 20 VPUs (alto desempenho).

### 📦 Provisionando um PVC

Para criar um PersistentVolumeClaim (PVC) utilizando essa StorageClass:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: oci-pvc-high
spec:
  storageClassName: oci-high
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
```
- O PVC faz referência ao oci-high, garantindo que o volume criado será provisionado com 20 VPUs.
- Após a criação, esse PVC pode ser utilizado em pods ou outros objetos Kubernetes.

### ⚠️ Limitações

- O nível de desempenho não pode ser alterado após a criação do PVC.
    - Caso seja necessário mudar o desempenho, é preciso criar uma nova StorageClass com os VPUs desejados e então provisionar um novo PVC.
- Uma vez provisionado, o volume é atrelado ao desempenho definido no momento da criação.


# Especificando Tipos de Sistema de Arquivos para Volumes em Bloco

Os volumes em bloco no serviço Block Volume da OCI oferecem flexibilidade na escolha do sistema de arquivos, permitindo ajustar a configuração conforme o tipo de aplicação e workload.

### Tipos de Sistemas de Arquivos Disponíveis

- ext3
    - Inclui journaling embutido, oferecendo maior confiabilidade e disponibilidade.
    - Elimina a necessidade de verificações de consistência após falhas de energia ou desligamentos inesperados.
    - Indicado para aplicações com foco em um único thread de leitura e escrita e que lidam com arquivos pequenos.

- ext4 (padrão nos volumes em bloco)
   - Evolução do ext3, com recursos adicionais como:
       - Extents (alocação contígua de blocos físicos).
       - Pré-alocação para otimizar o uso do armazenamento.
       - Alocação atrasada para melhor desempenho.
       - Verificação de sistema de arquivos mais rápida.
       - Journaling mais robusto.
   - É o sistema de arquivos configurado por padrão e adequado para uma ampla variedade de workloads.
- XFS
   - Reconhecido pelo alto desempenho em journaling.
   - Suporte avançado para grandes arquivos e tamanhos de sistemas de arquivos.
   - Altamente escalável para múltiplos threads de I/O.
   - Indicado para aplicações que processam vários threads de leitura e escrita e arquivos grandes.

### Como especificar o tipo de sistema de arquivos

- Ao criar um Persistent Volume Claim (PVC) usando o CSI volume plugin (blockvolume.csi.oraclecloud.com), o usuário pode definir o tipo de sistema de arquivos no Storage Class.
- Utilize o parâmetro:
   ```bash
    csi.storage.k8s.io/fstype
   ```
   - ext3 para ext3.
   - xfs para XFS.
   - Se não especificado, o padrão será ext4.

### Fluxo de criação

1. Criar um Storage Class com o fstype definido (ex: oci-bv-ext3).
2. Criar o PVC referenciando esse Storage Class.
3. Criar um Pod que referencie o PVC para utilização do volume.

### Observação Importante

- Uma vez definido o sistema de arquivos para o volume associado a um PVC, não é possível alterá-lo posteriormente.
- Para mudar o tipo, é necessário criar um novo Storage Class e um novo PVC com a configuração desejada.


# Provisionamento de PVCs no Serviço de Armazenamento de Arquivos

O OCI File Storage Service (FSS) é um sistema de arquivos em rede durável, escalável, distribuído e de nível empresarial. A integração com clusters Kubernetes é feita por meio do CSI volume plugin, garantindo conexão robusta e eficiente.

### Cenários de Provisionamento

- Criação de um novo sistema de arquivos (dinâmico com CSI):
   - Definir e criar um Storage Class.
   - (Opcional) Especificar o OCID de um mount target existente.
   - Definir e criar um PVC baseado no Storage Class.
   - O CSI cria automaticamente um novo sistema de arquivos no File Storage Service, junto com o Persistent Volume (PV) correspondente.

- Conexão a um sistema de arquivos existente (manual):
   - Criar manualmente um File System e um Mount Target no File Storage Service.
   - Definir e criar um Persistent Volume (PV) referenciando esse sistema de arquivos.
   - Criar um PVC que se vincule ao PV.
   - O Container Engine for Kubernetes vincula automaticamente o PVC ao PV.

### Boas Práticas e Observações

- Recursos criados pelo CSI (como file systems e mount targets) recebem nomes iniciando com csi-fss- para fácil identificação.
- Não modificar manualmente recursos criados pelo CSI na console OCI, pois mudanças externas não são sincronizadas com o cluster.
- Ao deletar um PVC criado via CSI, o plugin remove automaticamente o sistema de arquivos, o PV e o mount target associados.
- **Versões mínimas do Kubernetes:**
   - Criação dinâmica de sistemas de arquivos: Kubernetes 1.22+.
   - Conexão a sistemas existentes: Kubernetes 1.18+.


