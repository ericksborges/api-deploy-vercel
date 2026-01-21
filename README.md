# API REST com Express, PostgreSQL e MVC

Uma API REST completa com arquitetura MVC, desenvolvida com Express.js e PostgreSQL puro.

## 📋 Estrutura do Projeto

```
src/
├── server.js              # Servidor principal
├── database/
│   ├── connection.js      # Configuração de conexão com PostgreSQL
│   └── init.js            # Script de inicialização do banco
├── models/
│   ├── userModel.js       # Operações CRUD de usuários
│   └── productModel.js    # Operações CRUD de produtos
├── controllers/
│   ├── userController.js  # Lógica de negócio para usuários
│   └── productController.js # Lógica de negócio para produtos
└── routes/
    ├── userRoutes.js      # Rotas de usuários
    └── productRoutes.js   # Rotas de produtos
```

## 🚀 Configuração

### 1. Instalar Dependências
```bash
npm install
```

### 2. Configurar Variáveis de Ambiente

Edite o arquivo `.env`:
```
DATABASE_URL=postgresql://user:password@localhost:5432/api_db
PORT=3000
NODE_ENV=development
```

**Nota:** Certifique-se de que PostgreSQL está instalado e rodando localmente.

### 3. Inicializar Banco de Dados
```bash
npm run db:init
```

### 4. Iniciar o Servidor

Modo desenvolvimento:
```bash
npm run dev
```

Modo produção:
```bash
npm start
```

O servidor estará disponível em `http://localhost:3000`

## 📚 API Endpoints

### Verificação de Saúde
```
GET /api/health
```

### Usuários

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/users` | Listar todos os usuários |
| GET | `/api/users/:id` | Buscar usuário por ID |
| POST | `/api/users` | Criar novo usuário |
| PUT | `/api/users/:id` | Atualizar usuário |
| DELETE | `/api/users/:id` | Deletar usuário |

### Produtos

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/api/products` | Listar todos os produtos |
| GET | `/api/products/:id` | Buscar produto por ID |
| POST | `/api/products` | Criar novo produto |
| PUT | `/api/products/:id` | Atualizar produto |
| DELETE | `/api/products/:id` | Deletar produto |

## 📝 Exemplos de Requisições

### Criar Usuário
```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Silva",
    "email": "joao@example.com",
    "phone": "11999999999"
  }'
```

### Listar Usuários
```bash
curl http://localhost:3000/api/users
```

### Atualizar Usuário
```bash
curl -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Atualizado",
    "email": "joao.novo@example.com",
    "phone": "11988888888"
  }'
```

### Deletar Usuário
```bash
curl -X DELETE http://localhost:3000/api/users/1
```

### Criar Produto
```bash
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Notebook",
    "description": "Notebook Dell",
    "price": 3500.00,
    "quantity": 10
  }'
```

## 🗄️ Banco de Dados

### Tabela: users
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Tabela: products
```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  quantity INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🛠️ Tecnologias Utilizadas

- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web
- **PostgreSQL** - Banco de dados relacional
- **pg** - Driver PostgreSQL para Node.js
- **CORS** - Suporte a requisições cross-origin
- **dotenv** - Gerenciamento de variáveis de ambiente
- **Nodemon** - Auto-reload em desenvolvimento

## 📄 Resposta Padrão da API

### Sucesso
```json
{
  "success": true,
  "message": "Descrição da ação",
  "data": {}
}
```

### Erro
```json
{
  "success": false,
  "message": "Descrição do erro"
}
```

## 💡 Próximos Passos

Para expandir a API:
- Adicionar autenticação JWT
- Implementar validação com Joi ou Yup
- Adicionar paginação
- Implementar testes automatizados
- Adicionar mais recursos e modelos

## 📄 Licença

MIT
