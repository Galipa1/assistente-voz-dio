# Assistente de Voz com Python 
Projeto desenvolvido como desafio do Bootcamp de GenAI da Bradesco com a DIO.

## Objetivo
Criar um pipeline que integre reconhecimento de voz (Speech-to-Text) e síntese de voz (Text-to-Speech) utilizando Python no Google Colab.

## Estrutura e Solução
A lógica original do projeto prevê o uso da API da OpenAI (Whisper para transcrição e ChatGPT para geração da resposta). No entanto, devido ao bloqueio de cotas (RateLimitError - Error code 429) da OpenAI para contas sem saldo pago, o código foi adaptado para garantir a entrega funcional.

Implementei a estrutura da seguinte forma:
1. **Simulação (Mock) da OpenAI:** A transcrição de áudio e o processamento do LLM foram simulados via código para contornar o paywall da API, provando o entendimento da lógica de integração.
2. **Síntese de Voz (100% Funcional):** Utilizei a biblioteca `gTTS` (Google Text-to-Speech) para realizar a etapa final com sucesso, transformando o texto em um arquivo de áudio reproduzível no próprio Colab.

## Tecnologias Usadas
* Python
* Google Colab
* gTTS (Google Text-to-Speech)
* OpenAI API (Estrutura lógica mapeada)
