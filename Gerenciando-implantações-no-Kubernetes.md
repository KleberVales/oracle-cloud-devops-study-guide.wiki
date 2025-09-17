# Fazendo pull de imagens do registry durante a implantação

Durante a implantação de uma aplicação em um cluster Kubernetes, é comum que imagens de contêiner precisem ser baixadas (pulled) de um container registry.
No OKE (Oracle Kubernetes Engine), essas imagens geralmente vêm do Oracle Cloud Infrastructure Registry (OCIR).

Para que esse processo funcione corretamente, dois passos principais devem ser seguidos:

### 🔑 Passo 1: Criar um Docker Registry Secret

- Use o comando kubectl create secret para criar um segredo com as credenciais da OCI.
- Esse segredo armazenará os dados de autenticação necessários para acessar o OCIR.

Exemplo simplificado do comando:
```bash
kubectl create secret docker-registry ocirsecret \
  --docker-server=phx.ocir.io \
  --docker-username='<tenancy-namespace>/<oci-username>' \
  --docker-password='<oci-auth-token>' \
  --docker-email='<email>'
```

📌 Onde:

- phx.ocir.io → nome do servidor do OCIR (aqui, phx é a região Phoenix).
- tenancy-namespace → namespace de Object Storage do seu tenancy (pode ser um código aleatório ou o nome do tenancy em minúsculas em contas antigas).
- oci-username → usuário OCI usado para autenticação.
- oci-auth-token → token de autenticação gerado no console da OCI. (Atenção: se houver caracteres especiais, coloque entre aspas simples ' ').
- email → endereço de e-mail associado à conta.

### 🔑 Passo 2: Configurar o Manifesto da Aplicação

No arquivo de manifesto da aplicação (geralmente deployment.yaml ou o podspec), é necessário:

1. Definir a imagem no container:
   - Especificar o nome e o local do repositório da imagem no OCIR.
   - Adicionar parâmetros como imagePullPolicy e ports.

Exemplo:
```yaml
containers:
  - name: minha-aplicacao
    image: phx.ocir.io/<tenancy-namespace>/meu-repositorio/minha-imagem:latest
    imagePullPolicy: IfNotPresent
    ports:
      - containerPort: 8080
```

2. Referenciar o segredo criado para autenticação:
```yaml
imagePullSecrets:
  - name: ocirsecret
```

Assim, o Kubernetes saberá qual segredo usar para autenticar no OCIR e puxar a imagem corretamente.

# Rótulos suportados para diferentes casos de uso - I
# Operador de Serviços OCI para Kubernetes
# Gerenciando Ingress Controllers
# Executando aplicações em nós baseados em ARM
# Executando aplicações em nós com GPU