
# 🚀 AI Trading Microservices Platform

Plataforma de **trading automatizado baseada em microservices** que gera estratégias com IA, testa estratégias e executa operações.

Este projeto demonstra **arquitetura distribuída moderna**, usando tecnologias comuns em fintechs e empresas Big Tech.

---

# 🧠 Arquitetura

Arquitetura baseada em **Microservices + API Gateway**.

```
                ┌────────────────────┐
                │     API Gateway    │
                └─────────┬──────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   Auth Service     Strategy Service   Market Data
        │                 │                 │
        └──────────────┬──┴──┬─────────────┘
                       │     │
                     Redis  Kafka
                       │
                    Postgres
```

---

# ⚙️ Tecnologias

### Backend
- Python
- FastAPI
- Microservices architecture

### Infraestrutura
- Docker
- Docker Compose
- Kafka
- Redis
- PostgreSQL

### Arquitetura
- Event Driven Architecture
- API Gateway
- Service Isolation

---

# 📁 Estrutura do Projeto

```
ai-trading-platform
│
├── docker-compose.yml
│
├── gateway
│   ├── Dockerfile
│   └── main.py
│
├── services
│   ├── auth-service
│   │   ├── Dockerfile
│   │   └── main.py
│   │
│   ├── strategy-service
│   │   ├── Dockerfile
│   │   └── main.py
│   │
│   └── market-data-service
│       ├── Dockerfile
│       └── main.py
```

---

# 🚀 Como Rodar o Projeto

### 1️⃣ Clonar repositório

```
git clone https://github.com/seu-usuario/ai-trading-platform.git
```

### 2️⃣ Entrar na pasta

```
cd ai-trading-platform
```

### 3️⃣ Rodar com Docker

```
docker compose up --build
```

---

# 🌐 Endpoints

### Gateway

```
http://localhost:8000
```

### Login

```
GET /login
```

Retorna um token de autenticação de exemplo.

---

### Gerar Estratégia

```
GET /strategy
```

Exemplo de resposta:

```json
{
 "strategy": "Momentum Strategy",
 "confidence": 0.91
}
```

---

### Market Data

```
GET /price
```

Exemplo:

```json
{
 "symbol": "BTCUSDT",
 "price": 43250
}
```

---

# 🔥 Features

- Microservices architecture
- API Gateway
- Strategy generation service
- Market data simulation
- Docker orchestration
- Service isolation
- Ready for Kafka event streaming

---

# 🔒 Melhorias Futuras

- JWT authentication real
- Event streaming com Kafka
- Strategy AI com PyTorch
- Backtesting engine
- Trading execution service
- Kubernetes deployment
- Observability com Prometheus + Grafana

---

# 📈 Roadmap

### v1
- microservices básicos
- gateway
- strategy generator

### v2
- event streaming
- backtesting

### v3
- AI trading engine

---

# 🤝 Contribuição

Pull requests são bem-vindos.

1. Fork o projeto
2. Crie sua branch
3. Commit suas mudanças
4. Abra um Pull Request

---

# 📜 Licença

MIT License

---

# ⭐ Objetivo do Projeto

Este projeto demonstra:

- arquitetura de microservices
- sistemas distribuídos
- DevOps
- sistemas de trading automatizado
