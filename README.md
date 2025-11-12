<div align="center">

# Showcase do chatbot da Amazô (guardiã do hub) na versão do typebot

**Case Study: "Amazô" AI Agent (Bilingual Typebot Version)**

<p align="center">
    <img src="https://img.shields.io/badge/Status-Concluído-brightgreen" alt="Status do Projeto">
    <img src="https://img.shields.io/badge/Plataforma-Typebot-blueviolet" alt="Plataforma">
    <img src="https://img.shields.io/badge/IA-OpenAI_Assistants-000000?logo=openai&logoColor=white" alt="IA Generativa">
    <a href="LICENSE">
        <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="Licença">
    </a>
</p>

[➡️ Teste a "Amazô" (Versão Typebot) ao vivo aqui](https://typebot.co/amazo-chatbot)

</div>

---

Este projeto demonstra a criação de um agente de IA (chatbot) sofisticado, bilíngue e sensível ao contexto, construído na plataforma **Typebot**.

## Etapa 1: O Problema

Um portfólio digital recebe públicos muito diferentes:
1.  **Recrutadores (Nacionais/Internacionais):** Querem ver projetos e o GitHub/LinkedIn.
2.  **Clientes em Potencial:** Querem saber sobre serviços e consultoria.
3.  **Contatos Pessoais:** Querem o contato direto da profissional.

O desafio era criar um único assistente 24/7 que pudesse:
* Identificar o idioma do usuário (PT/EN) e responder *apenas* nesse idioma.
* Personalizar a conversa (perguntando e usando o nome).
* Entender a **intenção** do usuário (Portfólio vs. Contato) mesmo quando a intenção era dita *antes* do nome.
* Encaminhar o usuário para o link correto (WhatsApp ou Portfólio) usando uma interface limpa.

## Etapa 2: A Solução (A Arquitetura "Cérebro + Controlador")

A solução foi construir uma arquitetura híbrida que separa a "Personalidade" (o cérebro) do "Fluxo" (o controlador).

### 1. O Cérebro (OpenAI Assistants API)
O "DNA" da Amazô vive na plataforma da OpenAI. Ele é responsável por:
* **Personalidade:** O tom acolhedor, paciente e humano.
* **Regra de Ouro (Idioma):** A diretriz absoluta de ser 100% bilíngue e espelhar o idioma do usuário.
* **Conhecimento Base:** Quem é a Lídi, o que é o "Encontro d'água hub" e quais serviços ela oferece (consultoria, automação, etc.).
* **Lógica da "Amnésia":** O prompt inclui a "REGRA B", que força a IA a olhar o histórico da conversa para lembrar a intenção original do usuário.
* **Limites:** O que ela NÃO PODE fazer (agendar, dar preços, alucinar links).

### 2. O Controlador (Typebot)
O fluxo do Typebot é a "camada de ação". Ele gerencia a conversa imediata:
* **Inicia o Chat:** Faz a saudação bilíngue.
* **Gerencia Variáveis:** Passa a variável `{{nome}}` para a IA, permitindo que ela saiba se deve perguntar o nome ou usá-lo.
* **Ouve os Gatilhos:** Usa blocos de "Condição" em cadeia para "ouvir" as palavras-chave naturais ("contato", "portfolio") na resposta da IA.
* **Mostra os Links:** É o Typebot (e não a IA) que mostra os links corretos em Markdown (bilíngues), garantindo que o usuário receba a informação correta.

## Etapa 3: Ferramentas Utilizadas

* **Plataforma de Fluxo:** `Typebot`
* **Modelo de IA:** `OpenAI gpt-4o-mini`
* **Orquestração:** `OpenAI Assistants API`
* **Interface:** Links em Markdown

## Etapa 4: Resultados & Próximos Passos

* **Resultado:** Um chatbot 100% funcional, robusto e bilíngue que roteia com sucesso 3 públicos diferentes para 2 destinos distintos, provando a viabilidade da arquitetura "Cérebro + Controlador".
* **Próximo Passo (Roadmap):** A V2 deste projeto incluirá a integração com o `Supabase` para criar uma memória persistente, permitindo que a Amazô se lembre dos usuários entre diferentes sessões.
