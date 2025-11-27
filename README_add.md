### Erro ao conectar ao banco de dados
- Verifique se tem permissão de escrita na pasta `backend`
- Apague `database.db` e reinicie o backend

### Acessando o banco de dados (SQLite)

Se quiser inspecionar ou extrair dados diretamente, o sistema usa um arquivo SQLite por padrão. Aqui estão formas seguras e práticas de acessar o banco:

- Local padrão do arquivo: `backend/database.db` (ex.: `C:\Portaria\backend\database.db`). Se houver um arquivo `.env`, verifique `DATABASE_PATH`.
- Recomenda-se sempre copiar o arquivo antes de abrir/alterar para evitar conflitos com o servidor em execução:

```powershell
Copy-Item 'C:\Portaria\backend\database.db' -Destination 'C:\Temp\database_copy.db' -Force
```

- Ferramentas gráficas (recomendado para inspeção):
  - DB Browser for SQLite (gratuito) — abra `C:\Temp\database_copy.db`.
  - VS Code com extensão `SQLite` (ex.: `alexcvzz.vscode-sqlite`) para navegar tabelas e executar queries.

- Usando o cliente `sqlite3` (CLI):

```powershell
sqlite3 'C:\Temp\database_copy.db'
.tables
.schema users
SELECT id, name, email, role FROM users LIMIT 20;
.quit
```

- Script Node.js útil (incluído em `scripts/query-db.js`) — exemplos:

```powershell
cd C:\Portaria
# instalar sqlite3 se necessário
npm install sqlite3
# listar tabelas
node .\scripts\query-db.js --db 'C:\Temp\database_copy.db' --tables
# ver usuários
node .\scripts\query-db.js --db 'C:\Temp\database_copy.db' --users
```

- Acesso via API (sem tocar no arquivo):
  - Preferível para consultas regulares. Exemplos de endpoints existentes:
    - `GET http://localhost:5000/api/auth/users` (requer token admin)
    - `GET http://localhost:5000/api/persons`

Exemplo PowerShell usando JWT:

```powershell
#$token = '<SEU-JWT-AQUI>'
Invoke-RestMethod -Uri 'http://localhost:5000/api/persons' -Headers @{ Authorization = "Bearer $token" } -Method Get
```

- Boas práticas:
  - Não editar o `database.db` enquanto o backend estiver escrevendo nele; trabalhe em uma cópia.
  - Faça backups antes de substituir o arquivo (`scripts/setup-remote.ps1` já cria backup ao copiar um DB externo).
  - Proteja tokens e não os exponha em logs públicos.
