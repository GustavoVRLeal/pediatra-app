# 🩺 Pediatra App — Acompanhamento Pediátrico Remoto

> Trabalho de Conclusão de Curso (TCC) **aprovado** — Sistemas de Informação · UGB · 2026

Sistema completo para que **pediatras acompanhem seus pacientes à distância**. Pelo aplicativo, o pediatra cadastra pacientes, cria questionários personalizados e os envia aos responsáveis por um link seguro. Os responsáveis respondem pelo navegador, sem precisar instalar nada nem criar conta, e as respostas voltam direto para o app do médico.

<!-- Adicione aqui de 3 a 4 prints das telas principais (login, lista de pacientes, criação de formulário, respostas) -->
<p align="center">
  <img src="docs/screenshots/tela-login.jpg" width="200" alt="Tela de login" />
  <img src="docs/screenshots/tela-paciente.jpg" width="200" alt="Lista de pacientes" />
  <img src="docs/screenshots/tela-criacao-formulario.jpg" width="200" alt="Criação de formulário" />
  <img src="docs/screenshots/tela-web.jpeg" width="200" alt="Formulário respondido pelo responsável" />
</p>

---

## 💡 O problema

Entre uma consulta e outra, o pediatra perde contato com a evolução da criança. As informações costumam chegar por mensagens soltas no WhatsApp ou ficam esperando a próxima consulta. O Pediatra App organiza esse acompanhamento: o médico decide quais perguntas fazer, envia para a família e recebe respostas estruturadas, guardadas no histórico de cada paciente.

## ✨ Funcionalidades

**Para o pediatra (app mobile)**
- Cadastro e login com CRM, e-mail e senha
- Cadastro de pacientes com data de nascimento, peso, altura e dados do responsável
- Criação de formulários personalizados com perguntas de vários tipos: **texto, número, sim/não, data e múltipla escolha**, com opção de marcar como obrigatória e definir a ordem
- Geração de **link público** e compartilhamento direto pelo WhatsApp ou outros apps, com mensagem personalizada para o responsável
- Controle do ciclo de vida do formulário: **Rascunho → Enviado → Respondido → Encerrado** (com opção de reabrir e de gerar um novo link)
- Consulta das respostas recebidas de cada formulário

**Para o responsável (formulário web)**
- Acesso pelo link, sem cadastro e sem instalar nada
- Validação em tempo real dos campos obrigatórios e numéricos
- Envio das respostas direto para o pediatra

## 🏗️ Arquitetura

O projeto é um monorepo com três aplicações:

```mermaid
flowchart LR
    A["📱 App mobile<br/>(pediatra)<br/>React Native + Expo"] -- "REST + JWT" --> B["⚙️ API<br/>NestJS + Prisma"]
    C["🌐 Formulário web<br/>(responsável)<br/>React + Vite"] -- "REST público<br/>(token)" --> B
    B --> D[("🐘 PostgreSQL")]
```

```
pediatra-app/
├── backend/    # API REST em NestJS (autenticação, pacientes, formulários, respostas)
├── mobile/     # App do pediatra em React Native com Expo Router
└── web-form/   # Página onde o responsável responde o formulário
```

### Modelo de dados

```mermaid
erDiagram
    USER ||--o{ PATIENT : "acompanha"
    PATIENT ||--o{ FORM : "recebe"
    FORM ||--o{ QUESTION : "contém"
    FORM ||--o{ FORM_RESPONSE : "recebe"
    FORM_RESPONSE ||--o{ ANSWER : "agrupa"
    QUESTION ||--o{ ANSWER : "é respondida em"
```

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| **Mobile** | React Native, Expo, Expo Router, TypeScript |
| **Back-end** | Node.js, NestJS, TypeScript, Prisma ORM, Passport + JWT, bcrypt |
| **Banco de dados** | PostgreSQL |
| **Formulário web** | React, Vite, TypeScript |
| **Qualidade** | Jest (testes unitários), ESLint, Prettier, Oxlint |

## 🔐 Destaques técnicos

- **Autenticação com JWT** e senhas armazenadas com hash bcrypt.
- **Isolamento de dados por pediatra:** toda operação confere se o paciente ou formulário pertence ao médico autenticado antes de executar.
- **Links públicos com token único:** o responsável acessa só aquele formulário, e o link funciona apenas enquanto o formulário estiver *Enviado* ou *Respondido*.
- **Validação em duas camadas:** o formulário web avisa o responsável na hora, e a API repete todas as validações (campos obrigatórios e tipo de cada resposta).
- **Banco versionado** com migrations do Prisma e tratamento centralizado de erros do banco por meio de um *exception filter* global.

## 📡 Principais endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/auth/register` · `/auth/login` | Cadastro e login do pediatra |
| `GET/POST/PATCH/DELETE` | `/patients` | CRUD de pacientes |
| `GET/POST/PATCH/DELETE` | `/forms` | CRUD de formulários |
| `GET/POST/PATCH/DELETE` | `/forms/:id/questions` | Perguntas do formulário |
| `POST` | `/forms/:id/public-link` | Gera o link público |
| `POST` | `/forms/:id/close` · `/forms/:id/reopen` | Encerra ou reabre o formulário |
| `GET` | `/forms/:id/responses` | Lista as respostas recebidas |
| `GET` | `/public/forms/:token` | Formulário público (responsável) |
| `POST` | `/public/forms/:token/responses` | Envio das respostas (responsável) |

## 🚀 Como rodar localmente

### Pré-requisitos
- Node.js 20 ou superior
- PostgreSQL
- App **Expo Go** no celular, ou um emulador Android/iOS

### 1. Back-end

```bash
cd backend
npm install
```

Crie o arquivo `backend/.env`:

```env
DATABASE_URL="postgresql://usuario:senha@localhost:5432/pediatra"
JWT_SECRET="uma-chave-secreta"
PUBLIC_FORM_URL="http://localhost:5173/formulario"
PORT=3000
```

Rode as migrations e inicie a API:

```bash
npx prisma migrate dev
npm run start:dev
```

### 2. Formulário web

```bash
cd web-form
npm install
npm run dev        # http://localhost:5173
```

> Opcional: defina `VITE_API_URL` em `web-form/.env` se a API não estiver em `http://localhost:3000`.

### 3. App mobile

```bash
cd mobile
npm install
npx expo start
```

Escaneie o QR Code com o Expo Go. O app detecta sozinho o IP do computador onde a API está rodando. Se precisar, defina `EXPO_PUBLIC_API_URL=http://SEU_IP:3000` em `mobile/.env`.

### Testes

```bash
cd backend
npm run test
```

## 👤 Autor

**Gustavo Leal**
[LinkedIn](https://www.linkedin.com/in/gustavo-leal-7222b0261/) · [GitHub](https://github.com/GustavoVRLeal)
