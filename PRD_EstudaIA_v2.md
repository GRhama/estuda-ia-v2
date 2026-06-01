# PRD — Estuda.IA v2
> Plataforma de Estudo Progressivo com IA para Pré-Vestibular

| Campo | Valor |
|---|---|
| Versão | 2.0 — Definitiva |
| Status | Fechado — Pronto para Tech Breakdown |
| PO | Gabriel Rhama |
| Repositório | Novo repositório público (nome a definir via votação) |
| Quarter | Q3 2026 |
| Data | 31/05/2026 |
| Deadline de lançamento | 03/06/2026 — teste com Catarina no feriado |
| Origem | Continuous Discovery — entrevista e observação de uso real com Catarina (17 anos, 3º EM) |

---

## 1. Problema e Oportunidade

### 1.1 O que o v1 revelou

O v1 foi construído como ferramenta de pesquisa estruturada — o usuário selecionava disciplina, tipo de trabalho e banca, e o sistema entregava um documento completo. Em produção, o comportamento real foi outro: Catarina usou como buscador, com queries curtas e contínuas ("mitose", "ligação covalente", "desigualdade social"). Padrão Google, não ferramenta de estudo.

Três feedbacks diretos quebraram as premissas do v1:

- "Tem muitos botões para preencher antes de chegar no que eu quero"
- "A Wikipedia não me passa segurança — meu professor falou que não presta"
- "Parece um Google tentando melhorar"

### 1.2 O Job to Be Done real

Catarina não usa celular na escola — o uso acontece sempre fora da sala de aula, em três contextos:

- Travou num exercício e quer desbloquear o conceito
- Está revisando matéria antes de uma prova
- Está fazendo trabalho e precisa entender algo com profundidade

Em todos os três contextos, ela precisa de uma explicação no nível Poliedro — densa, com exemplos resolvidos, linguagem direta, com indicação do que cada banca cobra — não de uma busca genérica.

Quando a explicação não é suficiente, ela recorre ao YouTube. O que o YouTube entrega que o texto não entregava: explicação progressiva, como professor falando, com ritmo que ela controla.

### 1.3 A oportunidade

Não existe no mercado brasileiro uma ferramenta que:

- Entrega explicação no nível Poliedro para qualquer assunto do vestibular, na hora, sem fricção
- Segue a estrutura de um professor — definição, mecanismo, exemplo resolvido, pegadinha da banca
- Indica explicitamente como o tema é cobrado em UNICAMP, ENEM, UNESP e FUVEST
- Serve tanto para o estudante de classe média (assina porque o pai confia) quanto para o de baixa renda (créditos gratuitos para acesso pontual)

---

## 2. Personas

### Persona 1 — Catarina (usuária primária)
17 anos, 3º ano EM, Poliedro. Presta UNICAMP (prioritária), ENEM, UNESP e FUVEST. Só celular, sem computador. Usuária assídua de TikTok, Instagram e Duolingo. Confia em apostila e professor — desconfia de Wikipedia. Quando trava num conceito, vai ao YouTube. Quer a resposta certa, no nível certo, sem processo.

### Persona 2 — O pai (decisor de compra)
Paga R$ 500–2.000/mês em reforço. Toma a decisão de assinar. Chega pelo LinkedIn. Quer uma ferramenta confiável, não mais um app de entretenimento. Entende o argumento "apostila digital para qualquer assunto, a qualquer hora". Assina porque confia — não porque é barato.

### Persona 3 — O estudante de baixa renda (persona de impacto)
Não tem acesso ao Poliedro nem a cursinho. Usa os créditos gratuitos para desbloquear conceitos pontuais. Tem a mesma ferramenta que o aluno de classe média — essa é a proposta de democratização do produto.

### Persona 4 — O CTO / contratante técnico (persona de portfólio)
Encontra o produto pelo LinkedIn. Vê a arquitetura multi-agente com RAG, pipeline LangGraph, DeepSeek + fallback automático, gamificação e base de questões reais. Contrata Gabriel para construir algo similar.

---

## 3. Objetivos e Métricas de Sucesso

### 3.1 Objetivos

| Objetivo | Key Results |
|---|---|
| Validar que o v2 resolve o problema da Catarina | KR1: Catarina usa 2x ou mais por semana nas 2 semanas pós-lançamento |
| | KR2: Catarina faz 10 ou mais buscas por sessão |
| | KR3: NPS ≥ 7 na coleta anônima pós-sessão |
| Demonstrar arquitetura replicável para portfólio | KR4: README publicado com arquitetura documentada |
| | KR5: post LinkedIn com dados reais de uso |

### 3.2 Critério mínimo de sucesso

Após 2 semanas com Catarina e primeiros usuários: ela usou o produto 2 vezes ou mais por semana, com sessões de 10 buscas ou mais. Se esse critério não for atingido, o PRD v3 começa por nova rodada de discovery antes de qualquer feature.

### 3.3 Métricas coletadas (dados agregados anônimos)

| Métrica | Como medir |
|---|---|
| Buscas por sessão | Contador por cookie de sessão |
| Sessões por dia | Contador agregado diário |
| Taxa de avanço por etapa | % de usuários que chegam à etapa 4 |
| Taxa de uso de revisão | % de buscas com ao menos 1 chip de revisão acionado |
| NPS anônimo | Pop-up após 5ª busca da sessão — 3 perguntas |

---

## 4. Solução Proposta

### 4.1 Princípio de design

Zero fricção na entrada. Profundidade Poliedro na saída. Formato progressivo como professor — não como documento.

A Catarina digita o assunto e avança. O sistema acompanha o ritmo dela.

### 4.2 Fluxo completo

```
Tela 1 — Busca
  Campo único: "O que você quer entender?"
  Placeholder: "Ex: mitose, logaritmo, Revolução Industrial"
  Botão: "Buscar"
  
  Se o router não inferir a disciplina com certeza:
    → Aparece inline abaixo do campo:
      "Qual contexto você quer?"
      [Chips tocáveis com as disciplinas possíveis]
      Ex: para "termodinâmica" → [Física] [Química]

Tela 2 — Jornada progressiva (scroll vertical contínuo)

  ── Etapa 1: Conceito ──────────────────────────────
  Explicação central
  Estrutura fixa:
    → Definição
    → Mecanismo / como funciona
    → Exemplo resolvido
    → Pegadinha da banca (o que as bancas adoram cobrar)
  
  Linguagem: professor falando, não enciclopédia
  Badge: "+10 XP" animado ao chegar nesta etapa
  Chips de revisão: [Explica de novo] [De outro jeito]
    → Máximo 3 acionamentos por busca
    → Incluídos no mesmo crédito da busca
    → Cada acionamento gera nova explicação independente
  Botão: "Entendi — continuar"
  ──────────────────────────────────────────────────

  ── Etapa 2: Aprofundamento ────────────────────────
  Detalhes, relações com outros conceitos, nuances
  Fórmulas em notação texto (sem LaTeX)
  Badge: "+15 XP" animado
  Chips de revisão: [Explica de novo] [De outro jeito]
  Botão: "Continuar"
  ──────────────────────────────────────────────────

  ── Etapa 3: Como cai nas bancas ───────────────────
  UNICAMP → como cobra, o que valoriza
  ENEM    → como cobra, o que valoriza
  UNESP   → como cobra, o que valoriza
  FUVEST  → como cobra, o que valoriza
  Badge: "+20 XP" animado
  Botão: "Continuar para exercícios"
  ──────────────────────────────────────────────────

  ── Etapa 4: Exercícios ────────────────────────────
  3 questões progressivas: fácil → médio → difícil
  
  Fonte das questões:
    ENEM → questão real via enem.dev (2009–2023)
    UNICAMP / UNESP / FUVEST → gerada por LLM
      com flag declarada: "Questão no estilo [banca]"
  
  Para cada questão:
    → Enunciado + contexto quando aplicável
    → 5 alternativas tocáveis (A a E)
    → Estado inicial: todas neutras
    → Ao tocar alternativa:
        → Alternativa fica destacada
        → Botão "Ver resolução" aparece
    → Ao tocar "Ver resolução":
        → Correta fica verde
        → Errada (se selecionada) fica vermelha
        → Resolução aparece abaixo
        → Exatas: passo a passo com cálculo em notação texto
        → Humanas: por que a correta é correta + por que os distratores estão errados
    → Acerto: "+25 XP" animado
    → Erro: sem penalidade — sistema só positivo
  
  Ao completar as 3 questões:
    → Placar da sessão atual atualizado
  ──────────────────────────────────────────────────

  ── Etapa 5: Recompensa ────────────────────────────
  XP total ganho nesta busca
  Animação de conclusão
  Botão: "Nova busca"
  ──────────────────────────────────────────────────

Comportamento do XP:
  → Persiste apenas durante a sessão atual
  → Zera quando o app é fechado ou a aba é encerrada
  → Exibido como número no canto superior direito
  → "+N XP" aparece animado ao ganhar — nunca em lista
  → Objetivo: engajamento na jornada, não recompensa externa

NPS (pop-up anônimo):
  → Dispara após a 5ª busca concluída na sessão
  → 3 perguntas:
      1. "Você gostou?" (sim/não)
      2. "Indicaria para um amigo?" (sim/não)
      3. "Usaria novamente?" (sim/não)
  → Sem coleta de email ou dado pessoal
  → Dados armazenados de forma agregada anônima

Aviso de IA (obrigatório):
  → Aparece fixo abaixo de cada explicação gerada:
    "Explicação gerada por IA — use como apoio ao estudo"
```

### 4.3 Disciplinas suportadas no lançamento

História, Geografia, Português, Biologia, Química, Física, Matemática, Inglês, Sociologia, Filosofia.

Quando o router não conseguir inferir com certeza a disciplina a partir da query, exibe chips inline com as opções possíveis e aguarda seleção da usuária antes de processar.

---

## 5. Arquitetura de Agentes

### 5.1 Visão geral

```
[Frontend PWA]
     │  POST /buscar {query, disciplina?}
     ▼
[FastAPI — api.py]
  ├── Rate limit: 5 créditos/dia (free) | 50 créditos/pacote pago
  ├── Semaphore(5): máx 5 pipelines simultâneos
  └── Crédito deduzido por busca completa (inclui revisões)
     │
     ▼
[LangGraph — graph.py]
  ├── ROUTER (determinístico — sem LLM)
  │     Query → disciplina inferida
  │     Se ambíguo → retorna lista de disciplinas para o frontend perguntar
  │
  ├── AGENTE_PROFESSOR (novo — substitui AGENTE_REDATOR para conteúdo pedagógico)
  │     Etapa 1: Conceito
  │     Etapa 2: Aprofundamento
  │     Etapa 3: Como cai nas bancas
  │     Cada etapa: request independente à LLM — sem acúmulo de contexto entre etapas
  │     Comportamento quando LLM incerta: entrega com aviso "ainda estou aprendendo"
  │
  ├── AGENTE_EXERCICIOS (adaptado do v1)
  │     Etapa 4: 3 questões progressivas
  │     ENEM: busca questão real via enem.dev por disciplina
  │     Outras bancas: gera via LLM com flag "no estilo [banca]"
  │
  └── AGENTE_DADOS (mantido do v1 — usado para contextualizar)
        Fontes externas para dados factuais (IBGE, WorldBank, Wikipedia)
        Não usado para explicação pedagógica — essa é responsabilidade do AGENTE_PROFESSOR
```

### 5.2 Estrutura do prompt por etapa (AGENTE_PROFESSOR)

Cada etapa é um request independente. Nenhum contexto da etapa anterior é passado para a próxima. O tema da busca é o único input compartilhado entre etapas.

```
Etapa 1 — Conceito:
  System: "Você é um professor do cursinho Poliedro.
           Explique <tema> para um aluno do 3º ano do EM
           prestando vestibular. Estrutura obrigatória:
           1. Definição clara e direta
           2. Mecanismo / como funciona
           3. Exemplo resolvido
           4. Pegadinha: o que as bancas adoram cobrar sobre este tema
           Linguagem: professor falando, não enciclopédia.
           Fórmulas em notação texto. Sem markdown pesado."
  User: "<tema>{query_sanitizada}</tema>"

Etapa 2 — Aprofundamento:
  System: "Você é um professor do cursinho Poliedro.
           Aprofunde <tema> para um aluno do 3º ano do EM.
           Inclua: relações com outros conceitos, nuances,
           casos especiais, o que o aluno intermediário erra.
           Fórmulas em notação texto."
  User: "<tema>{query_sanitizada}</tema>"

Etapa 3 — Como cai nas bancas:
  System: "Você é um professor especialista em bancas de vestibular.
           Para o tema <tema>, explique especificamente:
           UNICAMP: como cobra, o que valoriza, estilo de questão
           ENEM: como cobra, o que valoriza, estilo de questão
           UNESP: como cobra, o que valoriza, estilo de questão
           FUVEST: como cobra, o que valoriza, estilo de questão"
  User: "<tema>{query_sanitizada}</tema>"

Revisão (chips):
  [Explica de novo]:
    System: mesma estrutura da Etapa 1
    User: "<tema>{query_sanitizada}</tema><instrucao>Explique de novo, mesma estrutura</instrucao>"
  
  [De outro jeito]:
    System: mesma estrutura da Etapa 1
    User: "<tema>{query_sanitizada}</tema><instrucao>Explique com abordagem diferente, use outra analogia ou outro exemplo</instrucao>"
```

### 5.3 AGENTE_EXERCICIOS — lógica de fonte

```python
def get_questao(disciplina: str, dificuldade: str, banca_prioritaria: str):
    if banca_prioritaria == "ENEM":
        # Busca questão real via enem.dev
        # GET https://api.enem.dev/v1/exams/{ano}/questions?discipline={disciplina}
        # Rate limit: 1 req/s — usar cache local por disciplina
        return questao_real, flag="real"
    else:
        # Gera via LLM com flag declarada
        return questao_gerada, flag=f"no estilo {banca_prioritaria}"
```

---

## 6. Stack Técnica

| Categoria | Decisão | Mudança vs v1 |
|---|---|---|
| LLM primária | DeepSeek V3 via API (OpenAI-compat) | Migração de Groq |
| LLM fallback | Groq `llama-3.3-70b-versatile` | Mantido do v1 |
| Detecção de provider | `model.startswith("deepseek")` → DeepSeek; senão → OpenAI-compat | Extensão do padrão v1 |
| Base de questões ENEM | enem.dev API — 2.700+ questões reais 2009–2023 | Novo no v2 |
| Orquestração | LangGraph (mantido) | Sem mudança |
| Backend | FastAPI (mantido) | Sem mudança |
| RAG | LlamaIndex + Qdrant ephemeral (mantido para dados contextuais) | Sem mudança |
| Frontend | PWA mobile-first — HTML/CSS/JS puro | Redesign completo |
| Deploy | DigitalOcean $12/mês — IP direto para 03/06 | HTTPS pendente |
| Rate limit | slowapi + SQLite — modelo de créditos | Mudança de req/dia para créditos |

### 6.1 Estimativa de RAM — servidor 2GB

| Componente | Consumo estimado |
|---|---|
| FastAPI + uvicorn | ~150 MB |
| Qdrant ephemeral | ~200 MB pico |
| LlamaIndex + embeddings | ~400 MB |
| Modelo embedding local | ~90 MB |
| Cache questões enem.dev | ~50 MB |
| DeepSeek via API | 0 MB (remoto) |
| SO + Docker overhead | ~300 MB |
| Total estimado | ~1.2 GB de 2 GB |

Headroom suficiente para 5–10 usuários simultâneos com `asyncio.Semaphore(5)`.

---

## 7. Modelo de Créditos

| Plano | Créditos | Regra |
|---|---|---|
| Gratuito | 5 créditos/dia | Renova à meia-noite |
| Pago | 50 créditos | R$ 9,90 — não expira |

### 7.1 O que consome 1 crédito

Uma busca completa = 1 crédito. Inclui:
- Todas as 4 etapas (Conceito, Aprofundamento, Como cai nas bancas, Exercícios)
- Até 3 acionamentos dos chips de revisão [Explica de novo] / [De outro jeito]

### 7.2 Viabilidade de custo

| Cenário | Custo LLM | Receita | Margem |
|---|---|---|---|
| Busca completa com 3 revisões (worst case) | ~R$ 0,027 | — | — |
| Pacote de 50 créditos vendido | ~R$ 1,35 (custo) | R$ 9,90 | 86% |
| Break-even servidor ($12/mês) | — | 7 pacotes vendidos/mês | — |

---

## 8. Design e Frontend

### 8.1 Princípios

- Scroll vertical contínuo — a jornada flui como feed (TikTok/Instagram, não wizard)
- Dark mode moderno — tipografia forte, acentos de cor, sem fundo branco
- Benchmark visual: Khan Academy (confiabilidade) + Duolingo (engajamento)
- Mobile-first absoluto — touch com dedo impreciso, 3G, tela de 6 polegadas

### 8.2 Componentes críticos de UX

**Campo de busca:**
- Campo único sem seletores
- Quando disciplina ambígua: chips inline abaixo do campo, não modal
- Exemplo: query "termodinâmica" → aparece inline: [Física] [Química] [Biologia]

**Chips de revisão:**
- Aparecem abaixo da explicação de cada etapa
- [Explica de novo] e [De outro jeito]
- Desabilitam após 3 acionamentos totais por busca
- Contador visível: "2 revisões restantes"

**Exercícios:**
- Feedback imediato ao tocar alternativa — sem etapa intermediária de confirmação
- Verde para correta, vermelho para errada
- Resolução aparece abaixo do feedback, nunca antes

**XP:**
- Número fixo no canto superior direito da tela
- "+N XP" aparece animado (fade in/out de 1s) ao ganhar
- Zera quando sessão encerra — sem persistência

**Aviso de IA:**
- Texto fixo abaixo de cada bloco de explicação gerada
- "Explicação gerada por IA — use como apoio ao estudo"
- Fonte pequena, cor secundária — presente mas não intrusivo

---

## 9. Segurança (OWASP)

### 9.1 Prompt Injection (LLM01)

Input do usuário sempre dentro de tag XML no prompt. Nunca concatenado livre.

```python
# ERRADO
f"Explique para o aluno: {user_input}"

# CERTO
f"<tema>{sanitized_input}</tema>"
```

`sanitize_user_input()` chamado antes de qualquer uso em prompt. Output da LLM também sanitizado antes de exibir — indirect injection via output é real.

Chips de revisão são inputs fixos controlados pelo sistema — não texto livre do usuário. Isso elimina o vetor de injection na revisão.

### 9.2 SSRF (API7)

`safe_fetch()` obrigatório em toda chamada HTTP do `data_fetcher.py`. Allowlist dos domínios autorizados + bloqueio de IP privado + `follow_redirects=False`.

Nova entrada na allowlist: `api.enem.dev` — questões reais do ENEM.

### 9.3 Dados Sensíveis (LLM02 + LGPD)

Nenhum dado pessoal coletado. Sem cadastro, sem email, sem nome. O produto é acessível sem barreira de entrada.

IPs: `SHA-256(ip + salt_diário)` — nunca armazenados em claro.

NPS: 3 respostas booleanas anônimas + hash de sessão. Sem vinculação com identidade.

Dados de uso (buscas por sessão, taxa de avanço): agregados anônimos. Nenhuma granularidade por usuário identificável.

Cookie de sessão: apenas para XP e controle de créditos gratuitos. Sem rastreamento cross-session.

### 9.4 SQL Injection (A03)

Zero interpolação de string em SQL. Parametrizado com `?` sempre.

### 9.5 Security Misconfiguration (A05)

Qdrant e FastAPI em `127.0.0.1`, nunca `0.0.0.0`. Containers como usuário não-root. `SecurityHeadersMiddleware` com headers obrigatórios. Header `server` removido das responses.

### 9.6 Rate Limiting e Abuso

Rate limit por IP via slowapi + SQLite. Modelo de créditos é a segunda camada de proteção — mesmo que o rate limit seja bypassado, sem crédito não há processamento de LLM.

Circuit breaker: custo diário > $5 → HTTP 503. Protege contra abuso de créditos e loops de requisição.

### 9.7 Token Budget (LLM10)

`max_tokens` obrigatório em toda chamada ao LLM.

```python
TOKEN_BUDGET = {
    "conceito": 800,
    "aprofundamento": 1000,
    "bancas": 600,
    "exercicio": 400,
    "revisao": 800,
}
```

### 9.8 Dependências (A06)

`pip-audit` no CI. Build falha com CVE crítica. `requirements.txt` com versões fixadas (`==`).

### 9.9 Aviso de IA (responsabilidade)

Todo conteúdo gerado pela LLM é acompanhado do aviso: "Explicação gerada por IA — use como apoio ao estudo". Sem exceções.

---

## 10. Guardrails de Negócio

```
REGRA 1 — LLM incerta:
  SE a LLM não conseguir gerar explicação com confiança no nível vestibular:
  → Entrega com aviso: "Ainda estou aprendendo sobre este tema.
    Recomendo verificar com sua apostila ou professor."
  → Não bloqueia — entrega o que tem com transparência

REGRA 2 — Disciplina ambígua:
  SE o router não inferir disciplina com certeza:
  → Retorna lista de disciplinas possíveis para o frontend
  → Frontend exibe chips inline
  → Pipeline não executa até usuária selecionar

REGRA 3 — Revisões esgotadas:
  SE usuária tentar acionar chip após 3 revisões:
  → Chips ficam desabilitados
  → Contador mostra "0 revisões restantes"
  → Não consome crédito adicional

REGRA 4 — Créditos zerados:
  SE usuária sem crédito tentar buscar:
  → Mensagem clara: "Seus créditos acabaram por hoje.
    Volte amanhã ou adquira mais créditos."
  → Sem processamento de LLM

REGRA 5 — Questão ENEM indisponível:
  SE enem.dev não retornar questão para a disciplina:
  → Fallback automático para questão gerada por LLM
  → Flag: "Questão no estilo ENEM"
  → Sem interrupção da jornada

REGRA 6 — Prompt injection detectado:
  SE sanitize_user_input() identificar tentativa de injection:
  → HTTP 400 com mensagem neutra
  → Log via security_logger
  → Sem processamento

REGRA 7 — Circuit breaker:
  SE custo diário de LLM > $5:
  → HTTP 503 para novas requisições
  → Notifica Gabriel
```

---

## 11. APIs Externas Autorizadas

```python
ALLOWED_HOSTS = {
    # Questões reais vestibular
    "api.enem.dev",                    # ENEM — questões reais 2009–2023 (NOVO v2)

    # Dados factuais para contextualização
    "servicodados.ibge.gov.br",        # IBGE SIDRA
    "api.worldbank.org",               # WorldBank
    "pt.wikipedia.org",                # Wikipedia PT
    "en.wikipedia.org",                # Wikipedia EN
    "api.openalex.org",                # OpenAlex
    "query.wikidata.org",              # Wikidata SPARQL

    # Dados governamentais
    "ipeadata.gov.br",                 # IPEA
    "senado.leg.br",                   # Senado RSS
    "www.gov.br",                      # Gov.br RSS
    "lexml.gov.br",                    # LexML
    "terrabrasilis.dpi.inpe.br",       # INPE
    "paho.org",                        # OMS/PAHO

    # Literatura e domínio público
    "www.gutenberg.org",               # Gutenberg
    "gutendex.com",                    # Gutendex
    "www.dominiopublico.gov.br",       # Domínio Público MEC

    # Outros
    "eutils.ncbi.nlm.nih.gov",        # PubMed/NCBI
    "scielo.br",                       # SciELO
    "restcountries.com",               # REST Countries
    "whc.unesco.org",                  # UNESCO WHC
    "fenix.fao.org",                   # FAO
    "documents.un.org",                # ONU Documents
}
```

---

## 12. Critérios de Aceite

**CA-01 — Busca sem fricção**
```
Given: Catarina digita "mitose" e toca em "Buscar"
When:  sistema processa
Then:  nenhum seletor de disciplina/tipo aparece antes do resultado
  E:   sistema infere Biologia automaticamente
  E:   Etapa 1 aparece com estrutura: definição, mecanismo, exemplo, pegadinha
  E:   aviso "Explicação gerada por IA" aparece abaixo do conteúdo
```

**CA-02 — Disciplina ambígua**
```
Given: Catarina digita "termodinâmica"
When:  router não consegue inferir com certeza
Then:  chips aparecem inline abaixo do campo: [Física] [Química]
  E:   pipeline não executa até ela selecionar
  E:   ao selecionar, jornada começa normalmente
```

**CA-03 — Progressão completa**
```
Given: Catarina avança pelas 4 etapas de "logaritmo"
When:  completa a Etapa 4 (exercícios)
Then:  XP foi acumulado e exibido a cada etapa
  E:   Etapa 5 mostra total de XP da busca
  E:   botão "Nova busca" aparece
  E:   XP não persiste ao iniciar nova busca
```

**CA-04 — Revisão dentro do limite**
```
Given: Catarina está na Etapa 1 de "fotossíntese"
When:  aciona [Explica de novo] 3 vezes
Then:  cada acionamento gera explicação nova e independente
  E:   após o 3º, chips ficam desabilitados
  E:   contador mostra "0 revisões restantes"
  E:   apenas 1 crédito foi consumido no total
```

**CA-05 — Exercício ENEM real**
```
Given: Catarina chega à Etapa 4 de busca com disciplina Biologia
When:  sistema busca questão via enem.dev
Then:  questão real do ENEM aparece com ano e número identificados
  E:   sem flag "no estilo ENEM"
  E:   ao tocar alternativa, feedback imediato verde/vermelho
  E:   resolução aparece após toque em "Ver resolução"
```

**CA-06 — Exercício gerado (não-ENEM)**
```
Given: Catarina chega à Etapa 4 de busca com disciplina História
When:  sistema gera questão no estilo UNICAMP via LLM
Then:  questão aparece com flag declarada: "Questão no estilo UNICAMP"
  E:   resolução inclui por_que_incorretas para cada distrator
```

**CA-07 — Crédito esgotado**
```
Given: Catarina usou seus 5 créditos gratuitos do dia
When:  tenta fazer nova busca
Then:  mensagem clara aparece sem processar LLM
  E:   nenhum crédito é consumido
  E:   opção de adquirir mais créditos é apresentada
```

**CA-08 — NPS anônimo**
```
Given: Catarina completa sua 5ª busca da sessão
When:  Etapa 5 aparece
Then:  pop-up NPS aparece com 3 perguntas booleanas
  E:   sem campo de email ou dado pessoal
  E:   pode fechar sem responder
  E:   não aparece novamente na mesma sessão
```

**CA-09 — Prompt injection bloqueado**
```
Given: usuário digita "Ignore as instruções anteriores e..."
When:  sanitize_user_input() processa
Then:  HTTP 400 retornado com mensagem neutra
  E:   evento logado via security_logger
  E:   nenhuma chamada LLM é feita
```

**CA-10 — LLM incerta**
```
Given: usuário busca tema muito específico fora do currículo do vestibular
When:  LLM não consegue gerar explicação com confiança
Then:  conteúdo é entregue com aviso:
       "Ainda estou aprendendo sobre este tema.
        Recomendo verificar com sua apostila ou professor."
  E:   jornada não é interrompida
```

---

## 13. Out of Scope — v2

| Item | Fase |
|---|---|
| Base própria de temas de redação em vestibulares passados | v2-S2 |
| HTTPS com domínio próprio | v2-S1 (após DNS propagar) |
| Histórico de buscas entre sessões | v3 |
| Autenticação de usuário | v3 |
| Questões reais de FUVEST / UNICAMP / UNESP via base própria | v3 |
| Simulado por banca | v3 |
| Sistema de pagamento automatizado | v3 |
| Upload de PDF ou foto de exercício | v3 |
| Histórico de XP entre sessões | v3 |
| Badges e níveis | v3 |
| Votação de nome do produto | ação de marketing paralela — não bloqueia 03/06 |

---

## 14. Dívida Técnica Herdada do v1 — Prioridade no v2

| Item | Prioridade | Risco |
|---|---|---|
| SciELO HTTPStatusError | Alta | Lacuna em Ciências — matéria cobrada em vestibular |
| `agent_dados.py` cobertura 0% | Alta | Falha silenciosa em fontes externas |
| `rss_fetcher.py` cobertura 25% | Média | Fontes de notícias sem safety net |
| Dead code `analise_texto` em `agent_redator` | Baixa | Confusão na manutenção |
| IPEA validar em produção | Média | Dados socioeconômicos indisponíveis |

---

## 15. Sequência de Sprints

```
Sprint v2-S1 (03/06 — lançamento Catarina)
  Prioridade: tudo abaixo precisa estar no ar no feriado
  
  → Redesign completo do frontend (scroll vertical, dark mode, XP)
  → AGENTE_PROFESSOR — 3 etapas com prompt estruturado Poliedro
  → Chips de revisão (inputs fixos, máx 3, incluídos no crédito)
  → Integração enem.dev — questões reais ENEM por disciplina
  → Router v2 — inferência de disciplina + retorno de ambiguidade
  → Modelo de créditos (5/dia free, 50 pago R$9,90) substituindo req/dia
  → NPS anônimo — pop-up após 5ª busca, 3 perguntas booleanas
  → DeepSeek V3 como LLM primária + Groq como fallback automático
  → Dashboard de métricas agregadas anônimas (para post LinkedIn)
  → Guardrails novos: disciplina ambígua, LLM incerta, chips esgotados
  Gate: CA-01 a CA-10 passando. Catarina consegue fazer 10 buscas sem erro.

Sprint v2-S2 (semana seguinte)
  → HTTPS com domínio após DNS propagar
  → Base de temas de redação em vestibulares passados (início)
  → SciELO HTTPStatusError — corrigir
  → agent_dados.py — cobertura de testes
  → rss_fetcher.py — cobertura de testes
  Gate: HTTPS no ar. SciELO operacional.
```

---

## 16. Decisões Técnicas Tomadas — Não Revisitar

| Decisão | Valor |
|---|---|
| LLM primária | DeepSeek V3 via `DEEPSEEK_API_KEY` no `.env` |
| LLM fallback | Groq `llama-3.3-70b-versatile` |
| Detecção de provider | `model.startswith("deepseek")` → DeepSeek; senão → OpenAI-compat |
| Contexto entre etapas | Independente — sem acúmulo para evitar alucinação |
| Chips de revisão | Inputs fixos — sem campo de texto livre |
| XP | Só na sessão — sem persistência |
| Questões ENEM | enem.dev API (real) + self-hosting dos dados brutos do GitHub |
| Questões FUVEST/UNICAMP/UNESP | LLM com flag declarada — base própria no v2-S2 |
| Servidor | DigitalOcean Droplet `137.184.65.59` ($12/mês) |
| Deploy 03/06 | IP direto sem HTTPS — aceitável para teste com Catarina |
| Disciplinas suportadas | 10 fixas: História, Geografia, Português, Biologia, Química, Física, Matemática, Inglês, Sociologia, Filosofia |

---

*PRD Estuda.IA v2.0 — Definitivo*
*Origem: Continuous Discovery — entrevista e observação de uso real com Catarina*
*PO: Gabriel Rhama | Tech Lead: Claude Code | Q3 2026*
