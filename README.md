# voice-chat
Conversando por Voz Com o ChatGPT Utilizando Whisper (OpenAI) e Python

🎙️ Assistente de Voz Multi-Idiomas com Whisper e ChatGPT

Este projeto implementa um assistente virtual capaz de ouvir, compreender e responder por voz em múltiplos idiomas. Ele utiliza o modelo Whisper da OpenAI para transcrição de áudio de alta precisão e o ChatGPT (GPT-3.5/4) para o processamento de linguagem natural e geração de respostas inteligentes.
🚀 Funcionalidades

    Gravação de Áudio Híbrida: Utiliza uma combinação de Python e JavaScript para capturar áudio diretamente do microfone em ambientes como o Google Colab.

    Transcrição de Alta Precisão: Conversão de fala em texto utilizando o modelo Whisper da OpenAI.

    Inteligência Artificial: Processamento de diálogos e manutenção de contexto com a API do ChatGPT.

    Suporte Multi-idioma: Configurado nativamente para Português (pt), mas facilmente adaptável para outras línguas.

    Feedback Visual: Indica no terminal quando o sistema está "Ouvindo..." para facilitar a interação.

🛠️ Tecnologias e Bibliotecas

    Python: Linguagem base do projeto.

    JavaScript: Utilizado para a ponte de comunicação com o hardware de áudio do navegador.

    OpenAI API:

        Whisper: Para Speech-to-Text (STT).

        GPT-4 / GPT-3.5: Para o motor de chat.

    IPython.display: Para manipulação de elementos multimédia e execução de scripts JS.

📋 Pré-requisitos

Para executar este projeto, precisará de:

    Uma API Key da OpenAI.

    Um ambiente Python configurado (ou conta no Google Colab para usar o notebook diretamente).

    Acesso ao microfone no navegador.

🔧 Configuração e Uso

    Definição do Idioma:
    O projeto inicia definindo o idioma de preferência.

    Gravação de Áudio:
    O sistema utiliza um script JavaScript para gerenciar o MediaRecorder do navegador, capturando o áudio e convertendo-o em base64 para processamento no Python.

    Execução:
    Ao executar a célula de gravação, o programa exibirá a mensagem Ouvindo.... Fale o seu comando e o sistema processará a resposta automaticamente.

⚙️ Fluxo de Trabalho

    Captura: O JavaScript acede ao microfone e grava um segmento de áudio.

    Conversão: O áudio é transformado em texto pelo modelo Whisper.

    Resposta: O texto é enviado ao ChatGPT, que gera uma resposta contextualizada.

    Saída: A resposta é apresentada ao utilizador (podendo ser integrada com sistemas de Text-to-Speech).

✍️ Autor

Projeto adaptado e desenvolvido com foco em acessibilidade e interfaces de voz inteligentes.
