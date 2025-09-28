# Scripts de Teste para o Backend

## Comandos Disponíveis

### 1. Testes Unitários
```bash
# Executar todos os testes unitários
npm test

# Executar testes em modo watch (re-executa quando arquivos mudam)
npm run test:watch

# Executar testes com cobertura de código
npm run test:cov

# Executar testes em modo debug
npm run test:debug
```

### 2. Testes End-to-End (E2E)
```bash
# Executar todos os testes E2E
npm run test:e2e

# Executar apenas testes de autenticação E2E
npx jest test/auth.e2e-spec.ts

# Executar apenas testes de notas E2E
npx jest test/notes.e2e-spec.ts
```

### 3. Executar Servidor para Testes Manuais
```bash
# Modo desenvolvimento (com hot reload)
npm run start:dev

# Modo produção
npm run start:prod
```

### 4. Comandos do Prisma
```bash
# Gerar cliente Prisma
npm run prisma:generate

# Executar migrações
npm run prisma:migrate

# Abrir Prisma Studio (interface visual do banco)
npm run prisma:studio
```

## Testando APIs Manualmente

### Com curl

#### 1. Testar endpoint básico
```bash
curl http://localhost:3000
```

#### 2. Registrar usuário
```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "123456",
    "name": "Test User"
  }'
```

#### 3. Fazer login
```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "123456"
  }'
```

#### 4. Criar nota (substitua TOKEN pelo token retornado no login)
```bash
curl -X POST http://localhost:3000/notes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "Minha Nota",
    "content": "Conteúdo da nota"
  }'
```

#### 5. Listar notas
```bash
curl -X GET http://localhost:3000/notes \
  -H "Authorization: Bearer TOKEN"
```

#### 6. Atualizar nota (substitua ID pelo ID da nota)
```bash
curl -X PATCH http://localhost:3000/notes/ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "title": "Nota Atualizada",
    "content": "Conteúdo atualizado"
  }'
```

#### 7. Deletar nota (substitua ID pelo ID da nota)
```bash
curl -X DELETE http://localhost:3000/notes/ID \
  -H "Authorization: Bearer TOKEN"
```

## Configuração do Ambiente de Teste

1. **Banco de Dados**: Os testes E2E usam o mesmo banco configurado no Prisma
2. **Limpeza**: Dados de teste são limpos automaticamente após cada execução
3. **CORS**: Configurado para aceitar requisições do frontend em `http://localhost:5173`

## Dicas para Desenvolvimento

1. **Execute testes frequentemente** durante o desenvolvimento
2. **Use `npm run test:watch`** para feedback imediato
3. **Verifique cobertura** com `npm run test:cov`
4. **Teste manualmente** com curl ou Postman para validar fluxos
5. **Use Prisma Studio** para visualizar dados do banco

