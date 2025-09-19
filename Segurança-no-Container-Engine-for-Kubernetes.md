# Adding a Service Account Authentication Token to a Kubeconfig File

### Visão Geral

Quando você configura o kubeconfig de um cluster, por padrão ele usa um comando da OCI CLI que gera um token de acesso curto e específico para usuários. Ferramentas de CI/CD e outros processos automatizados exigem tokens de longa duração e não atrelados a um usuário. A solução é criar um Service Account no Kubernetes, atribuir a ela permissões de administração de cluster e adicionar o token desse Service Account como um usuário no kubeconfig.

### Passo a Passo

1. Criar o Service Account e o ClusterRoleBinding

- Crie um Service Account no namespace desejado:
```bash
kubectl create serviceaccount my-ci-sa -n default
```

- Vincule esse Service Account a um ClusterRoleBinding com permissões de administrador de cluster:
```bash
kubectl create clusterrolebinding my-ci-sa-binding \
  --clusterrole=cluster-admin \
  --serviceaccount=default:my-ci-sa
```

2. Obter o Token do Service Account

- Liste os Secrets no namespace para identificar o secret gerado:
```bash
kubectl get secret -n default
```
- Extraia o token (substitua <secret-name> pelo nome do Secret relacionado ao Service Account):
```bash
TOKEN=$(kubectl get secret <secret-name> -n default \
  -o jsonpath="{.data.token}" | base64 --decode)
```

3. Adicionar o Token ao Kubeconfig

- Defina as credenciais de usuário no kubeconfig usando o token extraído:
```bash

kubectl config set-credentials ci-user \
  --token="$TOKEN"

```

- Atualize ou crie um contexto que use esse novo usuário:
```bash

kubectl config set-context ci-context \
  --cluster=<nome-do-cluster> \
  --user=ci-user \
  --namespace=default

```

- Ative o contexto:
```bash

kubectl config use-context ci-context

```

### Conclusão

Agora seu kubeconfig inclui um usuário baseado em Service Account, com token de longa duração e permissões de administrador de cluster. Ferramentas de CI/CD podem usar esse contexto para acessar o Kubernetes sem depender de tokens curtos de usuários humanos.

# Access Control in Container Engine for Kubernetes

# Managing Secrets for Kubernetes Cluester

# OKE: Image Security

# Enforcing the Use of Signed Images from OCIR

# Encrypting Data At Rest and Data in Transit with the Block Volume Service

# Encrypting Data At Rest and Data in Transit with the File Storage Service