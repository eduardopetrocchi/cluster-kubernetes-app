# Aplicação Kubernetes: MySQL + PHP

Aplicação simples com backend em PHP, frontend em HTML/CSS/JS e banco de dados MySQL, orquestrada com Kubernetes.

## Estrutura

- `deployment.yaml` — deployments do MySQL e do backend PHP.
- `services.yaml` — serviços do MySQL e do backend PHP.
- `script.sh` — build das imagens Docker, push para o Docker Hub e criação dos serviços/deployments no cluster.
- `backend/index.php` — backend PHP.
- `frontend/index.html` — frontend.
- `database/` — scripts SQL.

## Pré-requisitos

- Docker
- kubectl configurado
- Cluster Kubernetes (local ou remoto)

## Como executar

1. Torne o script executável:

```bash
chmod +x script.sh
```

2. Execute:

```bash
./script.sh
```

3. Acesse a aplicação pela URL/IP exposta pelo serviço do backend (verifique com `kubectl get svc`).

## Esquema do banco

```sql
CREATE TABLE mensagens (
    id INT,
    nome VARCHAR(50),
    email VARCHAR(50),
    comentario VARCHAR(50)
);
```

## Autor

[Eduardo Petrocchi](https://github.com/eduardopetrocchi)
