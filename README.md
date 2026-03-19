# 🏘️ Plataforma Comunidade — MVP

Plataforma fullstack de comunidade desenvolvida como MVP da 
pós-graduação em Desenvolvimento Full Stack.

## 🏗️ Arquitetura

Três serviços independentes que se comunicam via HTTP:

| Serviço | Tecnologia | Repositório |
|---------|-----------|-------------|
| Backend API | Python · Flask · SQLAlchemy · Docker | [comunidade-api](https://github.com/TatyDePaula/comunidade-api) |
| Frontend | React · JavaScript | [comunidade-frontend](https://github.com/TatyDePaula/comunidade-frontend) |
| Serviço de CEP | Python · ViaCEP | [comunidade-cep-service](https://github.com/TatyDePaula/comunidade-cep-service) |

## ✨ Funcionalidades

- Cadastro e autenticação de usuários com Flask-Login
- Perfil com foto, endereço com preenchimento automático via CEP
- Publicação e gerenciamento de posts na comunidade
- Interface React consumindo API REST
- Containerização com Docker

## 🧱 Stack completa

**Backend:** Python · Flask · SQLAlchemy · Flask-Login · 
Flask-Bcrypt · Flask-CORS · SQLite  
**Frontend:** React · JavaScript  
**Infraestrutura:** Docker · Git · GitHub Actions  
**Integrações:** ViaCEP API  
**Certificação:** AWS Cloud Practitioner ☁️

## 🚀 Como rodar cada serviço

### Backend
```bash
git clone https://github.com/TatyDePaula/comunidade-api
cd comunidade-api
docker build -t comunidade-api .
docker run -p 5000:5000 comunidade-api
```

### Frontend
```bash
git clone https://github.com/TatyDePaula/comunidade-frontend
cd comunidade-frontend
npm install
npm start
```

### Serviço de CEP
```bash
git clone https://github.com/TatyDePaula/comunidade-cep-service
cd comunidade-cep-service
pip install -r requirements.txt
python main.py
```

## 👩‍💻 Autora

**Tatiane de Paula**  
Dev Full Stack Python · AWS Cloud Practitioner  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tatiane-blue?logo=linkedin)](https://linkedin.com/in/seu-perfil)
[![GitHub](https://img.shields.io/badge/GitHub-TatyDePaula-black?logo=github)](https://github.com/TatyDePaula)