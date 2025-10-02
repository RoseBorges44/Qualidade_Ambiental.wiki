# Projeto: IA Ambiental - Previsão de Qualidade do Ar**

Esta Wiki serve como a documentação central para a solução **IA Ambiental**, um projeto de Machine Learning para predição da qualidade do ar. Ela abrange a arquitetura, o modelo de ML, a API de backend, a interface de frontend e os guias de instalação e uso.

### **Sumário**

1.  [[Introdução](https://www.google.com/search?q=%231-introdu%C3%A7%C3%A3o&authuser=1)](https://www.google.com/search?q=%231-introdu%C3%A7%C3%A3o)
2.  [[Links Importantes](https://www.google.com/search?q=%232-links-importantes&authuser=1)](https://www.google.com/search?q=%232-links-importantes)
3.  [[Arquitetura da Solução e Fluxo de Dados](https://www.google.com/search?q=%233-arquitetura-da-solu%C3%A7%C3%A3o-e-fluxo-de-dados&authuser=1)](https://www.google.com/search?q=%233-arquitetura-da-solu%C3%A7%C3%A3o-e-fluxo-de-dados)
4.  [[O Modelo de Machine Learning](https://www.google.com/search?q=%234-o-modelo-de-machine-learning&authuser=1)](https://www.google.com/search?q=%234-o-modelo-de-machine-learning)
5.  [[Guia de Instalação e Execução Local](https://www.google.com/search?q=%235-guia-de-instala%C3%A7%C3%A3o-e-execu%C3%A7%C3%A3o-local&authuser=1)](https://www.google.com/search?q=%235-guia-de-instala%C3%A7%C3%A3o-e-execu%C3%A7%C3%A3o-local)
      * [[5.1. Backend (API de Predição)](https://www.google.com/search?q=%2351-backend-api-de-predi%C3%A7%C3%A3o---pythonfastapi&authuser=1)](https://www.google.com/search?q=%2351-backend-api-de-predi%C3%A7%C3%A3o---pythonfastapi)
      * [[5.2. Frontend (Interface do Usuário)](https://www.google.com/search?q=%2352-frontend-interface-do-usu%C3%A1rio---typescriptnextjs&authuser=1)](https://www.google.com/search?q=%2352-frontend-interface-do-usu%C3%A1rio---typescriptnextjs)
6.  [[Guia da API: Endpoints](https://www.google.com/search?q=%236-guia-da-api-endpoints&authuser=1)](https://www.google.com/search?q=%236-guia-da-api-endpoints)
7.  [[Testando a API](https://www.google.com/search?q=%237-testando-a-api&authuser=1)](https://www.google.com/search?q=%237-testando-a-api)
8.  [[Tecnologias Utilizadas](https://www.google.com/search?q=%238-tecnologias-utilizadas&authuser=1)](https://www.google.com/search?q=%238-tecnologias-utilizadas)
9.  [[Estrutura do Projeto (Backend)](https://www.google.com/search?q=%239-estrutura-do-projeto-backend&authuser=1)](https://www.google.com/search?q=%239-estrutura-do-projeto-backend)
10. [[Deploy e Entrega Contínua](https://www.google.com/search?q=%2310-deploy-e-entrega-cont%C3%ADnua&authuser=1)](https://www.google.com/search?q=%2310-deploy-e-entrega-cont%C3%ADnua)
11. [[Limitações e Considerações](https://www.google.com/search?q=%2311-limita%C3%A7%C3%B5es-e-considera%C3%A7%C3%B5es&authuser=1)](https://www.google.com/search?q=%2311-limita%C3%A7%C3%B5es-e-considera%C3%A7%C3%B5es)
12. [[Licença](https://www.google.com/search?q=%2312-licen%C3%A7a&authuser=1)](https://www.google.com/search?q=%2312-licen%C3%A7a)
13. [[Contribuidores](https://www.google.com/search?q=%2313-contribuidores&authuser=1)](https://www.google.com/search?q=%2313-contribuidores)

-----

## **1. Introdução**

Em um cenário onde a qualidade do ar impacta diretamente a saúde pública, o planejamento urbano e a resposta a emergências ambientais, transformar dados brutos em informação acionável é essencial. Esta solução nasceu com esse propósito: oferecer, de forma simples e escalável, um serviço que coleta dados meteorológicos e de poluição, aplica engenharia de atributos e utiliza um modelo de Machine Learning para produzir uma classificação clara da qualidade do ar, acompanhada de sinais de risco ambientais.

Ao integrar fontes confiáveis (OpenWeather) com um pipeline de inferência robusto (FastAPI + scikit-learn), o projeto busca reduzir a distância entre observação e decisão — seja para fins educacionais, prototipagem ou como base para soluções mais amplas.

-----

## **2. Links Importantes**

  * 🌐 **API em Produção:** [https://web-production-b320.up.railway.app/](https://web-production-b320.up.railway.app)
  * 📚 **Documentação da API (Swagger):** [https://web-production-b320.up.railway.app/docs](https://web-production-b320.up.railway.app/docs)
  * 🎨 **Aplicação Frontend:** [[https://ia-ambiental.vercel.app/solucao](https://www.google.com/search?q=https://ia-ambiental.vercel.app/solucao&authuser=1)](https://www.google.com/search?q=https://ia-ambiental.vercel.app/solucao)
  * 📂 **Repositório do Frontend:** [https://github.com/emanoelsp/ia-ambiental](https://github.com/emanoelsp/ia-ambiental)
  * 🌤️ **API Externa Utilizada:** [[OpenWeatherMap](https://openweathermap.org/)](https://openweathermap.org/)

-----

## **3. Arquitetura da Solução e Fluxo de Dados**

A solução é composta por dois componentes principais:

1.  **Frontend (IA Ambiental):** Uma aplicação web construída em Next.js, responsável pela interface com o usuário.
2.  **Backend (API de Predição):** Uma API REST construída em Python com FastAPI, que hospeda o modelo de Machine Learning e orquestra a lógica de predição.

#### **Fluxos de Dados**

Existem dois fluxos principais na aplicação:

1.  **Predição por Variáveis Manuais:**

      * `Usuário` → `Frontend` → `API (/predict/variaveis)` → `Modelo ML` → `Resultado`
      * O usuário insere dados ambientais diretamente na interface, que são enviados à API para uma predição imediata.

2.  **Predição por Localização:**

      * `Usuário` → `Frontend` → `API (/predict/local)` → `OpenWeatherMap API` → `Modelo ML` → `Resultado`
      * O usuário informa uma cidade e país. O backend consulta a API da OpenWeatherMap para obter dados em tempo real, os processa e os envia ao modelo para predição.

-----

## **4. O Modelo de Machine Learning**

### **Resolvendo o Desafio com ML**

O coração do projeto é um classificador que transforma um conjunto de variáveis ambientais em um rótulo de qualidade do ar de fácil interpretação. O modelo, treinado com dados históricos, atua como a camada de decisão do sistema. Ele recebe entradas como temperatura, umidade e concentrações de poluentes e gera uma previsão numérica mapeada para uma escala qualitativa, reduzindo a complexidade para o usuário final.

### **Detalhes do Modelo**

  * **Algoritmo:** `Random Forest Classifier` (Scikit-learn)
  * **Features Utilizadas (8):**
      * Temperatura (°C)
      * Umidade (%)
      * CO2 (ppm)
      * CO (mg/m³)
      * Pressão Atmosférica (hPa)
      * NO2 (µg/m³)
      * SO2 (µg/m³)
      * O3 (µg/m³)
  * **Classes de Saída (5):**
      * `0`: 🟢 Muito Boa
      * `1`: 🟡 Boa
      * `2`: 🟠 Moderada
      * `3`: 🔴 Ruim
      * `4`: ⚫ Muito Ruim

### **Funcionalidades da API**

  * **Predição por Variáveis:** Análise baseada em dados inseridos manualmente.
  * **Predição por Localização:** Coleta automática de dados via OpenWeatherMap.
  * **Cálculo de Riscos Ambientais:** Avaliação de chuva ácida, fumaça tóxica e efeito estufa.
  * **API RESTful:** Interface padronizada com documentação interativa (Swagger UI).

### **Cálculo de Riscos Ambientais**

A API também calcula riscos específicos baseados nos poluentes:

  * 🌧️ **Risco de Chuva Ácida** (baseado em SO₂ e NO₂):
      * `Baixo`: SO₂ \< 20 e NO₂ \< 40
      * `Moderado`: Valores intermediários
      * `Alto`: SO₂ ≥ 50 ou NO₂ ≥ 80
  * 💨 **Fumaça Tóxica** (baseado em CO):
      * `Baixo`: CO \< 10 mg/m³
      * `Moderado`: 10 ≤ CO \< 30 mg/m³
      * `Alto`: CO ≥ 30 mg/m³
  * 🌡️ **Efeito Estufa** (baseado em CO₂):
      * `Baixo`: CO₂ \< 400 ppm
      * `Moderado`: 400 ≤ CO₂ \< 450 ppm
      * `Alto`: CO₂ ≥ 450 ppm

-----

## **5. Guia de Instalação e Execução Local**

Para executar a solução completa localmente, é necessário configurar tanto o backend quanto o frontend.

### **5.1. Backend (API de Predição - Python/FastAPI)**

  * **Pré-requisitos:**

      * Python 3.10+
      * `pip` ou `conda`
      * Git

  * **Passos:**

    1.  **Clone o repositório do backend:**
        ```bash
        git clone <url-do-repositorio-backend>
        cd <nome-do-repositorio-backend>
        ```
    2.  **Instale as dependências:**
        ```bash
        pip install -r requirements.txt
        ```
    3.  **Execute a aplicação:**
        ```bash
        # Para desenvolvimento com recarregamento automático
        uvicorn app:app --reload --host 0.0.0.0 --port 8000
        ```
    4.  **Acesse a documentação da API localmente:**
          * Swagger UI: [[http://localhost:8000/docs](https://www.google.com/search?q=http://localhost:8000/docs&authuser=1)](https://www.google.com/search?q=http://localhost:8000/docs)
          * ReDoc: [[http://localhost:8000/redoc](https://www.google.com/search?q=http://localhost:8000/redoc&authuser=1)](https://www.google.com/search?q=http://localhost:8000/redoc)

### **5.2. Frontend (Interface do Usuário - TypeScript/Next.js)**

  * **Pré-requisitos:**

      * Node.js
      * Git

  * **Passos:**

    1.  **Clone o repositório do frontend:**
        ```bash
        git clone https://github.com/emanoelsp/ia-ambiental.git
        ```
    2.  **Navegue até o diretório do projeto:**
        ```bash
        cd ia-ambiental 
        ```
    3.  **Instale as dependências:**
        ```bash
        npm install
        ```
    4.  **Execute o projeto localmente:**
        ```bash
        npm run dev
        ```
    5.  **Acesse a aplicação no seu navegador:**
          * [[http://localhost:3000](https://www.google.com/search?q=http://localhost:3000&authuser=1)](https://www.google.com/search?q=http://localhost:3000)

-----

## **6. Guia da API: Endpoints**

**Endereço base da API em produção:** `https://web-production-b320.up.railway.app`

### **`GET /` (Health Check)**

Verifica o status da API, a versão e se o modelo de ML foi carregado corretamente.

  * **Resposta de Sucesso (200 OK):**
    ```json
    {
      "ok": true,
      "model_loaded": true,
      "model_path": "models/model.pkl",
      "version": "1.0.0"
    }
    ```

### **`POST /predict/variaveis` (Predição por Variáveis)**

Realiza uma predição com base nos dados ambientais fornecidos no corpo da requisição.

  * **Corpo da Requisição (JSON):**
    ```json
    {
      "Temperatura": 20.0, "Umidade": 65.0, "CO2": 400.0,
      "CO": 0.5, "Pressao_Atm": 1013.25, "NO2": 15.0,
      "SO2": 5.0, "O3": 80.0
    }
    ```
  * **Resposta de Sucesso (200 OK):**
    ```json
    {
      "prediction": 1,
      "label": "Boa",
      "proba": [0.1, 0.7, 0.15, 0.05, 0.0]
    }
    ```

### **`POST /predict/local` (Predição por Localização)**

Realiza uma predição buscando dados de uma cidade e país específicos via OpenWeatherMap.

  * **Corpo da Requisição (JSON):**
    ```json
    {
      "cidade": "Blumenau",
      "pais": "Brasil"
    }
    ```
  * **Resposta de Sucesso (200 OK):**
    ```json
    {
      "cidade": "Blumenau", "pais": "Brasil",
      "coordenadas": { "lat": -26.9194, "lon": -49.0661 },
      "dados_meteorologicos": { "temperatura": 22.5, "umidade": 78.0, "pressao": 1015.2 },
      "dados_poluicao": { "co": 0.3, "no2": 12.4, "o3": 65.8, "so2": 3.2, "pm2_5": 8.1, "pm10": 15.3 },
      "features_usadas": { "Temperatura": 22.5, "Umidade": 78.0, "CO2": 420.0, "CO": 0.3, "Pressao_Atm": 1015.2, "NO2": 12.4, "SO2": 3.2, "O3": 65.8 },
      "riscos": { "chuva_acida": "Baixo", "fumaca_toxica": "Baixo", "efeito_estufa": "Moderado" },
      "qualidade_ambiental": { "prediction": 1, "label": "Boa" }
    }
    ```

-----

## **7. Testando a API**

#### **Via Interface Swagger (Recomendado)**

Acesse a URL `/docs` da API (local ou em produção) para uma interface visual completa e interativa.

#### **Via cURL**

  * **Health Check:**
    ```bash
    curl https://web-production-b320.up.railway.app/
    ```
  * **Predição por Variáveis:**
    ```bash
    curl -X POST "https://web-production-b320.up.railway.app/predict/variaveis" \
     -H "Content-Type: application/json" \
     -d '{"Temperatura":20,"Umidade":65,"CO2":400,"CO":0.5,"Pressao_Atm":1013,"NO2":15,"SO2":5,"O3":80}'
    ```
  * **Predição por Localização:**
    ```bash
    curl -X POST "https://web-production-b320.up.railway.app/predict/local" \
     -H "Content-Type: application/json" \
     -d '{"cidade":"Blumenau","pais":"Brasil"}'
    ```

-----

## **8. Tecnologias Utilizadas**

#### **Backend**

  * **Framework:** FastAPI
  * **Machine Learning:** Scikit-learn, Pandas, NumPy
  * **Servidor ASGI:** Uvicorn
  * **Cliente HTTP:** Requests

#### **Frontend**

  * **Framework:** Next.js (React)
  * **Linguagem:** TypeScript
  * **Ambiente de Execução:** Node.js

-----

## **9. Estrutura do Projeto (Backend)**

```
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
├── README.md                   # Documentação
└── test_*.py                   # Scripts de teste
```

-----

## **10. Deploy e Entrega Contínua**

O fluxo de entrega contínua é gerenciado pelo **GitHub** como fonte da verdade e por plataformas de deploy especializadas:

  * **Backend (API):** O deploy é feito na plataforma **Railway**. A cada `push` na branch principal, o Railway automaticamente constrói o ambiente Python, instala as dependências do `requirements.txt` e inicia o servidor Uvicorn. Segredos, como a chave da API da OpenWeather, são gerenciados como variáveis de ambiente.
  * **Frontend (Interface):** O deploy é feito na plataforma **Vercel**, que se integra diretamente ao repositório GitHub e otimiza a entrega de aplicações Next.js.

Essa separação garante alta disponibilidade e otimização para cada parte da solução.

-----

## **11. Limitações e Considerações**

  * **Dados Educacionais:** O projeto foi desenvolvido para fins educacionais e o modelo foi treinado em um conjunto de dados específico.
  * **Dependências Externas:** A funcionalidade de predição por localidade depende da disponibilidade da API OpenWeatherMap.
  * **Generalização do Modelo:** As predições podem não ser precisas para cenários climáticos ou geográficos muito diferentes dos dados de treinamento.

-----

## **12. Licença**

Este projeto é destinado exclusivamente para fins educacionais como parte do Desafio Final de Aprendizagem de Máquina.

-----

## **13. Contribuidores**

  * Andreia Nunes Gonçalves
  * Emanoel Spanhol
  * Julio Cesar Lümke
  * Rosemeri Janiski Bida De Oliveira Borges