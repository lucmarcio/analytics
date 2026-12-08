# server3: acesso e deploy do docker-compose

Como acessar o server3 e publicar este projeto (Plausible Analytics) em `/var/www/analytics`.
Verificado em 2026-12-07. Este doc não contém senhas nem chaves; só caminhos e nomes.

## Acesso SSH

| Item | Valor |
|---|---|
| Host | `server3.sobdemanda.net` (177.7.46.55, VPS Hostinger KVM 2, Ubuntu) |
| Usuário | `luciano` (uid 1000, grupos `sudo` e `users`) |
| Chave | `~/.ssh/id_ed25519_lucmarcio` |

```
ssh -i ~/.ssh/id_ed25519_lucmarcio -o IdentitiesOnly=yes luciano@server3.sobdemanda.net
```

Armadilhas (descobertas na prática):
- `server3` sozinho **não resolve** (sem DNS e sem entrada no `~/.ssh/config`). Use o FQDN.
- As chaves padrão do `ssh` (`id_ed25519`, `id_rsa`...) e o usuário `lucmarcio` são **rejeitados**
  (`Permission denied (publickey,password)`). É preciso `-i` com a chave acima **e** o usuário `luciano`.
- `-o IdentitiesOnly=yes` evita o agente oferecer chaves erradas antes da certa.
- `id_github_deployer` é chave de deploy do GitHub; não serve para o server3.

Atalho recomendado, em `~/.ssh/config`:

```
Host server3
    HostName server3.sobdemanda.net
    User luciano
    IdentityFile ~/.ssh/id_ed25519_lucmarcio
    IdentitiesOnly yes
```

Com isso, `ssh server3` e `rsync ... server3:/var/www/analytics/` funcionam.

## Estado do servidor (2026-12-07)

- Docker 29.9.3 e Compose v5.7.0 instalados; `rsync` disponível; `luciano` está no grupo `sudo`.
- Recursos: 7,7 GB de RAM (cerca de 5 GB livres no momento da sondagem), disco de 96 GB com 61 GB livres.
  O build do Elixir/Node cabe, mas fica justo na memória.
- `/var/www/` contém `analytics`, `html`, `n8n`, `ollama`, `opensign`, `openwa` e `posta`.
  Cada app tem seu compose em `/var/www/<app>`.
- `/var/www/analytics` pertence a `luciano` (o resto de `/var/www` é de `root`).
- Porta 8000 (app) livre. A 9000 já está em uso em `127.0.0.1` por outro serviço:
  **não publique a porta 9000 do ClickHouse** (o compose daqui não publica).
- nginx + certbot com certificado por host; `ufw` abre só 22/80/443. Para expor o app, é preciso
  um vhost em `/etc/nginx/sites-available/` apontando para `127.0.0.1:8000`.
  Detalhes gerais do servidor estão na memória [[vps-hostinger-server3]] (projeto devlab).

## Publicar o projeto

Os arquivos de deploy são `docker-compose.yml`, `.env.example` e `docker/clickhouse/*.xml`
(ver o próprio compose para serviços e profiles). Depois de copiar:

```
rsync -a -e "ssh -i ~/.ssh/id_ed25519_lucmarcio -o IdentitiesOnly=yes" \
  --exclude '.git/' --exclude 'node_modules/' --exclude '_build/' --exclude 'deps/' \
  --exclude '/.env' --exclude 'test/' --exclude 'e2e/' \
  /Users/lucmarcio/desenvdocker/analytics/ luciano@server3.sobdemanda.net:/var/www/analytics/
```

(`test/` e `e2e/` não entram na imagem: o `Dockerfile` só copia `mix.exs`, `mix.lock`, `config`,
`assets`, `tracker`, `priv`, `lib`, `extra` e `rel`.)

No servidor, em `/var/www/analytics`:

1. `cp .env.example .env && chmod 600 .env` e preencher `BASE_URL`, `SECRET_KEY_BASE`
   (`openssl rand -base64 48`), `TOTP_VAULT_KEY` (`openssl rand -base64 32`) e `POSTGRES_PASSWORD`.
   Gere os segredos no próprio servidor; nunca commite o `.env`.
2. `docker compose up -d --build` (o comando do app roda `db createdb`, `db migrate` e `run`).
3. Opcionais: `--profile s3`, `--profile shots`, `--profile mail`.

Verificar: `docker compose ps` (db e events_db `healthy`), `docker compose logs plausible`
e `curl -I http://127.0.0.1:8000`.

## Pegadinha do hook de credenciais

O hook `~/.claude/hooks/guard-credential-read.sh` bloqueava comandos do Claude Code que citassem `.env`
junto de um leitor (`grep`, `sed`, `cat`...), inclusive um `rsync ... --exclude '/.env' | grep ...`
(falso positivo). Em 2026-12-07 o hook passou a ignorar o argumento de `--exclude`/`--include`;
qualquer outra menção a `.env` no comando continua barrada (testado: `cat .env` e
`rsync --exclude '/.env' ...; cat .env` seguem bloqueados). O hook é lido a cada chamada, sem reiniciar.
Não camufle o padrão (`.e[n]v`): o classificador de permissões trata isso como contorno e nega.
O prefixo `CREDENTIAL_READ_OK=1` dentro do comando não funciona; só vale no ambiente do Claude Code.

## Rotinas do servidor (cron.d, 2026-12-08)

Cada app tem backup próprio em `/var/backups/<app>` e log em `/var/log/<app>-backup.log`:
n8n 03:00, posta 03:10, opensign 03:20, analytics 03:30 (ver [backup-analytics.md](backup-analytics.md)).

**Atualizar o n8n** (compose em `/var/www/n8n`, imagem fixada por tag): já existe `/usr/local/bin/n8n-update.sh`.
- Sem argumento só verifica e avisa; o cron de domingo 04:00 roda assim (nunca aplica sozinho).
- `sudo n8n-update.sh --apply`: backup do SQLite (cerca de 2,5 min com 4 GB), `docker pull`, troca a tag no compose
  (guarda `docker-compose.yml.bak-<versão antiga>`), sobe e espera `healthy`. Se falhar, volta o compose e **restaura o
  banco do backup** sozinho. Só atualiza dentro da série 2.x (`MAJOR=2`).
- Em 2026-12-08: 2.49.4 -> 2.50.8, saudável em cerca de 5 min no total, n8n fora do ar uns 20 s na troca. As
  migrations do banco rodam na subida; por isso o backup antes é obrigatório e o rollback restaura o banco, não só a tag.
- Não valida workflows: abra o editor depois e confira os ativos.

## Estado do deploy (2026-12-08)

- Publicado em https://analytics.sobdemanda.net. DNS: CNAME para `server3.sobdemanda.net`.
- Vhost `/etc/nginx/sites-available/110-analytics.sobdemanda.net` (numeração segue os outros: 070 n8n, 080 wa,
  100 sign). Certificado Let's Encrypt emitido com `certbot --nginx` **sem e-mail de contato** (vence em 2027-03-08,
  renovação automática); adicione um e-mail com `sudo certbot update_account` se quiser avisos.
- **`luciano` não está no grupo `docker`**: use `sudo docker compose ...` no servidor (sem sudo dá
  `permission denied` no socket). O arquivo de variáveis do app está em `/var/www/analytics`, permissão 600, com
  segredos gerados lá; não foi copiado para a máquina local nem versionado.
- Para atualizar o código: rsync (comando acima) + `sudo docker compose up -d --build`.
