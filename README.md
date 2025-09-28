# Backend - Sistema de Anotações

API REST para gerenciamento de anotações com autenticação JWT, desenvolvida com NestJS e Prisma.

## 🚀 Tecnologias Utilizadas

- **NestJS** - Framework Node.js para aplicações server-side
- **Prisma** - ORM moderno para TypeScript e Node.js
- **SQLite** - Banco de dados local (pode ser facilmente migrado para PostgreSQL/MySQL)
- **JWT** - Autenticação baseada em tokens
- **bcrypt** - Criptografia de senhas
- **class-validator** - Validação de dados de entrada
- **class-transformer** - Transformação de objetos
- **Passport** - Estratégias de autenticação

## 📋 Funcionalidades

- ✅ **Autenticação JWT** (registro e login de usuários)
- ✅ **CRUD completo de anotações** (criar, ler, atualizar, deletar)
- ✅ **Sistema de usuários** (cada usuário vê apenas suas anotações)
- ✅ **Validação de dados** com class-validator
- ✅ **Proteção de rotas** com Guards
- ✅ **CORS configurado** para integração com frontend
- ✅ **Banco de dados relacional** com Prisma

## 🛠️ Como Executar o Projeto

### Pré-requisitos

- Node.js (versão 18 ou superior)
- npm ou yarn

### 1. Instalação das dependências

```bash
npm install
```

### 2. Configuração do banco de dados

```bash
# Gerar o cliente Prisma
npm run prisma:generate

# Executar as migrações (cria o banco SQLite)
npm run prisma:migrate
```

### 3. Configuração das variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
# JWT Configuration
JWT_SECRET=seu-jwt-secret-aqui
JWT_EXPIRES_IN=24h

# Database (opcional - já configurado para SQLite)
DATABASE_URL="file:./prisma/dev.db"

# Server
PORT=3000
```

### 4. Executar o servidor

```bash
# Modo desenvolvimento (com hot reload)
npm run start:dev

# Modo produção
npm run build
npm run start:prod
```

O servidor estará rodando em `http://localhost:3000`

## 📁 Estrutura do Projeto

```
src/
├── auth/                   # Módulo de autenticação
│   ├── dto/                # DTOs de validação
│   │   └── auth.dto.ts
│   ├── auth.controller.ts  # Controller de autenticação
│   ├── auth.service.ts     # Lógica de autenticação
│   ├── auth.module.ts      # Módulo de autenticação
│   ├── jwt.strategy.ts     # Estratégia JWT
│   └── jwt-auth.guard.ts   # Guard de proteção JWT
├── notes/                  # Módulo de anotações
│   ├── dto/                # DTOs de validação
│   │   └── note.dto.ts
│   ├── notes.controller.ts # Controller de anotações
│   ├── notes.service.ts    # Lógica de anotações
│   └── notes.module.ts     # Módulo de anotações
├── prisma/                 # Serviço do Prisma
│   └── prisma.service.ts
├── config/                 # Configurações
│   ├── database.config.ts
│   └── jwt.config.ts
├── app.controller.ts       # Controller principal
├── app.service.ts          # Serviço principal
├── app.module.ts           # Módulo principal
└── main.ts                 # Arquivo de inicialização
```

## 🔧 Scripts Disponíveis

- `npm run start:dev` - Inicia o servidor em modo desenvolvimento
- `npm run build` - Compila o projeto TypeScript
- `npm run start:prod` - Inicia o servidor em modo produção
- `npm run prisma:generate` - Gera o cliente Prisma
- `npm run prisma:migrate` - Executa as migrações do banco
- `npm run prisma:studio` - Abre o Prisma Studio (interface visual do banco)
- `npm run lint` - Executa o linter
- `npm run test` - Executa os testes unitários
- `npm run test:e2e` - Executa os testes end-to-end

## 🗄️ Banco de Dados

### Schema

O projeto utiliza SQLite com o seguinte schema:

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  password  String
  name      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  notes     Note[]
}

model Note {
  id        String   @id @default(cuid())
  title     String
  content   String
  userId    String
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### Migrações

```bash
# Criar nova migração
npx prisma migrate dev --name nome-da-migracao

# Aplicar migrações em produção
npx prisma migrate deploy

# Reset do banco (desenvolvimento)
npx prisma migrate reset
```

## 🔐 Autenticação

O sistema utiliza JWT (JSON Web Tokens) para autenticação:

- **Registro**: Cria um novo usuário com senha criptografada
- **Login**: Valida credenciais e retorna um JWT
- **Proteção**: Todas as rotas de anotações requerem autenticação
- **Validação**: Tokens são validados automaticamente via Guards

### Fluxo de Autenticação

1. Cliente faz POST para `/auth/register` ou `/auth/login`
2. Servidor valida dados e retorna JWT
3. Cliente inclui JWT no header `Authorization: Bearer <token>`
4. Servidor valida JWT em rotas protegidas

## 📝 API Endpoints

### Autenticação

| Método | Endpoint | Descrição | Autenticação |
|--------|----------|-----------|--------------|
| POST | `/auth/register` | Registrar novo usuário | ❌ |
| POST | `/auth/login` | Login do usuário | ❌ |

### Anotações

| Método | Endpoint | Descrição | Autenticação |
|--------|----------|-----------|--------------|
| GET | `/notes` | Listar anotações do usuário | ✅ |
| POST | `/notes` | Criar nova anotação | ✅ |
| GET | `/notes/:id` | Buscar anotação por ID | ✅ |
| PATCH | `/notes/:id` | Atualizar anotação | ✅ |
| DELETE | `/notes/:id` | Deletar anotação | ✅ |

### Exemplos de Requisições

#### Registrar usuário
```bash
POST /auth/register
Content-Type: application/json

{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "123456"
}
```

#### Login
```bash
POST /auth/login
Content-Type: application/json

{
  "email": "joao@email.com",
  "password": "123456"
}
```

#### Criar anotação
```bash
POST /notes
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "title": "Minha Anotação",
  "content": "Conteúdo da anotação..."
}
```

## 🔒 Segurança

- **Senhas**: Criptografadas com bcrypt
- **JWT**: Tokens com expiração configurável
- **Validação**: Dados de entrada validados com class-validator
- **CORS**: Configurado para domínios específicos
- **Guards**: Proteção automática de rotas sensíveis

## 🚀 Deploy

### Variáveis de Ambiente para Produção

```env
JWT_SECRET=seu-jwt-secret-super-seguro
JWT_EXPIRES_IN=24h
DATABASE_URL=postgresql://user:password@localhost:5432/notes_db
PORT=3000
NODE_ENV=production
```

### Build para Produção

```bash
npm run build
npm run start:prod
```

### Docker (Opcional)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY dist ./dist
EXPOSE 3000
CMD ["node", "dist/main"]
```

## 🧪 Testes

```bash
# Testes unitários
npm run test

# Testes com coverage
npm run test:cov

# Testes end-to-end
npm run test:e2e

# Testes em modo watch
npm run test:watch
```

## 📊 Monitoramento

- **Prisma Studio**: Interface visual para o banco de dados
- **Logs**: Logs automáticos do NestJS
- **Health Check**: Endpoint `/` para verificar status da API

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.