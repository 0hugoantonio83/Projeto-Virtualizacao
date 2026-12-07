# Deploy de Aplicação em Kubernetes (Kind)

## 1. Integrantes da Equipe

* **Hugo Antônio**

## 2. Objetivo do Projeto

Realizar o deploy completo e automatizado de uma aplicação web de três camadas (**React** no frontend, **Flask** no backend e **PostgreSQL** no banco de dados) em um cluster local **Kubernetes (Kind)**, aplicando boas práticas de orquestração de containers:

* **Isolamento lógico** entre camada de aplicação e camada de dados por meio de *Namespaces* distintos (`app` e `database`);

* **Alta disponibilidade** com 3 réplicas para o frontend e 3 réplicas para o backend;

* **Gerenciamento de configuração e segurança** utilizando `ConfigMap` para parâmetros não sensíveis e `Secret` para credenciais de acesso ao banco;

* **Persistência de dados** no PostgreSQL utilizando `StatefulSet` e `PersistentVolumeClaim` (PVC);

* **Roteamento externo** unificado via **NGINX IngressController** respondendo pelo domínio simulado `http://hugoantonio.local`;

* **Auto-recuperação e disponibilidade** com `readinessProbe` e `livenessProbe` configuradas em todos os workloads.

## 3. Arquitetura da Solução

A infraestrutura foi dividida em dois namespaces principais dentro do cluster Kind:

1. **Namespace `database`:**

   * **`PersistentVolumeClaim` (`postgres-pvc`):** Reserva `1Gi` de armazenamento persistente para evitar perda de dados ao reiniciar pods ou o cluster.

   * **`Secret` (`postgres-secret`):** Armazena `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`.

   * **`StatefulSet` (`postgres`):** Executa a imagem oficial `postgres:15` montando o volume persistente em `/var/lib/postgresql/data` com sondas `pg_isready`.

   * **`Service` (`postgres-service` - `ClusterIP`):** Expõe o banco internamente na porta `5432`.

2. **Namespace `app`:**

   * **`ConfigMap` (`backend-config`):** Define `DB_HOST` (`postgres-service.database.svc.cluster.local`), `DB_PORT` (`5432`), `DB_NAME` (`mensagensdb`), `API_HOST` (`0.0.0.0`) e `API_PORT` (`5000`).

   * **`Secret` (`backend-db-secret`):** Fornece `DB_USER` e `DB_PASSWORD` para a API Flask autenticar no PostgreSQL.

   * **`Deployment` (`backend`):** Executa **3 réplicas** da imagem pública `0hugoantonio83/back-virtualizacao:latest` com *probes* HTTP apontando para `/api/health`.

   * **`Service` (`backend-service` - `ClusterIP`):** Balanceia o tráfego interno para os pods do backend na porta `5000`.

   * **`Deployment` (`frontend`):** Executa **3 réplicas** da imagem pública `0hugoantonio83/front-virtualizacao:latest` (compilada com `VITE_API_URL=http://hugoantonio.local`).

   * **`Service` (`frontend-service` - `ClusterIP`):** Balanceia o tráfego interno para os pods Nginx do frontend na porta `80`.

   * **`Ingress` (`app-ingress` - `IngressClass: nginx`):** Recebe requisições externas em `http://hugoantonio.local`, roteando `/api` para `backend-service:5000` e `/` para `frontend-service:80`.

### Estrutura do Repositório

```plaintext
Projeto-Virtualizacao/
├── README.md                        # Documentação e instruções de execução
├── frontend/
│   └── deployment.yaml              # Deployment (3 réplicas) + Service do React
├── backend/
│   ├── deployment.yaml              # Deployment (3 réplicas) + Service do Flask
│   └── configmap.yaml               # ConfigMap com variáveis de ambiente da API
├── database/
│   ├── statefulset.yaml             # StatefulSet + Service do PostgreSQL
│   ├── pvc.yaml                     # PersistentVolumeClaim (1Gi)
│   └── secret.yaml                  # Secrets com credenciais do banco e do backend
├── ingress/
│   └── ingress.yaml                 # Regras de roteamento HTTP (NGINX Ingress)
└── namespace.yaml                   # Definição dos namespaces 'app' e 'database'
```

## 4. Imagens Públicas no Docker Hub

As imagens utilizadas pelos manifestos estão hospedadas publicamente no Docker Hub:

* **Frontend:** [`0hugoantonio83/front-virtualizacao:latest`](https://hub.docker.com/r/0hugoantonio83/front-virtualizacao)

* **Backend:** [`0hugoantonio83/back-virtualizacao:latest`](https://hub.docker.com/r/0hugoantonio83/back-virtualizacao)

## 5. Passo a Passo para Execução

### Pré-requisitos

* **Docker** instalado e em execução

* **Kind** (`v0.20+`)

* **kubectl** instalado e configurado

* Porta **80** livre na máquina host

### Passo 1: Configurar a resolução de domínio local (`/etc/hosts`)

Como a imagem do frontend foi compilada apontando para `http://hugoantonio.local`, adicione o mapeamento do domínio local para `127.0.0.1` na máquina host:

```bash
echo "127.0.0.1 hugoantonio.local" | sudo tee -a /etc/hosts
```

### Passo 2: Criar o cluster Kind com suporte a Ingress

Crie um arquivo temporário `kind-config.yaml` (fora da pasta do repositório) mapeando a porta `80` do host para o nó do cluster:

```bash
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
EOF

kind create cluster --name projeto-virtualizacao --config kind-config.yaml
```

### Passo 3: Instalar o NGINX IngressController

Aplique o manifesto oficial do controlador NGINX adaptado para o Kind e aguarde o pod ficar pronto:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

### Passo 4: Aplicar os manifestos da aplicação (`kubectl apply`)

Clone este repositório, entre na pasta `Projeto-Virtualizacao` e aplique os arquivos na ordem abaixo:

```bash
git clone https://github.com/0hugoantonio83/Projeto-Virtualizacao.git
cd Projeto-Virtualizacao

kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

### Passo 5: Verificar o status dos recursos

Confirme se todos os pods estão com status `Running` (`1/1`), se o PVC está `Bound` e se o Ingress obteve endereço:

```bash
kubectl get all,pvc,ingress -A
```

## 6. Endereço de Acesso Esperado

Após todos os pods atingirem o estado `Ready`, acesse a aplicação pelo navegador:

* **Aplicação Web (Frontend):** <http://hugoantonio.local>

* **Endpoint de Saúde da API (Backend):** <http://hugoantonio.local/api/health>

* **Endpoint de Mensagens (Backend):** <http://hugoantonio.local/api/mensagens>

## 7. Testes de Validação Recomendados

### 7.1. Persistência de Dados (StatefulSet + PVC)

Envie mensagens pela interface web, reinicie o pod do banco e recarregue a página para confirmar que os registros permanecem salvos no volume persistente:

```bash
kubectl delete pod postgres-0 -n database
kubectl get pods -n database -w
```

### 7.2. Alta Disponibilidade (Réplicas)

Liste os pods da aplicação e remova uma das 3 réplicas do backend ou frontend; a aplicação continuará acessível sem interrupção enquanto o `ReplicaSet` cria um novo pod substituto:

```bash
kubectl get pods -n app
kubectl delete pod -n app <NOME_DO_POD>
```

### 7.3. Readiness e Liveness Probes (Auto-recuperação / Bônus)

Para validar o isolamento de tráfego (`readinessProbe`) e a reinicialização automática (`livenessProbe`), simule uma falha HTTP (`403 Forbidden`) removendo temporariamente o `index.html` de apenas uma das réplicas do frontend:

```bash
POD_FRONT=$(kubectl get pods -n app -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n app $POD_FRONT -- mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.html.bak
kubectl get pods -n app -w
```

* Em poucos segundos, o status `READY` do pod afetado cairá de `1/1` para `0/1` (`readinessProbe`), retirando-o do balanceamento enquanto as demais réplicas mantêm o site no ar.

* Após 3 falhas consecutivas na verificação de integridade (`livenessProbe`), o contador `RESTARTS` será incrementado e o container será recriado automaticamente, restaurando o `index.html` e voltando para `1/1`.

* Para conferir o registro dos eventos do Kubernetes no pod testado:

```bash
kubectl describe pod -n app $POD_FRONT | tail -n 15
```
