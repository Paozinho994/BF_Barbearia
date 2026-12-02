# 💈 BF Barbearia - Smart SaaS Scheduling & Autonomous Spot-Recovery System
 
🌐 **Live Application URL:** [https://bf-barbearia.onrender.com/](https://bf-barbearia.onrender.com/)

SaaS de marcações para barbearia que automatiza o agendamento online, envia lembretes diários via WhatsApp e recupera vagas canceladas em tempo real através do motor **Caça-Vagas**.

Funciona via integração direta com a **Evolution API** (WhatsApp não-oficial), com custo zero de mensagens — sem recorrer à WhatsApp Business API oficial.

---

## 🚀 Core Features & Advanced Algorithms

### 1. Motor Caça-Vagas (Spot-Recovery)
Quando uma marcação é cancelada (pelo cliente ou pelo painel admin), o motor centralizado:
* Procura cronologicamente clientes com marcação no **mesmo horário e barbeiro** em datas futuras.
* Envia convite de antecipação via WhatsApp com janela de resposta de **30 minutos**.
* Gere a máquina de estados: `ativo` → `cancelado`/`vaga_reservada` → `em_proposta` → `ativo` / `recusado_ciclo`.
* **Reserva a vaga durante a proposta**: o slot cancelado fica `vaga_reservada` e **não pode ser marcado** no site até o cliente prioritário decidir (SIM/NÃO/timeout).
* Em caso de aceitação, o cliente é movido para a vaga exata (`vaga_alvo_id`) e os tokens de cancelamento são trocados — o link de self-service continua funcional.
* Regras de silêncio: convites congelados entre as **22h–08h** e vagas a menos de **30 minutos** não disparam convites.
* Auditoria financeira: cada recuperação é registada em `historico_caca_vagas`.

### 2. Self-Service do Cliente
O link tokenizado (`/cancelar_vaga/<token>`) permite ao cliente, sem login:
* **Ver** os detalhes da marcação.
* **Reagendar** — novo dia/barbeiro/hora com disponibilidade em tempo real.
* **Cancelar** — dispara o motor Caça-Vagas.

### 3. Anti-Overbooking (Race Condition Safe)
* **Índice único parcial** na BD: `UNIQUE (data, hora, barbeiro) WHERE status IN ('ativo','em_proposta','vaga_reservada')` — a base de dados decide atomicamente quem ganha o slot.
* `IntegrityError` tratado nos 3 pontos de escrita (online, manual, reagendamento) → erro amigável.
* `with_for_update()` na confirmação Caça-Vagas para transações concorrentes.

### 4. Passwordless Tokenized Cancellations
* Cancellations são autorizadas via tokens criptográficos (`secrets.token_urlsafe(16)`) — sem logins de cliente e sem vulnerabilidades de ID scraping.

### 5. Smart Calendar Engine & Load Balancing
* **Time-Gated Guard**: impede marcações no passado e valida dias fechados (Seg/DOM) server-side.
* **Workload Balancer**: distribui marcações entre barbeiros quando o cliente escolhe "Qualquer um".

### 6. Painel Admin & Lembretes
* Dashboard diário, marcação manual (telefone/balcão) e relatório de faturação recuperada.
* APScheduler envia lembretes WhatsApp às **08:00** para as marcações do dia.

---

## 🛠️ Technological Stack

* **Backend & Business Logic**: Python (Flask via the *Application Factory* design pattern)
* **Database Layer**: PostgreSQL (Render, produção) / SQLite (dev e testes) via Flask-SQLAlchemy
* **Async Engine**: APScheduler (`BackgroundScheduler`) — lembretes diários + timeouts Caça-Vagas
* **Messaging Middleware**: Evolution API v2 (Node.js / Express)
* **Frontend**: HTML5, CSS3, Vanilla JavaScript (Fetch API)
* **Tests**: pytest — 70 testes unitários com BD SQLite temporária e WhatsApp mockado

---

## 📦 Project Structure

```
BF_Barbearia/
├── app.py                  # Entry point
├── src/
│   ├── __init__.py         # create_app() factory, scheduler, blueprints
│   ├── constants.py        # Horários, barbeiros, preços, status, regras Caça-Vagas
│   ├── models.py           # Agendamentos + HistoricoCacaVagas (índice único de slot)
│   ├── services/
│   │   ├── agendamentos.py # Lógica de negócio (marcação, Caça-Vagas, webhook)
│   │   ├── whatsapp.py     # Evolution API client + templates de mensagem
│   │   └── lembretes.py    # Rotina diária 08:00
│   ├── rotas/
│   │   ├── cliente.py      # Rotas públicas (/, /agendar, /cancelar_vaga, webhook)
│   │   └── admin.py        # Painel admin (/admin)
│   └── templates/          # Jinja2 (cliente + admin)
└── tests/
    ├── conftest.py         # Fixtures (app de teste, BD temporária, WhatsApp mock)
    └── test_services.py    # Testes unitários
```

---

## 🔧 Local Environment Installation

### 1. Prerequisites
*   Python 3.10+
*   Node.js v20+

### 2. Setup the Flask Backend
```bash
# Clone the repository
git clone <repo-url>
cd BF_Barbearia/BF_Barbearia

# Virtual environment (fica um nível acima, fora do repo)
python -m venv ../.venv
source ../.venv/bin/activate

# Install required dependencies
pip install -r requirements.txt
```

### 3. Environment Configuration
Create a `.env` file in `~/BF_Barbearia/` (um nível acima do repo):
```env
# Flask Core
FLASK_SECRET_KEY=your_secure_session_key_here
FLASK_DEBUG=0

# Database
DATABASE_URL=postgresql://user:password@host:port/dbname

# Evolution API (WhatsApp)
EVOLUTION_API_URL=http://localhost:8080
EVOLUTION_API_KEY=your_shared_evolution_api_key

# Public URLs & Webhook
WEBHOOK_TOKEN=your_secure_hmac_handshake_token

# Admin Panel
ADMIN_USER=admin
SENHA=your_admin_password
URL_PUBLICO_SaaS=https://bf-barbearia.onrender.com
```

### 4. Run & Test
```bash
python app.py              # http://127.0.0.1:5000
python -m pytest tests/ -v # suite de testes
```

---

## 🗄️ Database Notes

O schema é criado via `db.create_all()` no arranque — **não há migrations automáticas**. Alterações de schema em produção exigem SQL manual. Migrações já aplicadas no Render:

```sql
-- Ligação cliente→vaga (Caça-Vagas)
ALTER TABLE agendamentos ADD COLUMN IF NOT EXISTS vaga_alvo_id INTEGER;

-- Índice único anti-overbooking (obrigatório em produção)
CREATE UNIQUE INDEX IF NOT EXISTS uq_slot_ocupado
ON agendamentos (data, hora, barbeiro)
WHERE status IN ('ativo', 'em_proposta', 'vaga_reservada');
```

---

## 🔐 Implemented Security Measures (Audit Compliance)

The architecture strictly complies with standard web vulnerability mitigation practices:
* **XSS Eradication**: Todo o output passa por templates Jinja2 com auto-escape.
* **Timing Attack Hardening**: Webhook validado via `hmac.compare_digest`.
* **CSRF Mitigation**: Flask-WTF em todos os formulários.
* **Cookie Isolation**: `HttpOnly=True`, `Secure=True`, `SameSite='Lax'`.
* **Webhook Signature Validation**: `/webhook/confirmar-antecipacao` rejeita tokens inválidos.
* **Validação server-side**: datas, dias fechados, telefones e lotação são sempre revalidados no backend.

---

## 📄 License

This software ecosystem is open-source, licensed under the **MIT License**.