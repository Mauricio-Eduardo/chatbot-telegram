# 🌤️ Telegram Weather Bot com n8n

## Introdução

Este projeto consiste em um **workflow no n8n** que integra um bot do **Telegram** com a API da **OpenWeather**, permitindo que usuários enviem o nome de uma cidade e recebam, em resposta, as informações meteorológicas em tempo real.

O fluxo automatizado:

1. Recebe uma mensagem enviada ao bot no Telegram.
2. Captura o nome da cidade informada.
3. Consulta a API da OpenWeather utilizando a variável `OPENWEATHER_API_KEY`.
4. Processa os dados retornados.
5. Envia a resposta formatada ao usuário via Telegram.

## Pré-requisitos

Antes de iniciar, você precisará de:

- Conta no Telegram (gratuito)
- Bot criado via @BotFather  
- Chave de API do Bot criado
- Conta na OpenWeather (gratuito)
- Chave de API da OpenWeather  
- n8n instalado (local ou em servidor)  

## Importando o Workflow no n8n

- Acesse o painel do n8n.
- Clique em Workflows.
- Clique nos três pontinhos no painel superior
- Clique em Import from file...
- Selecione o arquivo .json do workflow.

## Como configurar o Workflow

- Configure os nodes de Telegram com a credencial do seu Bot
- Configure a sua `OPENWEATHER_API_KEY` no node chamdado "Set Secrets".
- Confiure a sua credencial Gemini no node "Google Gemini Chat Model".
- Publique o Workflow clicando em "Publish".

## Como utilizar o Workflow

- Envie uma mensagem para o seu Telegram Bot no seguinte formato: {Cidade}, {UF}, exemplo: "Curitiba, PR"
