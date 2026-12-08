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

**Não foi testada uma restauração completa** (os comandos acima não foram executados). Faça um teste de
restauração antes de depender do backup.

## Limites

- O backup fica **no mesmo disco** do servidor (96 GB, 41% usados em 2026-12-08): protege de erro humano e
  corrupção, mas não de perda do servidor. Não há cópia externa.
- O ClickHouse é exportado tabela por tabela, sem snapshot único: durante o backup podem entrar eventos novos em
  uma tabela e não em outra. Para um site pequeno o efeito é desprezível.
- Os arquivos crescem com o volume de eventos; o tar do primeiro dia tem 1,6 MB.
