# API de Qualidade Ambiental - Backend

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.4+-orange.svg)
![Railway](https://img.shields.io/badge/Deploy-Railway-purple.svg)

Bem-vindo à Wiki da API de Qualidade Ambiental!

- [[Instalação]]
- [[Endpoints da API]]
- [[Testando a API]]
- [[Sobre o Modelo]]
- [[Cálculo de Riscos Ambientais]]
- [[Deploy]]
- [[Contribuidores]]

API REST para predição de qualidade do ar utilizando Machine Learning. Este projeto é o backend da aplicação [IA Ambiental](https://ia-ambiental.vercel.app), desenvolvida como parte do Desafio Final de Aprendizagem de Máquina.

## Links Importantes

- **API em Produção**: https://web-production-b320.up.railway.app
- **Documentação (Swagger)**: https://web-production-b320.up.railway.app/docs
- **Frontend**: https://ia-ambiental.vercel.app ([Repositório](https://github.com/emanoelsp/ia-ambiental))
- **API Externa**: [OpenWeatherMap](https://openweathermap.org/api)

## Arquitetura

![Diagrama de Arquitetura](h)

# Instalação

## Pré-requisitos
- Python 3.10+
- pip

## 1. Clone o repositório
```bash
git clone https://github.com/RoseBorges44/Qualidade_Ambiental.git
cd Qualidade_Ambiental
```
## 2. Instale as dependências
```bash
pip install -r requirements.txt
````
## 3. Execute a aplicação
```bash
python app.py
Ou com uvicorn:
uvicorn app:app --reload --host 0.0.0.0 --port 8000
````
## 4. Acesse a documentação

    - Swagger UI: http://localhost:8000/docs
    - ReDoc: http://localhost:8000/redoc 
    
# Endpoints da API  
  
## Health Check  
```  
GET /  
```
Verifica o status da API e carregamento do modelo.

Resposta:
```
{
  "ok": true,
  "model_loaded": true,
  "model_path": "models/model.pkl",
  "version": "1.0.0"
}
````
