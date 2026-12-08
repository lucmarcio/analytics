# Stack docker-compose (Plausible no server3)

`docker-compose.yml` sobe o Plausible CE com todas as dependências. Criado em 2026-12-07.
Estado: **no ar em https://analytics.sobdemanda.net desde 2026-12-08** (server3, `/var/www/analytics`).
Build, createdb e migrations rodaram sem erro na primeira subida; os erros "database does not exist" nos logs
iniciais são esperados (o app cria os bancos e migra em seguida). Acesso e deploy: [server3-acesso-e-deploy.md](server3-acesso-e-deploy.md).

## O que o projeto realmente exige

Levantado em `config/runtime.exs`, `Makefile` e `Dockerfile`:
- **Obrigatórios:** Postgres (config e usuários) e ClickHouse (eventos). Nomes padrão esperados pelo app:
  `plausible_db` e `plausible_events_db` (`config/runtime.exs:126` e `:530`), por isso os serviços têm esses nomes.
- **Opcionais:** MinIO/S3 para export e import (`S3_DISABLED` vem `true` por padrão, `config/runtime.exs:1095`),
  Browserless para screenshots (`:1078`) e SMTP (`:800`).
- **Não há** Redis, Kafka nem fila externa. Não adicione.
- Versões de Postgres (`18`) e ClickHouse (`25.11.5.8-alpine`) espelham `make postgres-prod` e `make clickhouse-prod`.

## Decisões e armadilhas (o não-óbvio)

- **Mount do Postgres 18:** o volume vai em `/var/lib/postgresql`, não em `.../data`
  (`docker-compose.yml:26`). A imagem 18+ mudou o layout; montar o caminho antigo quebra a inicialização.
- **ClickHouse:** dois arquivos em `docker/clickhouse/` (`docker-compose.yml:42-43`): `logs.xml` remove os logs
  internos pesados (query/trace/metric...) para poupar disco, e `ipv4-only.xml` força `listen_host 0.0.0.0`.
  `ulimits nofile` 262144 (`:44`) é exigência do ClickHouse.
- **Migrations no próprio comando do app** (`docker-compose.yml:63`): `db createdb && db migrate && run`, via
  `rel/docker-entrypoint.sh`, que delega aos scripts de `rel/overlays/` (`createdb.sh`, `migrate.sh`).
  `depends_on` com `service_healthy` (`:64`) segura o app até Postgres e ClickHouse responderem.
- **`${VAR:?}` e profiles não combinam:** o Compose interpola variáveis de **todos** os serviços, mesmo dos de
  profile desligado. `:?` nas credenciais do MinIO (`:111`) quebrava `docker compose config` sem `--profile s3`.
  Por isso o MinIO usa `:-` (vazio) e só falha ao ligar o profile sem as credenciais. Segredos do app
  (`BASE_URL`, `SECRET_KEY_BASE`, `TOTP_VAULT_KEY`, `POSTGRES_PASSWORD`) continuam com `:?`.
- **Build pesado e com internet:** o `Dockerfile` compila Elixir e Node e roda `mix download_country_database`
  (`Dockerfile:58`), então o build precisa de rede. O server3 tem 7,7 GB de RAM; fica justo.
- **Porta do app só em `127.0.0.1`** (`docker-compose.yml:69-71`): o Docker publica por cima do `ufw`, então
  `8000:8000` expunha o app em HTTP puro na internet (confirmado em 2026-12-08 com `curl` ao IP). O nginx do
  host é o único caminho público. Console do MinIO (`:116`) e UI do Mailpit (`:148`) ficam em
  `127.0.0.1`. Não publique a 9000 do ClickHouse: já está ocupada no server3.
- **Imagem do MinIO** é a `pgsty/minio` fixada por digest, a mesma do `Makefile` (`make minio`).
- **`DISABLE_REGISTRATION` padrão `invite_only`** (`:77`): decisão minha, não do projeto; ajuste se quiser cadastro aberto.

## Como verificar

```
# sem subir nada (valores falsos bastam)
POSTGRES_PASSWORD=x BASE_URL=http://x SECRET_KEY_BASE=x TOTP_VAULT_KEY=x docker compose config --services
S3_ACCESS_KEY_ID=a S3_SECRET_ACCESS_KEY=b POSTGRES_PASSWORD=x BASE_URL=http://x SECRET_KEY_BASE=x TOTP_VAULT_KEY=x \
  docker compose --profile s3 --profile shots --profile mail config --quiet

# subindo de verdade (no servidor, com o arquivo de variáveis preenchido)
docker compose up -d --build && docker compose ps && docker compose logs plausible
curl -I http://127.0.0.1:8000
```

## Pendências (2026-12-07)

- Criar o primeiro usuário em https://analytics.sobdemanda.net (o cadastro é `invite_only`; na instalação limpa o
  primeiro registro é liberado) e depois confirmar `DISABLE_REGISTRATION`.
- Configurar SMTP se quiser e-mails (convite, relatórios); sem `SMTP_HOST_ADDR` nada é enviado.
- Backup diário no ar desde 2026-12-08 (ver [backup-analytics.md](backup-analytics.md)), mas só no mesmo disco e
  sem teste de restauração completo. Falta uma cópia externa.
