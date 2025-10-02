# GRAGAS Barbearia - Sistema de Gerenciamento

## Overview
Sistema completo de gerenciamento para barbearia desenvolvido em Node.js com Express e SQLite. O projeto inclui funcionalidades para gerenciar clientes, barbeiros, serviços, agendamentos e relatórios financeiros.

## Recent Changes (September 18, 2025)
- ✅ Configuração inicial do projeto para ambiente Replit
- ✅ Instalação do Node.js 20 e dependências (express, body-parser, sqlite3)
- ✅ Criação do package.json com scripts de execução
- ✅ Configuração do .gitignore para Node.js
- ✅ Setup do workflow para executar servidor na porta 5000
- ✅ Testes de API confirmando funcionamento correto
- ✅ Configuração de deployment para produção

## Project Architecture

### Backend (Node.js + Express)
- **Servidor Principal**: `index.js` - Express server configurado para porta 5000
- **Banco de Dados**: SQLite (`database.db`) com tabelas para:
  - `clientes` - Dados dos clientes
  - `barbeiros` - Informações dos profissionais
  - `servicos` - Lista de serviços oferecidos
  - `agendamentos` - Sistema de marcação de horários

### Frontend (HTML/CSS/JavaScript)
- **Interface Principal**: `/public/index.html` - Dashboard principal
- **Páginas Específicas**:
  - `cadastro-cliente.html` - Gerenciamento de clientes
  - `cadastro-barbeiro.html` - Gerenciamento de barbeiros
  - `cadastro-cerviço.html` - Gerenciamento de serviços
  - `cadastro-agendamento.html` - Sistema de agendamentos
  - `financeiro.html` - Relatórios financeiros
  - `historico.html` - Histórico de atendimentos

### APIs Disponíveis
- **GET/POST /clientes** - CRUD de clientes
- **GET/POST/PUT /barbeiros** - CRUD de barbeiros
- **GET/POST/PUT /servicos** - CRUD de serviços
- **GET/POST /agendamentos** - Sistema de agendamentos
- **GET /buscar-servicos** - Lista serviços para agendamento
- **GET /horarios-disponiveis** - Horários livres para agendamento

## Technical Configuration

### Dependencies
```json
{
  "express": "^4.18.2",
  "body-parser": "^1.20.2", 
  "sqlite3": "^5.1.6"
}
```

### Server Configuration
- **Host**: 0.0.0.0 (configurado para Replit)
- **Port**: 5000 (ambiente e produção)
- **Database**: SQLite local (database.db)

### Deployment
- **Target**: Autoscale (para aplicações web stateless)
- **Command**: `node index.js`
- **Environment**: Produção configurada via Replit Deploy

## Features Implementadas
1. ✅ Sistema de cadastro de clientes
2. ✅ Gerenciamento de barbeiros e especialidades
3. ✅ Catálogo de serviços com preços
4. ✅ Sistema de agendamentos com controle de horários
5. ✅ Dashboard com estatísticas básicas
6. ✅ Relatórios financeiros
7. ✅ Histórico de atendimentos
8. ✅ Sistema especial para cadastro de menores de idade

## Status
- 🟢 **Backend**: Totalmente funcional e testado
- 🟢 **Database**: SQLite configurado e operacional
- 🟢 **Frontend**: Interface completa carregando corretamente
- 🟢 **API**: Todas as rotas testadas e funcionando
- 🟢 **Deployment**: Configurado para produção

## User Preferences
- Linguagem: Português (BR)
- Estilo: Interface escura/moderna
- Funcionalidades: Completo sistema de barbearia
- Database: SQLite (simples e eficiente)

O projeto está totalmente configurado e pronto para uso no ambiente Replit.