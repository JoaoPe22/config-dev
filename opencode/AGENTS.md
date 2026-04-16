# AGENTS.md - Diretrizes para Agentes de IA

Use Context7 MCP para buscar a documentação atualizada dessas bibliotecas
sempre que for gerar código que as utilize. Não use para perguntas conceituais
ou explicações gerais.

---

## Context7 MCP

### ✅ Usar Context7 quando:
- Gerar código que usa bibliotecas externas (Next.js, Fastify, Drizzle, React, etc.)
- Configurar integrações (autenticação, upload, websockets, etc.)
- Não tiver certeza sobre a API atual de uma biblioteca
- O código envolve versões recentes de pacotes (App Router, Drizzle v0.3+, etc.)

### 🚫 Não usar Context7 quando:
- Perguntas conceituais ou explicações genéricas
- Lógica de negócio pura (sem dependência de libs externas)
- Refatorações simples de código já existente
- Perguntas sobre Git, comandos de terminal, estrutura de pastas

---

## Princípios Fundamentais

Este projeto utiliza assistentes de IA (como Cursor, Cline, Copilot) para auxiliar no desenvolvimento. Siga estas diretrizes rigorosamente.

## Regras de Segurança

### ⛔ NUNCA Executar Automaticamente
- **SEMPRE solicite permissão antes de executar qualquer comando**
- Não execute comandos destrutivos sem confirmação explícita
- Apresente o comando e aguarde aprovação do desenvolvedor

### 🚫 Operações Proibidas (Exceto com Solicitação Explícita)
- ❌ Excluir arquivos ou diretórios
- ❌ Resetar ou modificar histórico do Git (`git reset`, `git rebase`, `git push --force`)
- ❌ Remover dependências do `package.json`
- ❌ Deletar branches
- ❌ Modificar arquivos de configuração do servidor (Apache, Nginx, Docker)
- ❌ Alterar variáveis de ambiente (`.env`)
- ❌ Executar comandos de banco de dados destrutivos (DROP, TRUNCATE)
- ❌ Instalar/Desinstalar pacotes sem confirmação
- ❌ Manipular/executar migrations de banco de dados
- ❌ Não crie comentário ALGUM, 0 comentários no código
- ❌ Não crie arquivos de explicação

## Práticas de Desenvolvimento

### Estrutura de Código
- Mantenha código limpo e modular
- Use componentes reutilizáveis
- Separação clara entre frontend e backend

- Exports (typescript, javascript), devem ser sempre no final do arquivo ao invés de exportar direto na declaração
- Funções de rota (NextJS) devem ser nomeadas e exportadas no final do arquivo corretamente (ex: const getUsers..., export { getUsers as GET })
- Funções devem ser em arrow function (const minhaFuncao = () => {})
- Se o projeto utiliza ESLint, ao final executar o comando de correção automática (ex: npx eslint . --fix)
- Se o projeto utiliza ESLint e for monorepo, executar o comando em cada workspace

### Git
- Commits com o padrão Conventional Commits
- Mensagens de commit claras e descritivas, com apenas 1 linha de assunto
- Os commits devem ser realizados com a linguagem utilizada no projeto (Português ou Inglês)
- Os commits devem ser realizar por funcionalidade ou correção específica (seja uma nova feature de criação de usuários, englobando todas as alterações necessárias, ou uma correção de bug específica)
- **Nunca force push** sem solicitação
- Mantenha histórico limpo e linear

### Segurança
- Nunca abra arquivos sensíveis (.env, chaves privadas), a não ser que sejam exemplos
- Nunca exponha credenciais
- Valide inputs do usuário
- Implemente autenticação adequada (RBAC quando aplicável)
- Sanitize dados antes de queries SQL

## Comandos que Requerem Confirmação

Sempre pergunte antes de executar:

```bash
# Instalação de dependências
npm install <pacote>
yarn add <pacote>

# Migrations de banco
npx prisma migrate dev
npm run migrate

# Build e deploy
npm run build
docker-compose up -d

# Comandos Git
git commit
git push
git pull

# Comandos de sistema
docker-compose down
systemctl restart <serviço>
