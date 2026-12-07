# 🌱 AgroBot

Assistente de agronomia com inteligência artificial para o campo brasileiro.

O AgroBot tira dúvidas técnicas sobre **solo, fitossanidade, irrigação e adubação**, analisa **fotos da lavoura** e gera **laudos em PDF e Word**. O histórico de cada consulta fica salvo na conta do usuário.

> 🔗 **Demo:** _adicione aqui a URL do deploy_

---

## ✨ Funcionalidades

- 💬 **Chat com IA em tempo real** (streaming), especializado em agronomia tropical, com troca automática de modelo quando o limite do Groq é atingido
- 📷 **Análise de imagens**: até 4 fotos (JPEG, PNG ou WebP) por mensagem
- 🗂️ **Histórico de conversas** salvo no PostgreSQL, separado por usuário
- 📄 **Exportação** da resposta em laudo PDF ou Word, e da conversa inteira em `.txt` ou `.md`
- 🔐 **Contas** com cadastro por e-mail (código de confirmação) ou login com Google
- 🌎 **Preferências** de idioma (português, inglês ou espanhol) e de tamanho das respostas

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, Vite, React Router, marked + DOMPurify, jsPDF |
| Backend | Python, FastAPI, asyncpg, PyJWT, bcrypt, httpx |
| Banco de dados | PostgreSQL |
| Serviços | Groq (IA), Brevo (e-mail), Google OAuth (login) |
| Deploy | Railway |

---

## 📂 Estrutura do repositório

```text
agrobot-atualizado/
└── AGROBOT/
    ├── backend/     # API FastAPI (rotas de auth, chat e conversas) + testes com pytest
    ├── frontend/    # Aplicação React + Vite (landing, chat e política de privacidade)
    ├── docs/        # Guia de deploy no Railway e auditoria de segurança
    └── README.md    # Documentação técnica completa
```

---

## 🚀 Começando rápido

**Pré-requisitos:** Python 3.12+, Node 20+ e PostgreSQL.

```bash
git clone https://github.com/iarleymarques55-design/agrobot-atualizado.git
cd agrobot-atualizado/AGROBOT
```

**Backend**

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env              # preencha DATABASE_URL, JWT_SECRET e GROQ_API_KEY
uvicorn app.main:app --reload     # http://localhost:8000 (Swagger em /docs)
```

**Frontend** (em outro terminal)

```bash
cd frontend
npm install
npm run dev                       # http://localhost:5173
```

As tabelas do banco são criadas automaticamente na primeira execução. Sem a chave do Brevo, o código de verificação de e-mail aparece no terminal do backend (só em desenvolvimento).

---

## 📡 Principais rotas da API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/register` | Cadastro com e-mail e senha |
| `POST` | `/api/verify-email` | Confirma o código enviado por e-mail |
| `POST` | `/api/login` | Login com e-mail e senha |
| `POST` | `/api/google-auth-code` | Login com Google |
| `GET` / `PUT` | `/api/me` | Consulta e atualiza o perfil |
| `POST` | `/api/logout` | Encerra a sessão |
| `GET` / `POST` | `/api/conversations` | Lista e cria conversas |
| `DELETE` | `/api/conversations/{id}` | Apaga uma conversa |
| `GET` / `POST` | `/api/conversations/{id}/messages` | Lê e salva mensagens |
| `POST` | `/api/chat` | Envia uma pergunta e recebe a resposta em streaming |
| `GET` | `/health` | Verificação de saúde (usada no deploy) |

---

## 📚 Documentação

- [Documentação técnica completa](AGROBOT/README.md): arquitetura, variáveis de ambiente, testes e decisões técnicas
- [Deploy no Railway](AGROBOT/docs/DEPLOY_RAILWAY.md): banco, backend e frontend passo a passo
- [Auditoria de segurança](AGROBOT/docs/SECURITY_AUDIT.md)
- [Frontend](AGROBOT/frontend/README.md): scripts e organização das pastas

---

## ⚠️ Aviso

O AgroBot é uma ferramenta de apoio. As recomendações não substituem o receituário agronômico de um profissional habilitado.

---

## 👤 Autor

Desenvolvido por **Iarley Marques**.
