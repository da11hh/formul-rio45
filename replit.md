# Plataforma Dual: Formulários Premium + WhatsApp Dashboard

## 📋 Visão Geral

Este é um sistema dual-platform que combina:
1. **Plataforma de Formulários Premium** - Sistema de criação de formulários com qualificação de leads e scoring
2. **Dashboard WhatsApp** - Gerenciador de conversas WhatsApp integrado com Evolution API

## 🛠️ Stack Tecnológica

### Frontend
- React 18.3.1 + TypeScript 5.8.3
- Vite 5.4.19 (build tool)
- Wouter 3.7.1 (routing)
- shadcn/ui (54 componentes UI)
- Tailwind CSS 3.4.17
- React Query (TanStack) 5.83.0

### Backend
- Node.js 20.x
- Express 5.1.0
- TypeScript (tsx runtime)
- PostgreSQL (Replit Database)
- Drizzle ORM 0.44.6

## 📁 Estrutura do Projeto

```
.
├── client/               # Frontend React
│   ├── src/
│   │   ├── components/  # Componentes compartilhados + UI
│   │   ├── pages/       # Páginas de formulários
│   │   ├── whatsapp-platform/  # Plataforma WhatsApp completa
│   │   └── App.tsx
│   └── public/
├── server/              # Backend Express
│   ├── index.ts        # Servidor principal
│   ├── routes.ts       # Rotas API
│   ├── storage.ts      # Database layer
│   └── db.ts           # PostgreSQL connection
└── shared/
    └── schema.ts       # Drizzle schema (7 tabelas)
```

## 🗄️ Banco de Dados

### Tabelas (7 total)
1. **forms** - Formulários criados
2. **form_submissions** - Respostas dos usuários
3. **completion_pages** - Páginas de finalização customizadas
4. **form_templates** - Templates de design prontos
5. **app_settings** - Configurações globais (Supabase)
6. **configurations_whatsapp** - Credenciais da Evolution API
7. **leads** - 🔥 **Leads sincronizados do Supabase (crítico para etiquetas WhatsApp!)**

## 🚀 Configuração Replit

### Variáveis de Ambiente
- `DATABASE_URL` - Configurada automaticamente pelo Replit
- `NODE_ENV` - "production" para produção

### Workflow
- **Nome:** Server
- **Comando:** `npm run dev`
- **Porta:** 5000
- **Tipo:** webview

### Dependências
Instaladas com: `npm install --legacy-peer-deps`
(Necessário devido a conflito entre date-fns v4 e react-day-picker)

## 🔗 URLs Principais

- **Homepage Formulários:** `/`
- **Criar Formulário:** `/admin`
- **Ver Formulários:** `/formularios`
- **Dashboard Analytics:** `/dashboard`
- **Configurações:** `/configuracoes`
- **WhatsApp Dashboard:** `/whatsapp`
- **WhatsApp Settings:** `/whatsapp/settings`

## 🔌 Integração WhatsApp

A plataforma WhatsApp suporta:
- Modo de demonstração (dados de exemplo)
- Integração com Evolution API (configurável em `/whatsapp/settings`)
- Envio de texto, imagens, áudios, vídeos
- Gravação de áudio
- Upload de mídia

### 🏷️ Sistema de Etiquetas (Formulários ↔ WhatsApp)

**Status das Etiquetas:**
- ✅ **Aprovado** (verde) - Formulário completo + aprovado
- ❌ **Não Aprovado** (cinza) - Formulário completo + reprovado  
- 📊 **Em Análise** (azul) - Formulário completo + pendente
- ⏳ **Incompleto** (laranja) - Iniciou mas não terminou
- 👀 **Visualizou** (amarelo) - Abriu mas não iniciou
- 📧 **Aguardando** (amarelo claro) - Link enviado mas não abriu
- ❓ **Não fez** - Sem registro

**Como funciona:**
1. Usuário submete formulário no Supabase
2. Sincronização automática para tabela `leads` no PostgreSQL
3. WhatsApp faz polling a cada 10 segundos
4. Etiquetas atualizam automaticamente

**Sincronizar dados antigos do Supabase:**
```bash
curl -X POST http://localhost:5000/api/leads/sync-from-supabase
```

## 🔥 SETUP OBRIGATÓRIO APÓS IMPORTAÇÃO

### ⚠️ CRÍTICO: Execute estes passos após importar o projeto!

Quando você importa/exporta este projeto no Replit, o schema do banco é migrado automaticamente, **MAS** os dados e secrets NÃO são. Execute:

```bash
# 1. Instalar dependências
npm install --legacy-peer-deps

# 2. Criar schema do banco
npm run db:push

# 3. Iniciar servidor
npm run dev

# 4. 🔥 SINCRONIZAR SUPABASE → POSTGRESQL (OBRIGATÓRIO!)
curl -X POST http://localhost:5000/api/leads/sync-from-supabase
```

**👉 Guia completo:** Leia [SETUP_INICIAL.md](./SETUP_INICIAL.md) para instruções detalhadas.

### Secrets Obrigatórios

Configure em **Tools → Secrets** no Replit:
- `SUPABASE_URL` - URL do seu projeto Supabase
- `SUPABASE_ANON_KEY` - Chave anon do Supabase

### Por Que a Sincronização é Obrigatória?

O sistema usa **2 bancos de dados**:
- **Supabase**: Formulários preenchidos pelos clientes
- **PostgreSQL Local**: Conversas WhatsApp + leads

Para que as **etiquetas apareçam no WhatsApp**, você DEVE sincronizar os dados do Supabase para o PostgreSQL local executando:

```bash
curl -X POST http://localhost:5000/api/leads/sync-from-supabase
```

Sem isso, as etiquetas (Aprovado, Não Aprovado, Em Análise, etc) não aparecerão no WhatsApp Dashboard!

## 📝 Notas Importantes

### Desenvolvimento
- O servidor Express serve o frontend via Vite em modo desenvolvimento
- O Vite está configurado para aceitar todas as hosts (`allowedHosts: true`)
- Hot Module Replacement (HMR) está desabilitado para estabilidade no Replit

### Produção
- Build: `npm run build` (compila frontend para dist/public)
- Start: `npm start` (NODE_ENV=production tsx server/index.ts)
- O servidor serve arquivos estáticos do dist/public em produção

### Database
- Schema sincronizado com: `npm run db:push`
- ORM: Drizzle com driver PostgreSQL (node-postgres)
- Connection pooling configurado (max: 10 connections)
- **Dual Database**: Supabase (formulários) + PostgreSQL local (WhatsApp + leads)

### Normalização de Telefone
- Formato padrão: `+5531999999999` (13 dígitos com +55)
- Evolution API retorna números sem o 9º dígito - corrigido automaticamente
- Matching perfeito entre WhatsApp e formulários garantido

## 🔧 Comandos Úteis

```bash
npm run dev          # Desenvolvimento
npm start            # Produção
npm run build        # Build frontend
npm run db:push      # Sincronizar schema
npm run lint         # Linting
```

## 🎨 Design System

- Cores principais: Azul vibrante (#3B82F6), Verde WhatsApp (#25D366)
- 54 componentes shadcn/ui disponíveis
- Animações CSS customizadas (fadeIn, slideUp, scaleIn, glow)
- Paleta premium com roxo profundo e dourado

## 📚 Documentação Adicional

Consulte os seguintes arquivos para detalhes:
- `README.md` - Documentação completa
- `ARCHITECTURE.md` - Arquitetura detalhada
- `DOCS_*.md` - Documentação específica de cada área

## 🏗️ Status Atual

✅ **Totalmente funcional e pronto para uso no Replit**
- Frontend React funcionando perfeitamente (porta 5000)
- Backend Express operacional
- Database PostgreSQL configurado e sincronizado
- Workflow "Server" configurado e rodando
- Deployment configurado (autoscale)
- Ambas plataformas (Formulários + WhatsApp) acessíveis
- **Integração Formulários ↔ WhatsApp funcionando** (etiquetas em tempo real)
- Vite configurado com allowedHosts: true para proxy do Replit
- .gitignore configurado corretamente
- Dependencies instaladas com --legacy-peer-deps
- Database schema pushed successfully

**Última atualização:** 27 de outubro de 2025

## 🔐 Segurança

- Secrets gerenciados via variáveis de ambiente
- Credenciais Evolution API armazenadas no PostgreSQL
- Upload de arquivos com validação
- CORS não configurado (apenas para localhost)

## 📈 Próximos Passos

Para usar em produção:
1. Configure o deployment no Replit
2. Configure Evolution API para WhatsApp real
3. Opcionalmente, configure Supabase para database em produção
4. Adicione domínio customizado se necessário
