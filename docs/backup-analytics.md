# Backup diário do Plausible no server3

Instalado em 2026-12-08. Segue o padrão dos outros apps do servidor (n8n, opensign, posta).

| Item | Valor |
|---|---|
| Script | `/usr/local/bin/analytics-backup.sh` (root, 755) |
| Agendamento | `/etc/cron.d/analytics-backup`: todo dia às 03:30 (n8n 03:00, posta 03:10, opensign 03:20) |
| Destino | `/var/backups/analytics/` (dir 700, arquivos 600, só root) |
| Retenção | 7 dias (`find -mtime +7 -delete`) |
| Log | `/var/log/analytics-backup.log` (criado na primeira execução do cron; uma linha `ok ...` por dia) |

O script **não está neste repositório** (vive só no servidor, como os outros). Se precisar recriar, o conteúdo é:
`pg_dump -U postgres -Fc plausible_db` no container `plausible-plausible_db-1`, mais, para cada tabela de
`plausible_events_db` no container `plausible-plausible_events_db-1`, `SHOW CREATE TABLE` (`.sql`) e
`SELECT * ... FORMAT Native | gzip` (`.native.gz`, só para tabelas que não são views), empacotado em um `.tar`.

## O que sai

- `postgres-AAAAMMDD-HHMM.dump`: formato custom do `pg_dump` (usuários, sites, configurações).
- `clickhouse-AAAAMMDD-HHMM.tar`: um `.sql` por tabela e um `.native.gz` por tabela com dados (eventos e sessões).

Gravação em arquivo `.tmp` seguida de `mv`, então um backup interrompido não deixa arquivo parcial com o nome final.

## Restaurar

Faça num ambiente de teste primeiro. Os nomes de container assumem o projeto compose `plausible`.

```
# Postgres (o dump traz o objeto do banco; --clean recria)
sudo docker exec -i plausible-plausible_db-1 pg_restore -U postgres -d plausible_db --clean --if-exists \
  < /var/backups/analytics/postgres-<data>.dump

# ClickHouse: extrair, recriar o esquema e carregar os dados
mkdir /tmp/ch && sudo tar -C /tmp/ch -xf /var/backups/analytics/clickhouse-<data>.tar && cd /tmp/ch/.clickhouse-*
for f in *.sql; do sudo docker exec -i plausible-plausible_events_db-1 clickhouse-client -d plausible_events_db -n < "$f"; done
for f in *.native.gz; do t=${f%.native.gz}; zcat "$f" | sudo docker exec -i plausible-plausible_events_db-1 \
  clickhouse-client -d plausible_events_db -q "INSERT INTO \`$t\` FORMAT Native"; done
```

Com o app parado (`sudo docker compose stop plausible`) para não gravar durante a restauração. Se as tabelas já
existirem, apague-as antes (`DROP TABLE`) ou o `CREATE` do `.sql` falha.

## O que foi verificado e o que não foi

Verificado em 2026-12-08, após a primeira execução manual: o script sai com código 0; o dump do Postgres lista
59 entradas `TABLE DATA` no `pg_restore -l`; o `.tar` do ClickHouse tem 23 tabelas (`.sql`) e todos os `.native.gz`
passam em `gzip -t`.

**Restauração testada em 2026-12-08**, em containers descartáveis (`--network none`), sem tocar na stack real:
- Postgres: `pg_restore --no-owner` do dump recriou o banco com 1 usuário e 251 migrações, iguais à origem.
- ClickHouse: as 23 tabelas foram recriadas e `schema_migrations` voltou com 57 linhas, igual à origem.
- **Limite do teste:** `events` e `sessions` estavam vazias na origem (sem site cadastrado), então a restauração de
  dados reais de eventos **não foi provada**. Repita o teste depois que houver tráfego. Os erros
  `NO_DATA_TO_INSERT` ao carregar tabelas vazias são esperados.

Armadilhas ao testar (do teste, não do backup):
- Após `docker run postgres`, o `pg_isready` responde durante o servidor temporário de inicialização, que depois
  reinicia: o `createdb` logo em seguida falha com "database system is shutting down". Espere um `select 1` real.
- O tar do ClickHouse extraído com `sudo` fica de root com modo 700; faça o laço de restauração inteiro como root
  (`sudo bash -s` com o script por stdin), senão `ls` não lista nada e o teste "passa" sem restaurar nada.
- Dentro de `ssh '...'` com aspas simples, `\x27` não vira aspa; mande o script por stdin.

## Limites

- O backup fica **no mesmo disco** do servidor (96 GB, 41% usados em 2026-12-08): protege de erro humano e
  corrupção, mas não de perda do servidor. Não há cópia externa.
- O ClickHouse é exportado tabela por tabela, sem snapshot único: durante o backup podem entrar eventos novos em
  uma tabela e não em outra. Para um site pequeno o efeito é desprezível.
- Os arquivos crescem com o volume de eventos; o tar do primeiro dia tem 1,6 MB.
