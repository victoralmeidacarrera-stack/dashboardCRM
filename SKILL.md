# CRM Dashboard — Instruções para o Cowork

## Visão Geral
Este projeto mantém um dashboard de CRM atualizado semanalmente. O Claude (via Cowork) deve coletar dados das plataformas de marketing, alimentar a planilha de dados e regenerar o dashboard HTML.

---

## Arquitetura dos Arquivos

```
📁 CRM-Dashboard/
├── SKILL.md                  ← Este arquivo (instruções)
├── config.json               ← Fontes de dados e mapeamento de campos
├── dados-crm.xlsx            ← Planilha master com todos os dados
├── dados-crm.json            ← JSON gerado a partir da planilha (alimenta o dashboard)
├── dashboard-crm.html        ← Dashboard interativo (apresentação)
└── historico/                 ← Snapshots semanais para backup
    └── dados-crm_2026-04-S1.xlsx
```

---

## Fontes de Dados (Plataformas)

O Claude deve acessar estas plataformas via browser (Claude in Chrome) para coletar os dados:

### 1. Gerenciador de WhatsApp Meta (Meta Business Suite)
- **URL**: https://business.facebook.com/latest/whatsapp_manager
- **Dados a coletar**:
  - Nome da campanha/ação
  - Total de mensagens enviadas
  - Total de mensagens entregues
  - Total de mensagens lidas
  - Total de respostas/interações
  - Data de envio
  - Status da campanha

### 2. Salesforce Marketing Cloud
- **URL**: (inserir URL do seu ambiente SFMC)
- **Dados a coletar**:
  - Nome do Journey / E-mail
  - Canal (Email, SMS, Push)
  - Total de envios
  - Total de aberturas (Open Rate)
  - Total de cliques (Click Rate)
  - Total de conversões
  - Bounces / Unsubscribes
  - Data de disparo
  - Status

### 3. Outras fontes (adicionar conforme necessário)
- Google Analytics (tráfego vindo de CRM)
- Plataforma de Push Notifications
- CRM interno / Salesforce CRM (dados de vendas atribuídas)

---

## Fluxo de Coleta Semanal

### Passo 1 — Coletar dados
1. Abrir cada plataforma via browser
2. Navegar até o período correto (semana atual)
3. Exportar ou copiar os dados conforme o mapeamento em `config.json`
4. Se a plataforma permitir export CSV, preferir esse método

### Passo 2 — Alimentar a planilha
1. Abrir `dados-crm.xlsx`
2. Na aba "Acoes", adicionar novas linhas com os dados coletados
3. Preencher todos os campos obrigatórios (ver schema abaixo)
4. Não apagar dados de semanas anteriores
5. Salvar um backup em `historico/dados-crm_YYYY-MM-SX.xlsx`

### Passo 3 — Gerar o JSON
1. Ler a planilha `dados-crm.xlsx`
2. Converter para o formato JSON esperado pelo dashboard
3. Salvar como `dados-crm.json`

### Passo 4 — O dashboard lê automaticamente
O `dashboard-crm.html` carrega `dados-crm.json` via fetch local.
Basta abrir o HTML para ver os dados atualizados.

---

## Schema da Planilha — Aba "Acoes"

| Coluna | Campo | Tipo | Obrigatório | Exemplo |
|--------|-------|------|-------------|---------|
| A | id | número | sim | 1 |
| B | data | data | sim | 2026-04-07 |
| C | semana | texto | sim | S1 |
| D | nome | texto | sim | "E-mail Boas-Vindas" |
| E | marca | texto | sim | "Marca Alpha" |
| F | marca_id | texto | sim | "marca-a" |
| G | tipo | texto | sim | "E-mail" / "SMS" / "Push" / "WhatsApp" |
| H | canal_detalhe | texto | não | "SFMC Journey" / "Meta WhatsApp" |
| I | fonte | texto | sim | "SFMC" / "Meta" / "GA" |
| J | status | texto | sim | "concluida" / "ativa" / "planejada" |
| K | envios | número | sim | 12400 |
| L | entregas | número | não | 12100 |
| M | aberturas | número | sim | 4960 |
| N | cliques | número | não | 1240 |
| O | conversoes | número | sim | 620 |
| P | receita | moeda | não | 31000 |
| Q | bounces | número | não | 300 |
| R | unsubs | número | não | 15 |
| S | custo | moeda | não | 1860 |
| T | observacoes | texto | não | "Teste A/B vencedor: versão B" |

## Schema da Planilha — Aba "Marcas"

| Coluna | Campo | Exemplo |
|--------|-------|---------|
| A | marca_id | "marca-a" |
| B | nome | "Marca Alpha" |
| C | cor | "#6C5CE7" |
| D | ativa | TRUE |

## Schema da Planilha — Aba "Config"

| Coluna | Campo | Exemplo |
|--------|-------|---------|
| A | chave | "mes_atual" |
| B | valor | "Abril 2026" |

Chaves esperadas:
- mes_atual
- data_inicio
- data_fim
- ultima_atualizacao
- responsavel

---

## Mapeamento de Campos por Plataforma

### Meta WhatsApp → Planilha
| Campo Meta | Campo Planilha |
|------------|---------------|
| Campaign Name | nome |
| Messages Sent | envios |
| Messages Delivered | entregas |
| Messages Read | aberturas |
| Replies | conversoes |
| Campaign Status | status |

### Salesforce Marketing Cloud → Planilha
| Campo SFMC | Campo Planilha |
|------------|---------------|
| Journey Name / Email Name | nome |
| Total Sent | envios |
| Total Delivered | entregas |
| Unique Opens | aberturas |
| Unique Clicks | cliques |
| Conversions | conversoes |
| Bounces | bounces |
| Unsubscribes | unsubs |
| Send Date | data |
| Status | status |

---

## Regras de Negócio

1. **Semana**: S1 = dias 1-7, S2 = dias 8-14, S3 = dias 15-21, S4 = dias 22+
2. **Status**: Mapear automaticamente — se data de fim já passou → "concluida", se está no range → "ativa", se data início é futura → "planejada"
3. **Taxa de conversão**: Calcular como conversoes / envios × 100
4. **ROI**: Calcular como (receita - custo) / custo quando custo > 0
5. **marca_id**: Sempre em lowercase com hífen (ex: "marca-a"), usado como chave interna
6. **Deduplicação**: Se uma ação já existe na planilha (mesmo nome + mesma data), atualizar os números ao invés de duplicar

---

## Prompt Sugerido para Coleta

Quando o usuário pedir para atualizar os dados, usar este fluxo:

```
"Acesse o Gerenciador de WhatsApp Meta em [URL], navegue para as campanhas 
da semana [X] de [Mês/Ano], colete os dados de todas as campanhas ativas e 
concluídas, e adicione na planilha dados-crm.xlsx seguindo o schema definido 
no SKILL.md. Depois, faça o mesmo no Salesforce Marketing Cloud em [URL]. 
Por fim, gere o dados-crm.json e confirme a atualização."
```
