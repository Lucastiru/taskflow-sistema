# Manual de Instalação - TaskFlow

## Requisitos do Sistema

### Ambiente de Desenvolvimento
- **Python**: 3.8 ou superior
- **Node.js**: 18.0 ou superior
- **npm/pnpm**: Gerenciador de pacotes
- **Git**: Para controle de versão

### Dependências Python
```
Flask==2.3.3
Flask-SQLAlchemy==3.0.5
Flask-CORS==4.0.0
Flask-JWT-Extended==4.5.2
Werkzeug==2.3.7
```

### Dependências Node.js
```
React 18
Vite 6
Tailwind CSS
shadcn/ui
Recharts
Lucide React
```

## Instalação Local

### 1. Clonando o Projeto
```bash
# Clone os arquivos do sistema
git clone <repository-url>
cd task-management-system
```

### 2. Configuração do Backend (Flask)
```bash
# Navegue para a pasta do backend
cd task_management_system

# Crie ambiente virtual
python -m venv venv

# Ative o ambiente virtual
# Linux/Mac:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Instale dependências
pip install -r requirements.txt

# Execute o servidor
python src/main.py
```

O backend estará disponível em: `http://localhost:5000`

### 3. Configuração do Frontend (React)
```bash
# Em um novo terminal, navegue para a pasta do frontend
cd task-management-frontend

# Instale dependências
pnpm install

# Execute o servidor de desenvolvimento
pnpm run dev --host
```

O frontend estará disponível em: `http://localhost:5173`

### 4. Build de Produção
```bash
# Gere o build otimizado
cd task-management-frontend
pnpm run build

# Copie arquivos para o Flask
cp -r dist/* ../task_management_system/src/static/
```

## Estrutura de Arquivos

```
task-management-system/
├── task_management_system/          # Backend Flask
│   ├── src/
│   │   ├── models/                  # Modelos de dados
│   │   │   ├── user.py
│   │   │   ├── task.py
│   │   │   ├── team.py
│   │   │   └── activity.py
│   │   ├── routes/                  # Rotas da API
│   │   │   ├── auth.py
│   │   │   └── tasks.py
│   │   ├── static/                  # Arquivos do frontend
│   │   ├── database.db              # Banco SQLite
│   │   └── main.py                  # Arquivo principal
│   ├── venv/                        # Ambiente virtual
│   └── requirements.txt             # Dependências Python
└── task-management-frontend/        # Frontend React
    ├── src/
    │   ├── components/              # Componentes React
    │   │   ├── Layout.jsx
    │   │   ├── Dashboard.jsx
    │   │   ├── TaskBoard.jsx
    │   │   └── Reports.jsx
    │   ├── assets/                  # Imagens e recursos
    │   ├── App.jsx                  # Componente principal
    │   └── main.jsx                 # Ponto de entrada
    ├── dist/                        # Build de produção
    ├── package.json                 # Dependências Node.js
    └── vite.config.js              # Configuração Vite
```

## Configuração de Banco de Dados

### SQLite (Desenvolvimento)
O sistema usa SQLite por padrão, que é criado automaticamente na primeira execução.

### PostgreSQL (Produção)
Para usar PostgreSQL em produção:

1. Instale PostgreSQL
2. Crie um banco de dados
3. Atualize a string de conexão em `main.py`:
```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://user:password@localhost/taskflow'
```

## Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
# Flask
FLASK_ENV=development
SECRET_KEY=sua-chave-secreta-aqui
JWT_SECRET_KEY=sua-jwt-chave-aqui

# Banco de Dados
DATABASE_URL=sqlite:///database.db

# CORS
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
```

## Deploy em Produção

### Usando Manus Platform
```bash
# Build do frontend
cd task-management-frontend
pnpm run build
cp -r dist/* ../task_management_system/src/static/

# Deploy do backend
cd ../task_management_system
# O sistema será deployado automaticamente
```

### Usando Docker
```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY task_management_system/ .
RUN pip install -r requirements.txt

EXPOSE 5000
CMD ["python", "src/main.py"]
```

### Usando Heroku
```bash
# Instale Heroku CLI
# Configure Procfile:
echo "web: python src/main.py" > Procfile

# Deploy
heroku create taskflow-app
git push heroku main
```

## Configurações de Segurança

### Produção
- Use HTTPS sempre
- Configure CORS adequadamente
- Use variáveis de ambiente para secrets
- Implemente rate limiting
- Configure logs de auditoria

### Backup
```bash
# Backup do banco SQLite
cp src/database.db backup/database_$(date +%Y%m%d).db

# Backup PostgreSQL
pg_dump taskflow > backup/taskflow_$(date +%Y%m%d).sql
```

## Troubleshooting

### Problemas Comuns

**Erro de CORS**
```python
# Adicione em main.py
from flask_cors import CORS
CORS(app, origins=['http://localhost:5173'])
```

**Erro de Dependências**
```bash
# Limpe cache e reinstale
rm -rf node_modules package-lock.json
npm install
```

**Erro de Banco**
```python
# Recrie as tabelas
with app.app_context():
    db.drop_all()
    db.create_all()
```

### Logs e Monitoramento
```python
# Configure logging em main.py
import logging
logging.basicConfig(level=logging.INFO)
```

## Manutenção

### Atualizações
- Mantenha dependências atualizadas
- Faça backup antes de atualizações
- Teste em ambiente de desenvolvimento primeiro

### Performance
- Use Redis para cache em produção
- Configure CDN para assets estáticos
- Otimize queries do banco de dados

### Monitoramento
- Configure alertas de erro
- Monitore uso de recursos
- Acompanhe métricas de usuário

---

**Para suporte técnico, consulte a documentação completa ou entre em contato com a equipe de desenvolvimento.**

