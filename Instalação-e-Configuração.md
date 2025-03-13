# Instalação e Configuração

## Requisitos
Antes de instalar o chatbot, certifique-se de que seu ambiente atende aos seguintes requisitos:

- **Python 3.8+**
- **Pip** (gerenciador de pacotes do Python)
- **Chave de API do Google Gemini AI**
- **Bibliotecas listadas no `requirements.txt`**

## Passo a Passo da Instalação

### 1. Clonar o Repositório
Primeiro, clone o repositório do projeto para seu ambiente local:

```bash
git clone https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI.git
cd Chatbot-com-ChromaDB-e-Gemini-AI
```

### 2. Criar um Ambiente Virtual (Opcional, mas Recomendado)

Para evitar conflitos entre bibliotecas, crie um ambiente virtual:

```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

### 3. Instalar Dependências

Com o ambiente virtual ativado (se aplicável), instale as dependências:

```bash
pip install -r requirements.txt
```

### 4. Configurar a Chave da API do Gemini AI

O chatbot requer uma chave de API do Google Gemini AI. Para configurá-la:

1. Crie um arquivo `.env` no diretório raiz do projeto.
2. Adicione a seguinte linha, substituindo `your_api_key_here` pela sua chave real:

```plaintext
GEMINI_API_KEY=your_api_key_here
```

### 5. Executar o Chatbot

Para iniciar o chatbot, execute o seguinte comando:

```bash
python chatbot.py
```

Se tudo estiver configurado corretamente, o chatbot estará pronto para uso!

## Solução de Problemas
Se encontrar algum problema durante a instalação, tente os seguintes passos:

- **Erro de biblioteca ausente?** Execute novamente `pip install -r requirements.txt`.
- **Python não encontrado?** Verifique se o Python 3.8+ está instalado e configurado no `PATH`.
- **Erro de chave de API?** Confirme que o `.env` está corretamente configurado com sua chave do Gemini AI.

Caso precise de ajuda, abra uma [[issue no GitHub](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues)](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues).