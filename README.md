# 💈 Agente de Agendamento (Secretária 24/7)

![n8n](https://img.shields.io/badge/n8n-Workflow-orange?style=for-the-badge&logo=n8n)
![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=for-the-badge&logo=supabase)
![Chatwoot](https://img.shields.io/badge/Chatwoot-CRM-1F93FF?style=for-the-badge&logo=chatwoot)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM-412991?style=for-the-badge&logo=openai)

Uma arquitetura inteligente, robusta e *state-driven* para atendimento automático, qualificação de leads e gestão de agenda via WhatsApp. O sistema foi refatorado visando **latência mínima, confiabilidade de dados e total suporte à filosofia Multi-Tenant**.

---

## 🎯 Arquitetura Orientada à Retenção (UX)

Diferente de fluxos engessados ou bots monolíticos pesados, o **Agente de Agendamento 24/7** usa um Agente LLM principal configurado como um *Orquestrador Passivo*. A carga de leitura, gravação e disparo de mensagens foi off-loaded para **Tools** modulares, entregando respostas ultrarrápidas ao usuário.

### 🧩 Componentes Principais (Workflows)

| Workflow JSON | Função |
|---|---|
| `secretaria_principal.json` | O cérebro orquestrador. Recebe webhooks do Chatwoot, filtra mídias, checa sessões ativas com memória do PostgreSQL, acessa buffers no Redis e despacha os comandos. |
| `tool_crm_intent_pipeline.json` | Acionada quando o Lead avança. Grava o resumo no CRM Supabase e detecta intenção. |
| `tool_crm_tagging_automatico.json` | Machine learning de ponta que extrai o contexto da conversa e salva tags valiosas no perfil do lead (ex: `preco_alto, promocao, interessado`). |
| `tool_notificacoes_supabase.json` | Engine genérica: Injeta um registro de visualização diretamente no Dashboard do CRM sempre que ocorre um gargalo digno da atenção humana. |

### 🕰️ CRONs Pró-Ativos (Background Workers)
- **`cron_lembrete_agendamento.json`**: Roda a cada 30min mitigando falhas ("No-shows"). Envia WhatsApp lembrando de agendamentos próximos (faltando 2h).
- **`cron_posvenda_followup.json`**: Retoma prospects mornos ("Quentes", mas inativos há 3 dias) para reativar engajamento.
- **`cron_relatorio_diario.json`**: Empacota os números do dia e envia sumarizado.
- **`cron_limpar_memoria.json`**: Processo de limpeza de histórico inativo (higiene do DB PostgreSQL).

## 🗄️ Estrutura de Banco de Dados
A automação espera a existência destas entidades/colunas ativas no seu back-end Supabase sob o modelo de Tenant:
- Tabela de `leads_crm` (tenant_id, whatsapp, resumo_conversa, intencao_detectada, tags, status_lead)
- Tabela de `agendamentos` (tenant_id, data_hora, lembrete_enviado, id_conversa)
- Tabela de `notifications` (tenant_id, title, message, type, read)

---

## 🚀 Guia de Deploy e Importação

1. Suba/instale as instâncias de **n8n**, Redis, Chatwoot e banco Supabase.
2. Configure credenciais estáticas dentro do seu n8n.
3. Arraste e solte (`Import from file`) os fluxos que começam com `tool_*.json` e anote os IDs gerados pelo seu n8n.
4. Arraste e solte os `cron_*.json`.
5. Arraste o carro-chefe `secretaria_principal.json`. Nas configurações do nó LLM Agent, mapeia os campos contendo as chamadas das ferramentas para os seus respectivos IDs anotados no passo #3.
6. Pronto para lucrar!

---
*Developed by JPCrowAI / Architecture driven by UX and scalability.*
