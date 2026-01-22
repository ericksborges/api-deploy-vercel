# Configuração do Vercel para API REST

## 🚀 Pré-requisitos para Deploy

1. **Conta no Vercel** - [vercel.com](https://vercel.com)
2. **Repositório GitHub** - Sua API já está sincronizada
3. **Banco de Dados PostgreSQL** - Na nuvem (Supabase, Railway, etc)

## 📋 Passo a Passo de Deploy

### 1. Preparar Banco de Dados
Você precisa de um PostgreSQL externo. Recomendações:
- **Supabase** (Gratuito com limite generoso)
- **Railway** (Free tier com até $5/mês)
- **Heroku Postgres** 
- **AWS RDS**

### 2. Conectar no Vercel

1. Acesse [https://vercel.com/new](https://vercel.com/new)
2. Selecione "Import Git Repository"
3. Selecione seu repositório `api-deploy-vercel`
4. Configure as variáveis de ambiente:
   - Clique em "Environment Variables"
   - Adicione `DATABASE_URL` com sua string de conexão PostgreSQL
   - Adicione `NODE_ENV=production`

### 3. Fazer Deploy
Clique em "Deploy" e aguarde a conclusão.

## ✅ Verificar Deploy

```bash
# Testar endpoint de health check
curl https://seu-dominio-vercel.vercel.app/api/health

# Resposta esperada:
# {
#   "success": true,
#   "message": "Server is running",
#   "timestamp": "2026-01-21T..."
# }
```

## 🔑 Variáveis de Ambiente no Vercel

No dashboard do Vercel, em "Settings" > "Environment Variables", adicione:

```
DATABASE_URL=postgresql://user:password@host:5432/database
NODE_ENV=production
```

## 📱 Usar a API Deployed

```bash
# Listar usuários
curl https://seu-dominio.vercel.app/api/users

# Criar usuário
curl -X POST https://seu-dominio.vercel.app/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"João","email":"joao@test.com","phone":"11999999999"}'
```

## 🐛 Troubleshooting

### Erro: Cannot read properties of undefined
- ✅ Corrigido! O arquivo `vercel.json` foi adicionado

### Erro de conexão com banco de dados
- Verifique se a `DATABASE_URL` está correta no Vercel
- Verifique se seu PostgreSQL está permitindo conexões externas
- Teste a conexão localmente primeiro

### Erro de CORS
- Já está configurado. Se precisar adicionar domínios específicos, edite `src/server.js`

## 📚 Estrutura Vercel

```
vercel.json       # Configuração de build e rotas
.vercelignore     # Arquivos ignorados no deploy
package.json      # Script de build adicionado
```

## 🔄 Deploy Automático

Após conectar seu repositório, cada push para `main` fará deploy automático!

```bash
git add .
git commit -m "Corrigir deploy Vercel"
git push origin main
```

Seu deploy estará pronto em minutos!
