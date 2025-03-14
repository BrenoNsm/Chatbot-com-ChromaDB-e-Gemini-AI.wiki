O **Chatbot com ChromaDB e Gemini AI** é impulsionado por duas tecnologias principais que trabalham juntas para fornecer respostas inteligentes e manter o contexto das conversas. O **Gemini AI**, modelo avançado de IA do Google, é responsável por interpretar e gerar respostas, enquanto o **ChromaDB** atua como uma base de conhecimento, garantindo que o chatbot "lembre" interações passadas e possa oferecer respostas mais precisas e contextualizadas.

## O que é o ChromaDB?
![image](https://github.com/user-attachments/assets/59d36f6a-e189-409c-9cba-86ccc7d2955f)

O **ChromaDB** é um banco de dados vetorial de código aberto especializado em armazenar e recuperar embeddings. Embeddings são representações matemáticas de textos que permitem buscas semânticas eficientes. No contexto do chatbot, o ChromaDB é utilizado para:

- **Armazenar conversas anteriores** de maneira estruturada.
- **Recuperar contexto** para que o chatbot possa lembrar interações passadas.
- **Melhorar a precisão das respostas**, encontrando mensagens relevantes mesmo que a formulação da pergunta seja diferente.

### Como o ChromaDB funciona no projeto?

1. Quando o usuário envia uma mensagem, o chatbot transforma esse texto em um **embedding** utilizando **sentence-transformers**.
2. O embedding é armazenado no ChromaDB junto com a mensagem original.
3. Quando uma nova mensagem é recebida, o chatbot busca embeddings semelhantes no ChromaDB para recuperar o contexto da conversa.
4. O chatbot usa essas informações para aprimorar sua interação com o usuário e oferecer respostas mais coerentes.

Essa abordagem permite que o chatbot "pense" de maneira mais sofisticada, reconhecendo padrões e relacionando mensagens anteriores à conversa atual.

## O que é o Gemini AI?
![image](https://github.com/user-attachments/assets/711a7cea-a547-4174-95a5-3de8cfcbffcd)


O **Gemini AI** é um modelo de inteligência artificial desenvolvido pelo Google, treinado para gerar respostas naturais, interpretar contextos complexos e oferecer interações humanizadas. Ele é a peça central da tomada de decisão do chatbot e funciona da seguinte forma:

1. O usuário envia uma mensagem.
2. O chatbot recupera o contexto da conversa através do **ChromaDB**.
3. A mensagem e o contexto são enviados para o **Gemini AI**, que processa as informações e gera uma resposta inteligente.
4. O chatbot retorna a resposta ao usuário e armazena a interação para uso futuro.

### Benefícios do Gemini AI no projeto:

- **Respostas Naturais**: Gera respostas mais fluídas e coerentes, simulando uma conversa humana.
- **Compreensão Avançada**: Consegue interpretar nuances, contexto e perguntas complexas.
- **Personalização**: Com o histórico armazenado no ChromaDB, as respostas podem se tornar mais personalizadas ao longo do tempo.

## Integração entre ChromaDB e Gemini AI

A combinação dessas duas tecnologias torna o chatbot muito mais poderoso do que um sistema tradicional. Enquanto o **Gemini AI** é responsável por gerar as respostas, o **ChromaDB** age como uma memória de longo prazo, garantindo que as interações anteriores sejam levadas em conta.

### Fluxo de funcionamento da integração:
1. O usuário interage com o chatbot enviando uma pergunta.
2. O chatbot busca informações relevantes no ChromaDB para recuperar o contexto.
3. A mensagem e o contexto são enviados para o Gemini AI, que gera uma resposta.
4. A resposta final é enviada ao usuário e a interação é armazenada para futuras conversas.

Esse processo cria uma experiência mais fluida e natural, permitindo que o chatbot ofereça respostas mais relevantes e envolventes.

Se quiser saber mais sobre como essas tecnologias funcionam no projeto ou contribuir para melhorias, visite a seção [[Contribuindo](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/wiki/_new#)](#) ou abra uma [[issue no GitHub](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues)](https://github.com/BrenoNsm/Chatbot-com-ChromaDB-e-Gemini-AI/issues).