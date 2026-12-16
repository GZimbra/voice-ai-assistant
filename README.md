<div align="center">
  <img src="docs/img/banner.svg" width="100%" alt="Assistente de voz técnico em Python" />

  <h1>《 Assistente de Voz — Suporte técnico por fala 》</h1>

  <p>Escuta o microfone, transcreve com Whisper no próprio computador, classifica a intenção com uma rede em PyTorch e responde em voz alta sobre redes, código e segurança.</p>

  <p>
    <img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3" />
    <img src="https://img.shields.io/badge/PyTorch-inten%C3%A7%C3%A3o-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="Classificador de intenção em PyTorch" />
    <img src="https://img.shields.io/badge/Whisper-modelo%20base-412991?style=flat-square" alt="Whisper, modelo base" />
    <img src="https://img.shields.io/badge/Voz-gTTS-4285F4?style=flat-square" alt="Voz com gTTS" />
  </p>
</div>

> [!NOTE]
> A transcrição e as respostas são locais. A fala da resposta usa o gTTS, que **envia o texto da resposta ao Google** e exige internet.

## Sobre o Repositório

O assistente não usa modelo de linguagem: as respostas são modelos de texto escritos no código e escolhidos pela intenção detectada.

```text
main.py                          laço de escuta e resposta
config.py                        palavra de ativação, duração e limites
modules/recorder.py              gravação do microfone
modules/speech_to_text.py        transcrição com Whisper
modules/wakeword.py              palavra de ativação
modules/ml_intent.py             rede de intenção e frases de treino
modules/ai_engine.py             respostas técnicas
modules/conversation_memory.py   memória da conversa
modules/tts_engine.py            fala com gTTS
```

## Projeto

### Fluxo

```mermaid
flowchart LR
    M[Microfone] --> W[Whisper local]
    W --> A{Palavra de ativação?}
    A -- Não --> M
    A -- Sim --> I[Classificador de intenção]
    I --> R[Resposta pronta]
    R --> G[gTTS, online]
    G --> F[Alto-falante]
```

### Recursos

- **Palavra de ativação:** responde só a frases com `hacker`. Troque em `config.py`.
- **Intenções:** código, redes, segurança, resumo, saudação e saída. A rede treina ao iniciar, com as frases de `ml_intent.py`.
- **Memória curta:** guarda as últimas 20 mensagens durante a execução.

Exemplos de comando:

```text
hacker como testar dns e gateway
hacker crie uma api em csharp dotnet
hacker como mitigar brute force
hacker resuma nossa conversa
```

### Configuração

| Constante em `config.py` | Uso | Padrão |
| --- | --- | --- |
| `WAKE_WORD` | Palavra de ativação | `hacker` |
| `AUDIO_DURATION` | Segundos por gravação | `5` |
| `MODEL_WHISPER` | Modelo do Whisper | `base` |
| `MAX_MEMORY_MESSAGES` | Mensagens na memória | `20` |
| `INTENT_CONFIDENCE_THRESHOLD` | Confiança mínima da intenção | `0.55` |

### Limitações conhecidas

- Grava em blocos de 5 segundos. Uma frase cortada entre dois blocos se perde.
- O treino tem poucas frases, em português sem acento. Perguntas muito diferentes caem em intenção desconhecida.
- O Whisper baixa o modelo na primeira execução.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| openai-whisper | Transcrição local; não chama a API da OpenAI |
| PyTorch | Rede de classificação de intenção |
| sounddevice e SciPy | Gravação do áudio |
| gTTS e playsound | Geração e reprodução da fala |
| Rich | Cores no terminal |

## Como Rodar

### Pré-requisitos

- Python 3, microfone e FFmpeg no `PATH` (exigido pelo Whisper)
- Internet para a fala e para o primeiro download do modelo

### Passos

```powershell
git clone https://github.com/GZimbra/voice-ai-assistant.git
cd voice-ai-assistant
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Para encerrar, diga "sair".

---

<div align="center">
  <sub>Desenvolvido por <a href="https://github.com/GZimbra">GZimbra</a></sub>
</div>
