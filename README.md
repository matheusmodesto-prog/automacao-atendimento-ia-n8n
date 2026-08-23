# Automação Inteligente de Atendimento e Qualificação de Leads

Automação conversacional desenvolvida com **n8n e LLMs** para receber mensagens, manter contexto, identificar intenção, qualificar leads, controlar o estado do funil e encaminhar casos para atendimento humano quando necessário.

O projeto demonstra uma abordagem híbrida: a IA interpreta linguagem natural e extrai informações, enquanto regras determinísticas controlam decisões críticas do fluxo.

## 🎯 Objetivo

Automatizar etapas iniciais de atendimento e qualificação sem depender exclusivamente do modelo de linguagem para controlar o processo comercial.

A solução foi estruturada para:

- receber mensagens por webhook;
- consolidar mensagens enviadas em sequência;
- manter histórico e estado do lead;
- interpretar intenção e dados com IA;
- controlar o funil por regras explícitas;
- gerar respostas contextualizadas;
- validar respostas antes do envio;
- realizar handoff para atendimento humano.

## 🧩 Arquitetura do fluxo

```text
Canal de atendimento / Webhook
            ↓
           n8n
            ↓
Normalização e validação do evento
            ↓
Controle de duplicidade e estado
            ↓
Histórico da conversa
            ↓
LLM: intenção + extração estruturada
            ↓
Motor determinístico do funil
            ↓
Geração e validação da resposta
            ↓
Persistência do novo estado
            ↓
Resposta automática ou handoff humano
```

## 🖼️ Visão do workflow

![Workflow de atendimento e qualificação de leads no n8n](docs/workflow.png)

## ⚙️ Principais recursos

- Recepção e normalização de eventos via webhook;
- prevenção de processamento duplicado;
- agrupamento de mensagens enviadas em sequência;
- histórico persistente da conversa;
- gerenciamento de estado do lead;
- classificação de intenção com LLM;
- extração de dados em JSON estruturado;
- regras determinísticas para controle do funil;
- geração de respostas contextualizadas;
- validação comercial e de segurança;
- transferência para atendimento humano com contexto preservado;
- registro dos eventos e mensagens processadas.

## 🧠 Decisões técnicas

### IA para interpretação, regras para controle

O modelo de linguagem é utilizado principalmente para compreender mensagens e extrair informações. Decisões críticas do fluxo permanecem controladas por regras explícitas no workflow.

Essa separação reduz comportamentos imprevisíveis e facilita manutenção, testes e auditoria.

### Estado conversacional

O fluxo mantém informações persistentes sobre a etapa do atendimento e dados já coletados, evitando que cada mensagem seja tratada como uma conversa nova.

### Handoff humano

Quando a automação encontra uma situação fora das regras previstas ou quando o usuário solicita atendimento humano, o fluxo pode interromper a automação e preservar o contexto para continuidade manual.

## 🛠️ Tecnologias

- **n8n** — orquestração do workflow;
- **LLM via OpenRouter** — interpretação e geração de respostas;
- **Google Sheets** — histórico e dados operacionais;
- **n8n Data Tables** — armazenamento de estado e controle interno;
- **Webhooks / HTTP Requests** — integração entre serviços;
- **API de mensageria** — entrada e saída das mensagens.

## 🔄 Etapas do processamento

1. Recebe o evento de mensagem.
2. Valida e normaliza telefone, conteúdo e identificador da mensagem.
3. Evita eventos duplicados.
4. Registra a nova mensagem.
5. Recupera histórico e estado atual do lead.
6. Consolida mensagens pendentes.
7. Usa IA para identificar intenção e extrair fatos estruturados.
8. Aplica as regras determinísticas do funil.
9. Gera uma resposta adequada ao estado atual.
10. Valida a saída antes do envio.
11. Salva o novo estado.
12. Envia a resposta ou aciona o atendimento humano.

## 📁 Arquivo do workflow

O workflow importável está disponível em:

```text
workflow/automacao-atendimento-qualificacao.json
```

## ▶️ Como utilizar

1. Importe o arquivo JSON no n8n.
2. Configure suas próprias credenciais de Google Sheets e provedor de LLM.
3. Substitua os campos `CONFIGURE_*` pelos IDs e endpoints do ambiente.
4. Revise prompts, regras de negócio e integrações.
5. Execute testes com dados fictícios antes de ativar o workflow.

## 🔐 Segurança

A versão publicada foi preparada para portfólio.

- credenciais reais foram removidas;
- IDs e URLs privadas foram substituídos;
- dados pessoais e contatos reais não fazem parte do repositório;
- o workflow é distribuído desativado;
- decisões críticas não dependem apenas da saída livre do LLM.

## 💡 Competências demonstradas

Este projeto apresenta conhecimentos práticos em:

- automação de processos;
- agentes e LLMs;
- engenharia de prompts;
- estado conversacional;
- integração de APIs e webhooks;
- manipulação de dados;
- desenho de fluxos determinísticos;
- validação e segurança em automações com IA.

## 👤 Autor

**Matheus Modesto**  
IA aplicada • Automação de Processos • Agentes de IA
