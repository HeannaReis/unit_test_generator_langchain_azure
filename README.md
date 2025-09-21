
# 🧪 Gerador de Testes Unitários com LangChain + Azure ChatGPT

Este projeto foi desenvolvido como parte do desafio da DIO para aplicar conceitos de agentes de IA utilizando LangChain e Azure OpenAI. O objetivo é criar um agente capaz de gerar automaticamente testes unitários em Python com `pytest`, a partir de funções fornecidas pelo usuário.

## 🚀 Objetivo

Construir um agente de IA que:

- Recebe um trecho ou arquivo de código Python como entrada.
- Gera automaticamente um arquivo de testes (`test_<nome>.py`) com:
  - `import pytest` na primeira linha.
  - Funções `def test_*` para casos de sucesso e falha.
- Os testes devem ser executáveis com o comando `pytest`.

## 🧠 Tecnologias Utilizadas

- Python 3.10+
- LangChain
- Azure OpenAI (ChatGPT)
- pytest
- dotenv

## 📁 Estrutura do Projeto

```
├── agent/
│   ├── generator.py         # Lógica do agente com LangChain + Azure ChatGPT
│   ├── examples.py          # Funções simples para teste (ex: soma, subtração)
│   └── test_examples.py     # Arquivo gerado automaticamente com os testes
├── .env.example             # Exemplo de configuração das variáveis de ambiente
├── README.md                # Este arquivo
```

## 🧪 Exemplos de Funções

```python
def soma(a, b):
    return a + b

def divisao(a, b):
    if b == 0:
        raise ValueError("Divisão por zero não permitida")
    return a / b
```

O agente gera automaticamente os testes unitários para essas funções, incluindo casos de sucesso e falha.

## ⚙️ Como Rodar o Projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
cd nome-do-repositorio
```

### 2. Crie o arquivo `.env`

Copie o arquivo `.env.example` e preencha com suas credenciais do Azure OpenAI:

```bash
cp .env.example .env
```

Preencha com:

```
AZURE_OPENAI_API_KEY=your_key_here
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=your-deployment-name
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

### 4. Execute o agente

```bash
python agent/generator.py
```

### 5. Rode os testes gerados

```bash
pytest agent/test_examples.py
```

## 📚 Aprendizados

Durante o desenvolvimento deste projeto, foram explorados os seguintes conceitos:

- Criação de agentes com LangChain.
- Integração com Azure OpenAI para geração de código.
- Testes automatizados com `pytest`.
- Boas práticas de documentação e uso do GitHub.
