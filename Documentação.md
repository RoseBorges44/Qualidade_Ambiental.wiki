### Introdução
> Em um cenário onde a qualidade do ar impacta diretamente a saúde pública, o planejamento urbano e a resposta a emergências ambientais, transformar dados brutos em informação acionável é essencial. Esta API nasceu com esse propósito: oferecer, de forma simples e escalável, um serviço que coleta dados meteorológicos e de poluição, aplica engenharia de atributos e utiliza um modelo de Machine Learning para produzir uma classificação clara da qualidade do ar, acompanhada de sinais de risco ambientais. Ao integrar fontes confiáveis (OpenWeather) com um pipeline de inferência robusto (FastAPI + scikit-learn), o projeto busca reduzir a distância entre observação e decisão — seja para fins educacionais, prototipagem ou como base para soluções mais amplas.

## 🌍 API de Qualidade Ambiental - Backend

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

### 🔗 Links Importantes
- 🌐 API em Produção: `https://web-production-b320.up.railway.app`
- 📚 Documentação (Swagger): `https://web-production-b320.up.railway.app/docs`
- 🎨 Frontend: `https://ia-ambiental.vercel.app` (Repositório: `https://github.com/emanoelsp/ia-ambiental`)
- 🌤️ API Externa: OpenWeatherMap

## 📋 Sobre o Projeto
Esta API utiliza um modelo de `Random Forest` treinado para classificar a qualidade do ar em 5 categorias:

- 🟢 Muito Boa (0)
- 🟡 Boa (1)
- 🟠 Moderada (2)
- 🔴 Ruim (3)
- ⚫ Muito Ruim (4)

#### Resolvendo o Desafio com Machine Learning
> O coração do projeto é um classificador que transforma um conjunto de variáveis ambientais em um rótulo de qualidade do ar de fácil interpretação. Esse modelo, treinado com dados históricos e calibrado para priorizar estabilidade e interpretabilidade, atua como a camada de decisão do sistema. Ao receber entradas como temperatura, umidade e concentrações de poluentes (CO, NO2, SO2, O3), o modelo gera uma previsão numérica que é mapeada para uma escala qualitativa. Essa tradução é fundamental: reduz a complexidade técnica para usuários finais (ex.: equipes de saúde, gestores públicos, cidadãos), preservando a rastreabilidade de como a decisão foi produzida.

> Para além da predição, o pipeline realiza conversão de unidades (quando necessário), padroniza as features na ordem esperada pelo artefato de modelo e aplica engenharia de atributos para derivar sinais de risco (como chuva ácida, fumaça tóxica e efeito estufa). O resultado é uma resposta completa, combinando predição, contexto e fatores de risco que ajudam a orientar ações imediatas (ex.: alertas) e decisões estratégicas (ex.: políticas públicas ou medidas de mitigação).

### 🎯 Funcionalidades
- Predição por Variáveis: análise baseada em dados inseridos manualmente.
- Predição por Localização: coleta automática de dados meteorológicos via OpenWeatherMap.
- Cálculo de Riscos Ambientais: avaliação de chuva ácida, fumaça tóxica e efeito estufa.
- API RESTful: interface padronizada com documentação Swagger.

### 📊 Fluxos de Dados
1) Predição por Variáveis  
   `Usuario → Frontend → API (/predict/variaveis) → Modelo ML → Resultado`

2) Predição por Localização  
   `Usuario → Frontend → API (/predict/local) → OpenWeatherMap → Modelo ML → Resultado`

## 🚀 Instalação e Execução
Pré-requisitos:
- Python 3.10+
- `pip` ou `conda`

1) Clone o repositório
```bash
git clone <seu-repositorio>
cd Qualidade_Ambiental
```

2) Instale as dependências
```bash
pip install -r requirements.txt
```

3) Execute a aplicação
```bash
# Desenvolvimento
python app.py

# Ou com uvicorn para recarregamento automático
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

4) Acesse a documentação
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 📡 Endpoints da API

### 🏥 Health Check
```bash
GET /
```
Verifica o status da API e o carregamento do modelo.

Resposta:
```json
{
  "ok": true,
  "model_loaded": true,
  "model_path": "models/model.pkl",
  "version": "1.0.0"
}
```

### 🔬 Predição por Variáveis
```
POST /predict/variaveis
```
Body:
```json
{
  "Temperatura": 20.0,
  "Umidade": 65.0,
  "CO2": 400.0,
  "CO": 0.5,
  "Pressao_Atm": 1013.25,
  "NO2": 15.0,
  "SO2": 5.0,
  "O3": 80.0
}
```
Resposta:
```json
{
  "prediction": 1,
  "label": "Boa",
  "proba": [0.1, 0.7, 0.15, 0.05, 0.0]
}
```

### 🌍 Predição por Localização
```
POST /predict/local
```
Body:
```json
{
  "cidade": "Blumenau",
  "pais": "Brasil"
}
```
Resposta:
```json
{
  "cidade": "Blumenau",
  "pais": "Brasil",
  "coordenadas": {
    "lat": -26.9194,
    "lon": -49.0661
  },
  "dados_meteorologicos": {
    "temperatura": 22.5,
    "umidade": 78.0,
    "pressao": 1015.2
  },
  "dados_poluicao": {
    "co": 0.3,
    "no2": 12.4,
    "o3": 65.8,
    "so2": 3.2,
    "pm2_5": 8.1,
    "pm10": 15.3
  },
  "features_usadas": {
    "Temperatura": 22.5,
    "Umidade": 78.0,
    "CO2": 420.0,
    "CO": 0.3,
    "Pressao_Atm": 1015.2,
    "NO2": 12.4,
    "SO2": 3.2,
    "O3": 65.8
  },
  "riscos": {
    "chuva_acida": "Baixo",
    "fumaca_toxica": "Baixo",
    "efeito_estufa": "Moderado"
  },
  "qualidade_ambiental": {
    "prediction": 1,
    "label": "Boa"
  }
}
```

## 🧪 Testando a API

1) Interface Swagger (Recomendado)
```
Acesse /docs para uma interface visual completa e interativa.
```

2) cURL  
Health Check
```bash
curl https://web-production-b320.up.railway.app/
```

Predição por variáveis
```bash
curl -X POST "https://web-production-b320.up.railway.app/predict/variaveis" \
 -H "Content-Type: application/json" \
 -d '{"Temperatura":20,"Umidade":65,"CO2":400,"CO":0.5,"Pressao_Atm":1013,"NO2":15,"SO2":5,"O3":80}'
```

Predição por local
```bash
curl -X POST "https://web-production-b320.up.railway.app/predict/local" \
 -H "Content-Type: application/json" \
 -d '{"cidade":"Blumenau","pais":"Brasil"}'
```

2) Python
```python
import requests
import json

# Teste básico
response = requests.get("https://web-production-b320.up.railway.app/")
print(response.json())

# Predição por variáveis
data = {
    "Temperatura": 20,
    "Umidade": 65,
    "CO2": 400,
    "CO": 0.5,
    "Pressao_Atm": 1013,
    "NO2": 15,
    "SO2": 5,
    "O3": 80
}
response = requests.post(
    "https://web-production-b320.up.railway.app/predict/variaveis",
    json=data
)
print(response.json())
```

## 📁 Estrutura do Projeto
```text
Qualidade_Ambiental/
├── src/
│   ├── predict.py              # Funções de predição
│   ├── feature_engineering.py  # Cálculo de riscos ambientais
│   └── __init__.py
├── models/
│   └── model.pkl               # Modelo treinado
├── notebooks/
│   └── *.ipynb                 # Notebooks de desenvolvimento
├── app.py                      # Aplicação FastAPI principal
├── requirements.txt            # Dependências Python
├── README.md                   # Este arquivo
└── test_*.py                   # Scripts de teste
```

## 🔧 Tecnologias Utilizadas
- FastAPI - Framework web moderno e rápido  
- Scikit-learn - Biblioteca de Machine Learning  
- Pandas - Manipulação de dados  
- NumPy - Computação numérica  
- Requests - Cliente HTTP  
- Uvicorn - Servidor ASGI  
- Railway - Plataforma de deploy

## 🤖 Sobre o Modelo
Características
- Algoritmo: Random Forest Classifier  
- Features: 8 variáveis ambientais  
- Classes: 5 níveis de qualidade do ar  
- Pré-processamento: ColumnTransformer com normalização

Features Utilizadas
- Temperatura (°C)  
- Umidade (%)  
- CO2 (ppm)  
- CO (mg/m³)  
- Pressão Atmosférica (hPa)  
- NO2 (µg/m³)  
- SO2 (µg/m³)  
- O3 (µg/m³)

## 🌱 Cálculo de Riscos Ambientais
A API também calcula riscos específicos baseados nos poluentes:

🌧️ Risco de Chuva Ácida  
Baseado nos níveis de SO2 e NO2:
- Baixo: SO2 < 20 e NO2 < 40  
- Moderado: Valores intermediários  
- Alto: SO2 ≥ 50 ou NO2 ≥ 80

💨 Fumaça Tóxica  
Baseado nos níveis de CO:
- Baixo: CO < 10  
- Moderado: 10 ≤ CO < 30  
- Alto: CO ≥ 30

🌡️ Efeito Estufa  
Baseado nos níveis de CO2:
- Baixo: CO2 < 400  
- Moderado: 400 ≤ CO2 < 450  
- Alto: CO2 ≥ 450

## 🚀 Deploy
### Fluxo de entrega contínua com GitHub e Railway 
O ciclo de entrega foi desenhado para transformar alterações de código em serviços disponíveis com rapidez e segurança. Tudo começa no repositório GitHub, onde o código-fonte é versionado — desde a aplicação (`app.py`) e os módulos de negócio (`src/`) até o artefato de modelo (`models/model.pkl`) e as dependências (`requirements.txt`).

Quando uma mudança é aprovada e enviada para a branch principal, o Railway assume o controle: conecta-se ao repositório, cria um ambiente com Python 3.10, instala as dependências definidas e inicia o serviço com o comando de execução padronizado:
```
uvicorn app:app --host 0.0.0.0 --port $PORT
```
Nesse momento, variáveis de ambiente entram em cena para segredos e configurações: a chave `OPENWEATHER_API_KEY` autoriza o consumo dos dados externos; `MODEL_PATH` e (opcional) `CLASSES_PATH` orientam o carregamento do modelo e dos rótulos; `ALLOW_ORIGINS` controla o CORS. Ao subir, a API valida o artefato de modelo, registra logs de inicialização e expõe endpoints de observabilidade (`/` e `/health`) para verificação de disponibilidade.

O Railway centraliza logs de build e runtime, facilitando diagnósticos em caso de falhas (ex.: indisponibilidade da API externa, erros de configuração ou falta de artefatos). Em cenários de incidentes, é possível realizar rollback de forma rápida, retornando a uma versão anterior estável. Esse fluxo — GitHub como fonte da verdade, Railway como orquestrador de ambientes — garante previsibilidade, repetibilidade e uma experiência contínua de entrega.

Configurações de produção típicas:
- Variáveis: `PORT` (do Railway), `PYTHON_VERSION=3.10`, `OPENWEATHER_API_KEY`, `MODEL_PATH`, `CLASSES_PATH` (opcional), `ALLOW_ORIGINS`, `DEFAULT_CO2_PPM`.
- Observabilidade: uso de `/` e `/health` para liveness e verificações de modelo; logs estruturados recomendados.
- Segurança: segredos exclusivamente via variáveis de ambiente, nunca versionados no repositório.

## 🤝 Integração com Frontend
Esta API foi desenvolvida para integrar com o frontend IA Ambiental, construído em Next.js. A comunicação acontece através de requisições HTTP para os endpoints documentados.

## ⚠️ Limitações e Considerações
- Dados Educacionais: projeto destinado principalmente a fins educacionais.  
- Dependências externas: sujeito à disponibilidade e latência da OpenWeather.  
- Rate Limiting: respeita limites de uso da API externa.  
- Generalização do modelo: treinado em conjunto específico; pode não cobrir cenários extremos.

## 📄 Licença
Este projeto é destinado exclusivamente para fins educacionais como parte do Desafio Final de Aprendizagem de Máquina.

## 👥 Contribuidores
    Julio Cesar Lümke
    Emanoel Spanhol
    Andreia Nunes Gonçalves
    Rosemeri Janiski Bida De Oliveira Borges

## Frontend
`https://github.com/emanoelsp/ia-ambiental` — IA Ambiental.