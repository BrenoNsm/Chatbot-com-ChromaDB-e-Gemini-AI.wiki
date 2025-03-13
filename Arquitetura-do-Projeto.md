# Arquitetura do Projeto

O **Chatbot com ChromaDB e Gemini AI** foi projetado para ser um assistente inteligente que consegue manter o contexto das conversas ao longo do tempo. Ele faz isso combinando duas tecnologias principais: o **Google Gemini AI**, que gera respostas dinâmicas e contextuais, e o **ChromaDB**, que armazena informações para que o chatbot "lembre" interações passadas. Essa abordagem cria uma experiência mais fluida e natural para o usuário.

## Como o Chatbot Está Organizado

A organização do código segue uma estrutura simples, mas eficiente, permitindo escalabilidade e manutenção facilitada. Os principais arquivos são:

```
Chatbot-com-ChromaDB-e-Gemini-AI/
├── chatbot.py        # Script principal que gerencia a interação com o usuário
├── config.py         # Define configurações do projeto, como chaves de API
├── database.py       # Interface para armazenamento e recuperação de contexto via ChromaDB
├── embeddings.py     # Responsável pela geração de embeddings das mensagens
├── requirements.txt  # Lista de bibliotecas necessárias para rodar o projeto
├── .env              # Arquivo para armazenar credenciais sensíveis (API Key)
└── README.md         # Documentação inicial do projeto
```

Cada um desses arquivos tem um papel específico dentro do funcionamento do chatbot. Vamos entender melhor como cada um contribui para a inteligência do sistema.

### Como Cada Componente Funciona

📌 **chatbot.py** - Este é o cérebro do sistema. Ele recebe as mensagens dos usuários, verifica se há contexto armazenado no ChromaDB e interage com o Gemini AI para gerar respostas coerentes.

📌 **config.py** - Centraliza configurações importantes, como a chave de API do Gemini AI e parâmetros de conexão com o banco de dados. Ter um arquivo de configuração separado facilita ajustes e personalização.

📌 **database.py** - Faz a ponte entre o chatbot e o **ChromaDB**. Ele salva e recupera mensagens antigas para que o chatbot consiga lembrar de interações passadas, tornando as respostas mais naturais e personalizadas.

📌 **embeddings.py** - Esse módulo transforma as mensagens em vetores numéricos utilizando **sentence-transformers**. Esses vetores são armazenados no ChromaDB e permitem que o chatbot busque informações relevantes mesmo que as perguntas dos usuários não sejam exatamente iguais às anteriores.

### O Fluxo de Funcionamento do Chatbot

1️⃣ O usuário envia uma mensagem.
2️⃣ O chatbot analisa a mensagem e verifica no **ChromaDB** se há interações passadas relevantes.
3️⃣ O sistema converte a mensagem do usuário em um **embedding** e realiza uma busca semântica para encontrar conteúdos relacionados.
4️⃣ A consulta e a nova entrada são enviadas ao **Gemini AI**, que gera uma resposta baseada no contexto.
5️⃣ A resposta final é enviada ao usuário e a conversa é armazenada para uso futuro.

### Benefícios Dessa Arquitetura

✔ **Memória e Contexto** - Diferente de chatbots tradicionais que esquecem a conversa anterior, este armazena interações passadas para tornar a conversa mais coerente.

✔ **Escalabilidade** - Como cada componente tem uma função clara e modular, novas funcionalidades podem ser adicionadas sem comprometer o funcionamento do sistema.

✔ **Eficiência Semântica** - A busca por contexto no ChromaDB não se limita a palavras-chave, mas sim ao significado das frases, permitindo um entendimento mais preciso.

✔ **Facilidade de Manutenção** - Com uma estrutura organizada, os desenvolvedores podem modificar ou expandir funcionalidades sem grandes dificuldades.

Se quiser ajudar a melhorar o chatbot ou sugerir novas funcionalidades, abra uma [[issue no GitHub](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues)](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues).