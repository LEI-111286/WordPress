# WordPress — Ficha Laboratorial nº 6

Projeto WordPress multi-contentor (`wordpress`, `db` MySQL e `phpmyadmin`) com o CV de **Eduardo Fernandes (111286)**.

## Portas e Endereços
- **Site WordPress (CV):** `http://localhost` (porta `80`)
- **Administração (`wp-admin`):** `http://localhost/wp-admin/` (porta `80`)
- **PhpMyAdmin:** `http://localhost:8081/` (porta `8081`)

## Credenciais
- **WordPress (`wp-admin`):**
  - Utilizador: `admin`
  - Password: `Admin111286!`
- **MySQL / PhpMyAdmin:**
  - Utilizador: `root`
  - Password: `rootpass111286`
  - Base de dados: `wordpress`

## Estrutura
- `docker-compose.yml` — configuração dos 3 contentores (WordPress, MySQL, PhpMyAdmin).
- `db/backup.sql` — *dump* da base de dados MySQL (`mysqldump`).
- `wp-content/` — temas, plugins, traduções (`pt_PT`) e uploads.
- `README.md` — portas e credenciais de acesso.

## Como executar
```bash
docker compose up -d
```
