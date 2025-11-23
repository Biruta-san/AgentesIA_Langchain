# Agente de Análise de Notícias

## Nomes: Davi Marques, Ryan Henrique e Victor Gomes

Agente inteligente que busca notícias na web e avalia se o conteúdo é positivo ou negativo, utilizando o modelo Mistral AI.

## Funcionalidades

- **Busca de Notícias**: Pesquisa notícias na web usando DuckDuckGo
- **Análise de Sentimento**: Avalia se o conteúdo da notícia é positivo ou negativo

## Como Iniciar

### Crie um ambiente virtual (recomendado)

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar ambiente virtual
# No Windows:
venv\Scripts\activate

# No Linux/Mac:
source venv/bin/activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Configure as variáveis de ambiente

Copie o arquivo `.env.example` para `.env`:

Edite o arquivo `.env` e adicione sua API Key do Mistral:

```
MISTRAL_API_KEY=sua_api_key_aqui
```

### 5. Execute o agente

No arquivo agente.ipynb execute os blocos de código