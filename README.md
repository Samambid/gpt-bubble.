# GPT Bubble — primeira versão

Projeto Android inicial para um assistente com bolha flutuante.

## O que já está implementado
- Aplicativo Android com tema claro.
- Solicitação da permissão de sobreposição.
- Bolha flutuante que pode ser arrastada.
- Janela de conversa flutuante.
- Botão para ativar e desativar a bolha.

## O que ainda NÃO está implementado
- Respostas reais de IA.
- Envio/análise de imagens.
- Leitura/captura da tela.
- Histórico persistente.

A janela mostra avisos explícitos enquanto a conexão com IA não está configurada. Não é uma IA funcional ainda.

## Gerar o APK pelo GitHub Actions
1. Crie um repositório novo no GitHub chamado `gpt-bubble`.
2. Envie o conteúdo desta pasta para a raiz do repositório (não envie a pasta ZIP dentro do repositório).
3. Abra a aba **Actions** do repositório.
4. Se aparecer uma confirmação para permitir workflows, confirme.
5. Abra **Build GPT Bubble APK** e toque em **Run workflow**.
6. Quando terminar, abra a execução e baixe o artefato `GPT-Bubble-debug`.
7. Extraia o ZIP do artefato e instale `app-debug.apk` no Android.

## Requisitos
- Android 7.0 ou superior (minSdk 24); desenvolvido visando compatibilidade com Android 14.
- A permissão de sobreposição é concedida manualmente pelo usuário nas configurações do Android.

## Próxima etapa
Conectar o Firebase AI Logic com Gemini Developer API, configurar App Check e adicionar entrada de imagem. Não coloque chaves privadas ou credenciais em código público.
