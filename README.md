# IVV Portaria - Sistema de Controle de Acesso

Sistema completo e gratuito para gerenciamento de acesso de pessoas e encomendas em condomínios e empresas.

## 🎯 Funcionalidades

- **👥 Controle de Pessoas**
  - Registrar entrada de visitantes
  - Registrar saída
  - Manter histórico com CPF, telefone e empresa
  - Status em tempo real (dentro/saiu)

- **📦 Controle de Encomendas**
  - Receber encomendas com rastreamento
  - Registrar remetente e destinatário
  - Marcar como entregue
  - Adicionar observações

- **🔐 Autenticação**
  - Login seguro com JWT
  - Diferentes níveis de acesso (porteiro, admin)
  - Sessões de 8 horas

- **📊 Relatórios**
  - Histórico completo de acessos
  - Encomendas recebidas e entregues
  - Status em tempo real

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **SQLite** - Banco de dados (sem configuração necessária)
- **JWT** - Autenticação
- **bcryptjs** - Criptografia de senhas

### Frontend
- **React** - Biblioteca de UI
- **React Router** - Navegação
- **Axios** - HTTP client
- **CSS3** - Estilos responsivos

## 📋 Requisitos

- Node.js v14 ou superior
- npm ou yarn
- Navegador web moderno

## 🚀 Instalação e Execução

### 1. Clonar o repositório

```bash
cd c:\Portaria
```

### 2. Instalar dependências do Backend

```bash
cd backend
npm install
```

### 3. Configurar variáveis de ambiente

O arquivo `.env` já está pré-configurado:
```
PORT=5000
JWT_SECRET=seu_secret_jwt_aqui_mude_em_producao
DATABASE_PATH=./database.db
NODE_ENV=development
```

**⚠️ IMPORTANTE**: Em produção, altere o `JWT_SECRET` para um valor seguro!

### 4. Iniciar o Backend

```bash
npm start
```

Você verá:
```
🚀 Servidor IVV Portaria rodando em http://localhost:5000
```

### 5. Em outro terminal, instalar dependências do Frontend

```bash
cd frontend
npm install
```

### 6. Iniciar o Frontend

```bash
npm start
```

O navegador abrirá automaticamente em `http://localhost:3000`

## 📝 Primeiro Acesso

### Criar Usuário Admin

1. Abra um terminal na pasta `backend`
2. Acesse o Node.js interativo:

```bash
node
```

3. Execute:

```javascript
const db = require('./database');
const bcrypt = require('bcryptjs');

db.initialize();

const password = await bcrypt.hash('admin123', 10);

db.run(
  'INSERT INTO users (name, email, password, role) VALUES (?, ?, ?, ?)',
  ['Administrador', 'admin@portaria.com', password, 'admin']
);

console.log('✅ Usuário criado!');
console.log('Email: admin@portaria.com');
console.log('Senha: admin123');

process.exit();
```

### Fazer Login

- **Email**: admin@portaria.com
- **Senha**: admin123

## 📱 Interface do Sistema

### Dashboard de Pessoas
- Listar todas as pessoas dentro e fora
- Registrar nova entrada
- Registrar saída
- Visualizar dados (CPF, empresa, motivo)

### Dashboard de Encomendas
- Listar encomendas recebidas e entregues
- Registrar nova encomenda
- Marcar como entregue
- Visualizar detalhes (remetente, peso, tamanho)

## 🔒 Segurança

- Senhas criptografadas com bcryptjs
- Tokens JWT com expiração
- CORS habilitado
- Validação de entrada de dados
- Proteção de rotas com autenticação

## 📚 Estrutura do Projeto

```
IVV-Portaria/
├── backend/
│   ├── routes/
│   │   ├── auth.js
│   │   ├── persons.js
│   │   └── packages.js
│   ├── middleware/
│   │   └── auth.js
│   ├── database.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── Login.jsx
│   │   ├── pages/
│   │   │   ├── PersonsPage.jsx
│   │   │   └── PackagesPage.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── styles/
│   │   │   ├── Auth.css
│   │   │   ├── Persons.css
│   │   │   └── Packages.css
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── index.js
│   ├── public/
│   │   └── index.html
│   └── package.json
└── README.md
```

## 🔌 API Endpoints

### Autenticação
- `POST /api/auth/register` - Registrar novo usuário
- `POST /api/auth/login` - Fazer login

### Pessoas
- `GET /api/persons` - Listar todas
- `POST /api/persons` - Registrar entrada
- `GET /api/persons/:id` - Obter detalhes
- `PATCH /api/persons/:id/exit` - Registrar saída

### Encomendas
- `GET /api/packages` - Listar todas
- `POST /api/packages` - Registrar nova
- `GET /api/packages/:id` - Obter detalhes
- `PATCH /api/packages/:id/delivered` - Marcar como entregue

## 🐛 Troubleshooting

### Porta 5000 já em uso
```bash
netstat -ano | findstr :5000
taskkill /PID <PID> /F
```

### Erro ao conectar ao banco de dados
- Verifique se tem permissão de escrita na pasta `backend`
- Apague `database.db` e reinicie o backend

### Erro de CORS
- Verifique se o backend está rodando em `http://localhost:5000`
- Verifique a variável `proxy` no `package.json` do frontend

## 📖 Próximos Passos

Para melhorar ainda mais o sistema, você pode:

1. **Adicionar relatórios em PDF**
2. **Implementar notificações por email/SMS**
3. **Adicionar câmera para foto de entrada**
4. **Criar dashboard de estatísticas**
5. **Implementar backup automático**
6. **Adicionar autenticação com código QR**

## 📄 Licença

Este projeto é completamente **gratuito e open-source** sob licença MIT.

## 💬 Suporte

Para dúvidas, sugestões ou problemas:
- Crie uma issue no repositório
- Entre em contato com o desenvolvedor

---

**Desenvolvido com ❤️ para melhorar o controle de portarias**
