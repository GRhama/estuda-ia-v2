# TECH BREAKDOWN — Estuda.IA v2
> PRD v2.0 Definitivo | PO: Gabriel Rhama | Tech Lead: Claude Code | Q3 2026
> Deadline: 03/06/2026 — teste com Catarina no feriado

---

## Camada 0 — Decisões que Bloqueiam Tudo

Nenhuma story de C1 avança sem as C0 correspondentes resolvidas.

| ID | Decisão | Pergunta | Quem decide | Impacto se postergado | Entregável |
|---|---|---|---|---|---|
| C0-01 | Schema de créditos no SQLite | A tabela `credits` substitui `rate_limit` do v1 ou coexiste? Campo `expires_at` NULL para créditos pagos (não expiram)? | Gabriel | Modelo de créditos não pode ser implementado sem schema definido | DDL aprovado por Gabriel |
| C0-02 | enem.dev — contrato da API | Endpoint exato, rate limit real, estrutura de resposta (campo `discipline`, `year`, `alternatives`). Validar se self-hosting do JSON do GitHub é necessário para 03/06 | Claude Code (smoke test) | Etapa 4 não tem questão real para ENEM | Smoke test documentado + schema de resposta |
| C0-03 | DeepSeek V3 — acesso e latência | `DEEPSEEK_API_KEY` disponível? Latência real para o servidor DigitalOcean BR? Se > 8s por etapa, fallback para Groq como primária | Gabriel | LLM primária indefinida trava todos os prompts do AGENTE_PROFESSOR | Key testada + latência P50 medida |
| C0-04 | Router v2 — lista de ambiguidades mapeadas | Quais queries disparam chips de disciplina? Precisa de lista curada ou o router infere por heurística (substring match)? Threshold de confiança: como definir "não infere com certeza"? | Gabriel | Router pode gerar falso positivo de ambiguidade (chip aparece quando não deveria) ou falso negativo (processa disciplina errada) | Lista de 20 queries de teste cobrindo casos ambíguos |
| C0-05 | Cookie de sessão — escopo do XP e créditos free | Cookie de sessão para XP é `sessionStorage` (JS) ou cookie HTTP? Crédito free de 5/dia: baseado em IP (como v1) ou em cookie? Se cookie, usuário pode zerar em modo anônimo | Gabriel | Decisão muda a implementação do rate limit e do XP counter | Decisão documentada em `.env.example` |
| C0-06 | Analytics anônimo — storage | Métricas agregadas (buscas/sessão, taxa de avanço, NPS) vão para SQLite local ou endpoint separado? Dashboard para o post LinkedIn: gerado como página estática ou endpoint `/admin/metrics`? | Gabriel | Sem storage definido, métricas não são coletadas no lançamento | Schema SQLite ou endpoint aprovado |
| C0-07 | Novo repositório — nome e estrutura | Nome definido via votação (out of scope para 03/06, mas o repo precisa existir antes do primeiro commit). Monorepo (v1 + v2 em branches) ou repo novo limpo? | Gabriel | Primeiro commit não tem destino | Repo criado com `main` branch e `.gitignore` |

---

## Camada 1 — Épicos

| ID | Épico | Descrição | Sprint | C0 dependente |
|---|---|---|---|---|
| E-01 | Router v2 | Inferência de disciplina sem LLM + retorno de ambiguidade para o frontend | v2-S1 | C0-04 |
| E-02 | AGENTE_PROFESSOR | Novo agente: 3 etapas independentes com prompt estruturado Poliedro | v2-S1 | C0-03 |
| E-03 | Chips de revisão | Lógica de revisão (máx 3, mesmo crédito, inputs fixos) | v2-S1 | E-02 |
| E-04 | AGENTE_EXERCICIOS v2 | Adaptação do v1: 3 questões (fácil/médio/difícil) + integração enem.dev | v2-S1 | C0-02 |
| E-05 | Modelo de créditos | Substituição do rate limit req/dia por sistema de créditos (5 free/dia, 50 pago) | v2-S1 | C0-01, C0-05 |
| E-06 | Frontend v2 | Redesign completo: scroll vertical, dark mode, XP animado, chips inline | v2-S1 | E-01, E-02, E-03, E-04 |
| E-07 | NPS anônimo | Pop-up após 5ª busca, 3 perguntas booleanas, storage agregado | v2-S1 | C0-06 |
| E-08 | Analytics dashboard | Métricas agregadas anônimas para post LinkedIn | v2-S1 | C0-06 |
| E-09 | HTTPS + domínio | Caddyfile atualizado após DNS propagar | v2-S2 | — |
| E-10 | Dívida técnica v1 | SciELO, agent_dados cobertura, rss_fetcher cobertura | v2-S2 | — |

---

## Camada 2 — User Stories

### E-01 · Router v2

**US-01.1 — Inferência de disciplina por query**
Como Catarina, quero digitar "mitose" e receber a explicação direto, sem selecionar disciplina, para que o sistema não me atrapalhe com etapas desnecessárias.

Critérios de aceite:
```
Given: query = "mitose"
When:  router_v2.infer(query) é chamado
Then:  retorna {disciplina: "Biologia", confidence: "high"}
  E:   pipeline executa sem exibir chips

Given: query = "termodinâmica"
When:  router_v2.infer(query) é chamado
Then:  retorna {disciplina: None, candidates: ["Física", "Química"], confidence: "low"}
  E:   frontend exibe chips inline antes de executar o pipeline
```

Tasks:
- [ ] `core/router_v2.py` — dicionário de termos por disciplina + função `infer(query) -> RouterResult`
- [ ] `RouterResult` Pydantic: `disciplina: Optional[str]`, `confidence: Literal["high","low"]`, `candidates: List[str]`
- [ ] Cobertura mínima: 20 queries de teste (C0-04) incluindo ambíguos, termos compostos e inglês
- [ ] Testes: `tests/unit/test_router_v2.py` — escrever antes do código

---

**US-01.2 — Fallback de disciplina quando chips são ignorados**
Como desenvolvedor, quero que o pipeline não execute se a disciplina for ambígua e o usuário não selecionar um chip, para evitar resposta no contexto errado.

Critérios de aceite:
```
Given: router retorna confidence="low"
When:  frontend não envia disciplina selecionada
Then:  POST /buscar retorna HTTP 422 com campo "aguardando_disciplina": true
  E:   nenhuma chamada LLM é feita
```

Tasks:
- [ ] `api.py` — validação de disciplina obrigatória quando `confidence=low`
- [ ] Teste: `tests/unit/test_router_v2.py::test_ambiguous_blocked`

---

### E-02 · AGENTE_PROFESSOR

**US-02.1 — Etapa 1: Conceito com estrutura Poliedro**
Como Catarina, quero receber uma explicação no formato professor (definição → mecanismo → exemplo → pegadinha), não um verbete de enciclopédia, para que eu entenda o conceito de verdade.

Critérios de aceite:
```
Given: query = "fotossíntese", disciplina = "Biologia"
When:  agente_professor.etapa_conceito(query, disciplina) é chamado
Then:  output contém os 4 campos: definicao, mecanismo, exemplo_resolvido, pegadinha_banca
  E:   cada campo tem ao menos 2 frases
  E:   nenhum campo está vazio ou é None
  E:   aviso "Explicação gerada por IA" está presente no output
```

Tasks:
- [ ] `agents/agent_professor.py` — função `etapa_conceito(query, disciplina) -> ConceituoOutput`
- [ ] `agents/schemas/professor.py` — `ConceitoOutput`: `definicao`, `mecanismo`, `exemplo_resolvido`, `pegadinha_banca`, `aviso_ia`
- [ ] Prompt Etapa 1 conforme PRD seção 5.2 — sistema Poliedro + `<tema>` tag
- [ ] `max_tokens = 800` (TOKEN_BUDGET do PRD)
- [ ] Testes: `tests/unit/test_agent_professor.py` — mock LLM, validar schema

---

**US-02.2 — Etapa 2: Aprofundamento**
Como Catarina, depois de entender o conceito básico, quero ver nuances, relações com outros conteúdos e o que o aluno intermediário erra, para estar preparada para questões difíceis.

Critérios de aceite:
```
Given: query = "fotossíntese", disciplina = "Biologia"
When:  agente_professor.etapa_aprofundamento(query, disciplina) é chamado
Then:  output contém relacoes_conceituais e erros_comuns preenchidos
  E:   fórmulas em notação texto (não LaTeX)
  E:   request é independente — não recebe output da Etapa 1 como contexto
```

Tasks:
- [ ] `AprofundamentoOutput`: `relacoes_conceituais`, `nuances`, `erros_comuns`, `formulas_texto`, `aviso_ia`
- [ ] Prompt Etapa 2 conforme PRD seção 5.2
- [ ] `max_tokens = 1000`
- [ ] Teste: mock + validação de independência de contexto

---

**US-02.3 — Etapa 3: Como cai nas bancas**
Como Catarina, quero saber exatamente o que UNICAMP, ENEM, UNESP e FUVEST cobram sobre o tema, para focar minha revisão no que vai cair na prova.

Critérios de aceite:
```
Given: query = "fotossíntese"
When:  agente_professor.etapa_bancas(query) é chamado
Then:  output tem campos para as 4 bancas: unicamp, enem, unesp, fuvest
  E:   cada campo descreve estilo de cobrança e o que a banca valoriza
  E:   nenhum campo é None ou string vazia
```

Tasks:
- [ ] `BancasOutput`: `unicamp`, `enem`, `unesp`, `fuvest` (cada um: `como_cobra`, `valoriza`)
- [ ] Prompt Etapa 3 conforme PRD seção 5.2
- [ ] `max_tokens = 600`
- [ ] Teste unitário

---

**US-02.4 — Guardrail: LLM incerta**
Como usuário, quando o sistema não tiver confiança suficiente no conteúdo gerado, quero receber um aviso explícito, para não estudar dado errado.

Critérios de aceite:
```
Given: query sobre tema fora do currículo vestibular
When:  LLM gera output com baixa confiança (campo confidence_flag = true)
Then:  aviso aparece: "Ainda estou aprendendo sobre este tema. Recomende verificar com sua apostila ou professor."
  E:   jornada não é interrompida — conteúdo é entregue com aviso
```

Tasks:
- [ ] Campo `confidence_flag: bool` em todos os outputs do AGENTE_PROFESSOR
- [ ] Regra no schema: se `confidence_flag = True`, `aviso_incerteza` é obrigatório
- [ ] Teste: `test_guardrail_llm_incerta`

---

### E-03 · Chips de Revisão

**US-03.1 — Revisão dentro do limite de 3**
Como Catarina, quero poder pedir para o sistema explicar de novo ou de outro jeito, até 3 vezes, sem gastar um crédito extra, para aprofundar o que não entendi.

Critérios de aceite:
```
Given: busca em andamento, revision_count = 0
When:  usuária aciona [Explica de novo] ou [De outro jeito]
Then:  nova explicação é gerada para a etapa atual
  E:   revision_count incrementa em 1
  E:   contador exibe "N revisões restantes" (N = 3 - revision_count)
  E:   crédito da busca NÃO é decrementado

Given: revision_count = 3
When:  usuária tenta acionar chip
Then:  chips ficam desabilitados
  E:   contador mostra "0 revisões restantes"
  E:   nenhuma chamada LLM é feita
```

Tasks:
- [ ] `revision_count` por busca armazenado em `GraphState`
- [ ] Chips são inputs fixos: `tipo: Literal["explica_de_novo", "de_outro_jeito"]` — sem texto livre
- [ ] Prompt de revisão: mesma estrutura da etapa + instrução de abordagem diferente (conforme PRD 5.2)
- [ ] Guardrail `REGRA 3` do PRD: chips desabilitam após 3, sem consumo de crédito
- [ ] Testes: `tests/unit/test_chips_revisao.py`

---

### E-04 · AGENTE_EXERCICIOS v2

**US-04.1 — Questão real ENEM via enem.dev**
Como Catarina, quero praticar com questões reais do ENEM, para me preparar com o nível e formato corretos.

Critérios de aceite:
```
Given: disciplina = "Biologia", banca_prioritaria = "ENEM"
When:  agente_exercicios.get_questao(disciplina, "ENEM", dificuldade) é chamado
Then:  questão retornada tem campo fonte = "real" e identificação de ano/número
  E:   sem flag "no estilo ENEM"
  E:   fallback automático para LLM se enem.dev retornar erro (REGRA 5)
```

Tasks:
- [ ] `core/enem_fetcher.py` — `get_questao_enem(disciplina, dificuldade) -> QuestaoResult`
- [ ] Cache local por disciplina em SQLite (evitar rate limit enem.dev)
- [ ] `safe_fetch()` com `api.enem.dev` na allowlist
- [ ] Fallback: se HTTPError → gera via LLM com flag "no estilo ENEM"
- [ ] Testes: `tests/integration/test_enem_fetcher.py` com respx mock

---

**US-04.2 — Questão gerada (não-ENEM) com flag declarada**
Como Catarina, quando a questão não for real, quero saber disso claramente, para entender que é no estilo da banca, não uma questão oficial.

Critérios de aceite:
```
Given: disciplina = "História", banca_prioritaria = "UNICAMP"
When:  agente_exercicios.get_questao(disciplina, "UNICAMP", dificuldade) é chamado
Then:  questão tem flag declarada: "Questão no estilo UNICAMP"
  E:   resolução tem por_que_incorretas preenchido para humanas
  E:   resolução tem passo_a_passo para exatas
```

Tasks:
- [ ] Reutilizar schema `ExercicioMultiplaEscolha` do v1 — ajustar para 3 questões (não 15)
- [ ] Guardrail: exatas sem `passo_a_passo` → regenerar (máx 3 tentativas)
- [ ] Guardrail: humanas sem `por_que_incorretas` → regenerar (máx 3 tentativas)
- [ ] Testes: `tests/unit/test_exercicios_v2.py`

---

**US-04.3 — Progressão de dificuldade 1 fácil / 1 médio / 1 difícil**
Como desenvolvedor, quero que as 3 questões da Etapa 4 sejam geradas em ordem crescente de dificuldade, para que a jornada seja progressiva.

Critérios de aceite:
```
Given: qualquer busca chegando à Etapa 4
When:  agente_exercicios gera as 3 questões
Then:  questão 1 = fácil, questão 2 = médio, questão 3 = difícil
  E:   campo dificuldade está presente e correto em cada questão
  E:   questão difícil tem contexto (texto de apoio)
```

Tasks:
- [ ] Loop de geração: `for dificuldade in ["fácil", "médio", "difícil"]`
- [ ] Questão difícil: `contexto` obrigatório no schema
- [ ] Teste: validação da distribuição 1/1/1

---

### E-05 · Modelo de Créditos

**US-05.1 — Crédito free: 5/dia por IP/cookie**
Como Catarina (usuária free), quero poder fazer 5 buscas completas por dia sem pagar, para experimentar o produto antes de decidir assinar.

Critérios de aceite:
```
Given: usuária free com 0 buscas no dia
When:  realiza busca completa (Etapas 1–5)
Then:  crédito decrementado em 1 ao iniciar a busca
  E:   contador exibido: "X créditos restantes hoje"

Given: usuária free com 0 créditos restantes
When:  tenta nova busca
Then:  HTTP 429 + mensagem: "Seus créditos acabaram por hoje. Volte amanhã ou adquira mais."
  E:   nenhuma chamada LLM é feita
```

Tasks:
- [ ] DDL `credits` table (C0-01): `ip_hash`, `date`, `used`, `type` (`free`/`paid`), `expires_at`
- [ ] `api.py` — middleware de crédito: verifica antes de processar, decrementa ao iniciar
- [ ] Renovação automática: créditos free resetam em `date('now')` (meia-noite)
- [ ] Testes: `tests/integration/test_credits.py`

---

**US-05.2 — Pacote pago: 50 créditos não expiram**
Como pai da Catarina, quero comprar 50 créditos que não expirem, para que ela use no ritmo dela sem se preocupar com limite diário.

Critérios de aceite:
```
Given: usuário com pacote pago ativo (50 créditos, expires_at = NULL)
When:  realiza busca
Then:  crédito decrementado de 50
  E:   créditos não são zerados na virada do dia
  E:   ao chegar em 0, mesma mensagem do free com opção de novo pacote
```

Tasks:
- [ ] Lógica de prioridade: créditos pagos consumidos antes dos free
- [ ] Endpoint `/admin/add_credits` para adicionar pacotes manualmente (Fase 1 — sem pagamento automático)
- [ ] Teste: créditos pagos sobrevivem à virada de dia

---

### E-06 · Frontend v2

**US-06.1 — Scroll vertical contínuo (jornada progressiva)**
Como Catarina, quero que a jornada de estudo flua como um feed (não um wizard com páginas), para manter o ritmo sem cliques desnecessários.

Critérios de aceite:
```
Given: busca iniciada com sucesso
When:  Etapa 1 carrega
Then:  conteúdo aparece em scroll vertical único
  E:   cada etapa nova aparece abaixo da anterior ao clicar "Continuar"
  E:   usuária pode rolar para cima e reler etapas anteriores
  E:   nenhum redirect de página entre etapas
```

Tasks:
- [ ] `frontend/index.html` — rewrite completo (não é patch do v1)
- [ ] SSE stream: cada etapa usa o stream já implementado no v1 para feedback em tempo real
- [ ] Scroll smooth para nova etapa ao carregar
- [ ] Dark mode: variáveis CSS `--bg`, `--text`, `--accent` definidas no `:root`
- [ ] Mobile-first: `max-width: 420px`, `font-size: 16px` mínimo, touch targets ≥ 44px

---

**US-06.2 — XP animado por etapa**
Como Catarina, quero ver o XP que estou ganhando a cada etapa concluída, para me sentir progredindo durante a sessão.

Critérios de aceite:
```
Given: Catarina conclui a Etapa 1
When:  toca em "Entendi — continuar"
Then:  "+10 XP" aparece animado (fade in/out de 1s) no canto superior direito
  E:   contador de XP incrementa de 0 para 10
  E:   XP não persiste ao fechar o app (sessionStorage ou variável JS)
```

XP por etapa: Etapa 1 = +10, Etapa 2 = +15, Etapa 3 = +20, Etapa 4 acerto = +25.

Tasks:
- [ ] XP em `sessionStorage` (ou variável JS em memória — confirmar C0-05)
- [ ] Animação CSS: `@keyframes xp-pop` (scale 1→1.3→1, opacity 0→1→0)
- [ ] Contador fixo: `position: fixed; top: 1rem; right: 1rem`
- [ ] Teste manual: XP zera ao recarregar página

---

**US-06.3 — Chips inline de disciplina ambígua**
Como Catarina, quando minha query for ambígua, quero ver as opções de disciplina diretamente abaixo do campo de busca, sem modal ou nova tela, para escolher e seguir sem perder o foco.

Critérios de aceite:
```
Given: router retorna candidates = ["Física", "Química"]
When:  resposta do POST /buscar é recebida (HTTP 422 com aguardando_disciplina)
Then:  chips aparecem inline abaixo do campo
  E:   campo de busca continua visível com o texto digitado
  E:   ao tocar um chip, POST /buscar é reenviado com disciplina selecionada
  E:   chips somem e jornada começa
```

Tasks:
- [ ] JS: interceptar HTTP 422, renderizar chips dinamicamente
- [ ] Chip: `<button class="chip" data-disciplina="Física">Física</button>`
- [ ] Reenvio do POST com `disciplina` no body

---

**US-06.4 — Exercícios interativos (Etapa 4)**
Como Catarina, quero tocar uma alternativa e receber feedback visual imediato (verde/vermelho), para saber se acertei sem etapa adicional de confirmação.

Critérios de aceite:
```
Given: questão exibida com 5 alternativas neutras
When:  Catarina toca alternativa B
Then:  alternativa B fica destacada (borda colorida)
  E:   botão "Ver resolução" aparece
  E:   outras alternativas ficam desabilitadas

When:  toca "Ver resolução"
Then:  correta fica verde
  E:   errada (se selecionada) fica vermelha
  E:   resolução aparece abaixo
  E:   se acerto: "+25 XP" animado
```

Tasks:
- [ ] Estado por questão: `selected`, `revealed` — sem framework JS, só `data-*` attributes
- [ ] CSS: `.alternativa.correta { background: #22c55e }`, `.alternativa.errada { background: #ef4444 }`
- [ ] Placar da sessão: atualizado ao completar as 3 questões

---

### E-07 · NPS Anônimo

**US-07.1 — Pop-up NPS após 5ª busca**
Como Gabriel, quero coletar NPS anônimo após a 5ª busca da sessão, para ter dados reais de satisfação para o post LinkedIn.

Critérios de aceite:
```
Given: usuária completa a 5ª busca da sessão
When:  Etapa 5 (recompensa) é exibida
Then:  pop-up NPS aparece com 3 perguntas booleanas
  E:   sem campo de email, nome ou dado pessoal
  E:   botão "X" fecha sem responder — sem bloqueio
  E:   pop-up não aparece novamente na mesma sessão

Given: usuária responde o NPS
When:  toca "Enviar"
Then:  POST /nps com {gostou: bool, indicaria: bool, usaria_novamente: bool, session_hash: str}
  E:   HTTP 200 retornado
  E:   dados armazenados de forma agregada (sem IP, sem identidade)
```

Tasks:
- [ ] `session_hash`: `SHA-256(cookie_session + salt_diário)` — não rastreável entre sessões
- [ ] Endpoint `POST /nps` em `api.py`
- [ ] DDL `nps_responses`: `id`, `gostou`, `indicaria`, `usaria_novamente`, `session_hash`, `created_at`
- [ ] Counter de buscas na sessão: `sessionStorage.getItem("busca_count")`
- [ ] Teste: `tests/unit/test_nps.py`

---

### E-08 · Analytics Dashboard

**US-08.1 — Métricas agregadas anônimas**
Como Gabriel, quero visualizar métricas de uso agregadas (buscas/sessão, taxa de avanço por etapa, uso de revisão) para publicar dados reais no post LinkedIn.

Critérios de aceite:
```
Given: 10 buscas realizadas no dia
When:  acesso a GET /admin/metrics
Then:  JSON retorna: buscas_total, media_buscas_por_sessao, taxa_avanço_etapa_{1..4}, taxa_uso_revisao, nps_summary
  E:   nenhum dado individual identificável no output
```

Tasks:
- [ ] DDL `search_events`: `session_hash`, `etapa_alcancada` (1–5), `usou_revisao: bool`, `acertos_exercicios`, `date`
- [ ] Endpoint `GET /admin/metrics` — sem auth para v2-S1 (deploy em IP direto, não público)
- [ ] Queries SQLite de agregação por `date`
- [ ] Proteção mínima: header `X-Admin-Token` hardcoded no `.env` (não expor sem HTTPS)

---

### E-09 · HTTPS + Domínio (v2-S2)

**US-09.1 — Caddyfile atualizado para domínio**
Como Catarina, quero acessar o produto sem aviso "Não seguro" no Chrome, para confiar na ferramenta.

Critérios de aceite:
```
Given: DNS propagado para o domínio registrado por Gabriel
When:  Claude Code atualiza o Caddyfile
Then:  HTTPS automático via Let's Encrypt ativado
  E:   HTTP redireciona para HTTPS
  E:   certificado válido no Chrome mobile
```

Tasks:
- [ ] Substituir `137.184.65.59` pelo domínio no Caddyfile
- [ ] `HTTPSRedirectMiddleware` já ativo no `api.py` — sem mudança
- [ ] Teste: `curl -I https://dominio` retorna 200 com `Strict-Transport-Security`

---

### E-10 · Dívida Técnica v1 (v2-S2)

**US-10.1 — SciELO HTTPStatusError**
Tasks:
- [ ] Inspecionar endpoint atual do SciELO — mudança de contrato provável
- [ ] Atualizar `data_fetcher.py::fetch_scielo()` com novo endpoint
- [ ] Testes com respx mock atualizado

**US-10.2 — agent_dados.py cobertura 0%**
Tasks:
- [ ] `tests/integration/test_agent_dados.py` — cobrir coleta de cada fonte com respx
- [ ] Meta: cobertura ≥ 80% no módulo
- [ ] Smoke test semanal via GitHub Actions `@pytest.mark.real_api`

**US-10.3 — rss_fetcher.py cobertura 25%**
Tasks:
- [ ] `tests/unit/test_rss_fetcher.py` — cobrir filtro de 4 semanas, keyword match, aviso_rss obrigatório
- [ ] Meta: cobertura ≥ 80%

---

## Camada 3 — Tasks Técnicas por Arquivo

### Arquivos novos (v2)

| Arquivo | Responsabilidade |
|---|---|
| `core/router_v2.py` | Inferência de disciplina + RouterResult Pydantic |
| `core/enem_fetcher.py` | Busca questão real enem.dev + cache SQLite |
| `agents/agent_professor.py` | 3 etapas independentes: conceito, aprofundamento, bancas |
| `agents/schemas/professor.py` | ConceitoOutput, AprofundamentoOutput, BancasOutput |
| `tests/unit/test_router_v2.py` | 20 queries de teste (C0-04) |
| `tests/unit/test_agent_professor.py` | Mock LLM, validação de schema por etapa |
| `tests/unit/test_chips_revisao.py` | Limite 3, sem consumo de crédito |
| `tests/unit/test_exercicios_v2.py` | Distribuição 1/1/1, guardrails por área |
| `tests/integration/test_credits.py` | Free 5/dia, paid sem expiração, bloqueio |
| `tests/integration/test_enem_fetcher.py` | respx mock + fallback LLM |
| `tests/unit/test_nps.py` | Schema, session_hash, não-bloqueante |

### Arquivos modificados (v1 → v2)

| Arquivo | O que muda |
|---|---|
| `api.py` | Substituir `rate_limit` por `credits`; adicionar `/buscar`, `/nps`, `/admin/metrics`; chips middleware |
| `graph.py` | Adicionar nó `professor` (3 sub-etapas); remover `redator` do fluxo principal v2 |
| `agents/agent_exercicios.py` | Reduzir de 15 para 3 questões; integrar enem_fetcher; manter guardrails |
| `core/router.py` | Substituído por `router_v2.py` — manter v1 em arquivo legado sem deletar |
| `frontend/index.html` | Rewrite completo — dark mode, scroll vertical, XP, chips |
| `docker-compose.yml` | Adicionar `DEEPSEEK_API_KEY` no bloco `environment:` |
| `.env.example` | Adicionar `DEEPSEEK_API_KEY`, `ADMIN_TOKEN`, `CREDIT_FREE_DAILY=5`, `CREDIT_PAID_PACK=50` |
| `data/estuda.db` | Migração: adicionar tabelas `credits`, `search_events`, `nps_responses` |

### Schema SQLite — novas tabelas

```sql
-- Créditos (substitui rate_limit)
CREATE TABLE credits (
    id          TEXT PRIMARY KEY,
    ip_hash     TEXT NOT NULL,
    type        TEXT NOT NULL CHECK(type IN ('free', 'paid')),
    used        INTEGER DEFAULT 0,
    total       INTEGER NOT NULL,   -- 5 para free, 50 para paid
    date        TEXT,               -- date('now') para free, NULL para paid
    expires_at  TEXT,               -- NULL para paid, date para free
    created_at  TEXT NOT NULL
);

-- Eventos de analytics anônimos
CREATE TABLE search_events (
    id               TEXT PRIMARY KEY,
    session_hash     TEXT NOT NULL,
    etapa_alcancada  INTEGER NOT NULL,  -- 1 a 5
    usou_revisao     INTEGER DEFAULT 0,
    acertos_exercicios INTEGER,         -- NULL se não chegou na Etapa 4
    disciplina       TEXT,
    date             TEXT NOT NULL,
    created_at       TEXT NOT NULL
);

-- Respostas NPS
CREATE TABLE nps_responses (
    id               TEXT PRIMARY KEY,
    gostou           INTEGER NOT NULL,     -- 0 ou 1
    indicaria        INTEGER NOT NULL,
    usaria_novamente INTEGER NOT NULL,
    session_hash     TEXT NOT NULL,
    created_at       TEXT NOT NULL
);
```

---

## Sequenciamento de Sprints

### Sprint v2-S1 — Deadline: 03/06/2026

Ordem de execução dentro do sprint (dependências respeitadas):

```
Dia 1 — Fundação
  1. Resolver C0-01 a C0-07 com Gabriel (30 min de alinhamento)
  2. DDL das 3 novas tabelas SQLite + migração
  3. tests/unit/test_router_v2.py (RED)
  4. core/router_v2.py (GREEN)

Dia 2 — AGENTE_PROFESSOR
  5. agents/schemas/professor.py
  6. tests/unit/test_agent_professor.py (RED)
  7. agents/agent_professor.py — etapas 1, 2 e 3 (GREEN)
  8. Guardrail LLM incerta

Dia 3 — Exercícios + Créditos
  9. tests/integration/test_enem_fetcher.py (RED)
  10. core/enem_fetcher.py (GREEN)
  11. agents/agent_exercicios.py — adaptar para 3 questões
  12. tests/integration/test_credits.py (RED)
  13. api.py — middleware de crédito (GREEN)

Dia 4 — Frontend + NPS
  14. frontend/index.html — rewrite (dark mode, scroll, XP, chips)
  15. POST /nps + GET /admin/metrics
  16. Chips de revisão (frontend + backend)

Dia 5 — Integração + Gate
  17. graph.py — integrar todos os nós v2
  18. docker-compose.yml — DEEPSEEK_API_KEY + variáveis novas
  19. Smoke test end-to-end: CA-01 a CA-10
  20. Deploy no DigitalOcean — teste com Catarina
```

Gate v2-S1: CA-01 a CA-10 passando. Catarina faz 10 buscas sem erro.

---

### Sprint v2-S2 — Semana seguinte ao lançamento

```
  1. HTTPS — Caddyfile atualizado após DNS propagar (C0-07 resolvida por Gabriel)
  2. SciELO HTTPStatusError — corrigir endpoint
  3. agent_dados.py — cobertura de testes ≥ 80%
  4. rss_fetcher.py — cobertura de testes ≥ 80%
  5. Base de temas de redação (início)
```

Gate v2-S2: HTTPS no ar. SciELO operacional.

---

## Definition of Done — v2

Um componente está pronto quando:

- [ ] Teste escrito antes do código (TDD — Red → Green → Refactor)
- [ ] `pytest --cov` ≥ 80% geral, 100% em guardrails e security
- [ ] Nenhum secret hardcoded
- [ ] `loguru` com `request_id` em toda função com I/O
- [ ] OWASP: input do usuário sempre em `<tema>` tag, `safe_fetch()` em toda chamada HTTP
- [ ] `pip-audit` sem CVE crítica
- [ ] `.env.example` atualizado com variável nova
- [ ] `docker-compose.yml environment:` atualizado com variável nova
- [ ] Gabriel validou output com caso real antes de avançar ao próximo bloco

---

## Mapa de Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| enem.dev com rate limit mais restritivo que documentado | Média | Alto (Etapa 4 sem questão real) | Self-hosting dos dados brutos do GitHub conforme PRD — implementar desde o início |
| DeepSeek V3 com latência > 8s para BR | Média | Alto (jornada lenta = Catarina abandona) | Groq como fallback automático já definido; medir P50 antes de definir primária (C0-03) |
| Migração SQLite v1→v2 em produção sem downtime | Baixa | Médio | `ALTER TABLE ADD COLUMN` são non-destructive; tabelas novas não afetam tabelas existentes |
| Cookie de sessão bloqueado em modo anônimo | Média | Baixo (XP some, crédito por IP funciona) | Créditos free baseados em IP como fallback; XP é só engajamento, não crítico |
| Catarina não usar o produto no feriado (03/06) | Baixa | Alto (critério mínimo de sucesso) | Deploy no IP direto sem HTTPS é aceitável para teste inicial — decisão já tomada no PRD |

---

*TECH BREAKDOWN — Estuda.IA v2.0 | Gabriel Rhama (PO) + Claude Code (Tech Lead) | 31/05/2026*
