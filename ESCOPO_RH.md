# Sistema de RH — Clínica de Psicologia

**Versão:** 1.0
**Data:** 2026-05-14
**Cliente:** Clínica de terapia psicológica
**Stack:** HTML single-file (frontend) + Supabase (Postgres + Auth + Storage) + Cloudflare Pages (hospedagem)

---

## 1. Visão Geral

Sistema web para gestão completa do ciclo de RH de uma clínica de psicologia: do recrutamento à folha de pagamento. Evolução do app atual `entrevistas_clinica.html`, mantendo o padrão visual (paleta azul `#1A4E6B` / `#2E86AB`, cards, badges coloridos por etapa).

### 1.1 Objetivos
- Centralizar candidatos, funcionários e pagamentos em um lugar só.
- Eliminar planilhas paralelas (`Controle_Candidatos_Clinica.xlsx`).
- Anexar documentos (CV, certificado ABA, contrato) junto do cadastro.
- Calcular pagamentos por tipo de vínculo (CLT, PJ, RPA, Bolsista) com lançamento manual de horas/sessões.
- Avisar sobre datas de pagamento e pendências.

### 1.2 Fora do escopo
- Módulo de agenda (apenas reusa o **modelo de dados** dia × horário para "Disponibilidade declarada").
- Holerite legal com cálculo de INSS/IRRF — sistema gera **recibo simplificado de pagamento**, cálculo fiscal oficial fica com contador.
- Bater ponto / controle de jornada em tempo real.
- App mobile nativo (web responsivo cobre).

### 1.3 Proteção de dados (resumo executivo)
- Acesso **somente com login e senha** — não há tela pública.
- Senhas **nunca** armazenadas em texto puro (bcrypt via Supabase Auth).
- HTTPS obrigatório em toda comunicação.
- Conformidade com **LGPD** (Lei 13.709/2018), incluindo dados sensíveis (saúde mental).
- Detalhamento técnico completo na §14.

---

## 2. Stack e Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend: HTML/CSS/JS puro (single-file, ~3000 linhas)    │
│  Hospedagem: Cloudflare Pages (grátis)                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            │  HTTPS + JWT
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Supabase                                                    │
│  ├── Postgres (banco)                                        │
│  ├── Auth (login e-mail/senha + magic link)                  │
│  ├── Storage (CVs, certificados, contratos)                  │
│  └── PostgREST (API REST automática)                         │
└─────────────────────────────────────────────────────────────┘
```

### 2.1 Justificativas técnicas
- **Single-file HTML** — mantém simplicidade de deploy, sem build step, fácil manutenção.
- **Supabase** — Postgres real + Auth + Storage prontos, sem escrever back-end.
- **Cloudflare Pages** — grátis, CDN global, deploy via git push.
- **RLS (Row Level Security)** — segurança no banco; cada usuário só vê o que pode.

---

## 3. Módulos

```
🏥 Sistema RH — Clínica
├── 🔐 Login
├── 📊 Painel
├── 📋 Recrutamento (5 abas: pipeline de candidatos)
├── 👥 Funcionários (4 abas: por status)
├── 💰 Pagamentos (fechamento mensal + histórico)
└── ⚙️ Configurações
```

---

## 4. Modelo de Dados (Postgres)

### 4.1 Tabela `usuarios`
Quem usa o sistema (gerenciado pelo Supabase Auth, espelhado aqui).

| Campo | Tipo | Obrigatório | Observação |
|---|---|---|---|
| `id` | uuid (PK) | ✅ | Vem do `auth.users` |
| `nome` | text | ✅ | |
| `email` | text | ✅ | Único |
| `papel` | enum | ✅ | `admin`, `rh`, `consulta` |
| `criado_em` | timestamptz | ✅ | default now() |

### 4.2 Tabela `candidatos`
Pipeline de recrutamento. Herda os campos do app atual + novos.

| Campo | Tipo | Obrig. | Notion equivalente | Observação |
|---|---|---|---|---|
| `id` | uuid (PK) | ✅ | id | |
| `nome` | text | ✅ | Nome | |
| `cargo` | text | ✅ | Cargo | Ex: "Psicóloga ABA", "Recepcionista" |
| `tipo` | enum | ✅ | Tipo | `Formada`, `Estudante` |
| `semestre` | text | ❌ | Semestre | Só se tipo=Estudante |
| `telefone` | text | ❌ | Telefone | Máscara `(11) 99999-0000` |
| `email` | text | ❌ | Email | Validar formato |
| `pretensao_salarial` | numeric | ❌ | Salário | Em R$ |
| `cv_recebido_por` | text | ❌ | CV Por | "WhatsApp", "Indicação", etc |
| `tem_aba` | enum | ❌ | ABA | `Sim`, `Não`, `Em andamento` |
| `especialidades` | text[] | ❌ | — | **NOVO** — Multi: Psicologia, ABA, Fono, TO, etc |
| `vinculo_desejado` | enum | ❌ | — | **NOVO** — `CLT`, `PJ`, `RPA`, `Bolsista` |
| `dias_disponiveis` | text[] | ❌ | Dias | `[Seg, Ter, Qua, Qui, Sex]` |
| `horarios_disponiveis` | jsonb | ❌ | Horários | **NOVO formato** — ver §4.7 |
| `data_entrevista` | timestamptz | ❌ | Entrevista | |
| `etapa` | enum | ✅ | Etapa | Ver §5.1 |
| `observacoes` | text | ❌ | Obs | Multi-linha |
| `cv_url` | text | ❌ | — | **NOVO** — Path no Supabase Storage |
| `certificado_aba_url` | text | ❌ | — | **NOVO** — Path no Storage |
| `criado_em` | timestamptz | ✅ | | |
| `atualizado_em` | timestamptz | ✅ | | |
| `funcionario_id` | uuid (FK) | ❌ | — | Preenchido quando contratado |

### 4.3 Tabela `funcionarios`
Pessoas efetivamente contratadas.

#### Dados pessoais
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `id` | uuid (PK) | ✅ | |
| `candidato_id` | uuid (FK) | ❌ | Origem (pode ser nulo se cadastrado direto) |
| `nome` | text | ✅ | |
| `cpf` | text | ✅ | Único, máscara `000.000.000-00` |
| `rg` | text | ❌ | |
| `data_nascimento` | date | ❌ | |
| `telefone` | text | ✅ | |
| `email` | text | ✅ | |
| `endereco` | jsonb | ❌ | `{cep, rua, num, bairro, cidade, uf}` |
| `foto_url` | text | ❌ | Avatar (storage) |

#### Dados contratuais
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `cargo` | text | ✅ | |
| `especialidades` | text[] | ✅ | |
| `registro_profissional` | text | ❌ | CRP, COREN, etc |
| `tipo_contrato` | enum | ✅ | `CLT`, `Estagiario_CLT`, `Estagiario_Bolsa`, `PJ`, `RPA` |
| `data_admissao` | date | ✅ | |
| `data_desligamento` | date | ❌ | Preenche ao desligar |
| `motivo_desligamento` | text | ❌ | |
| `status` | enum | ✅ | `Ativo`, `Ferias`, `Afastado`, `Desligado` |
| `carga_horaria_mensal` | numeric | ❌ | Em horas (220 padrão CLT) |
| `dia_pagamento` | int | ✅ | 1–31, ou `0` = último dia útil |
| `forma_pagamento` | enum | ✅ | `PIX`, `Transferencia`, `Dinheiro` |
| `chave_pix` | text | ❌ | |
| `banco` | text | ❌ | |
| `agencia` | text | ❌ | |
| `conta` | text | ❌ | |

#### Remuneração
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `salario_base` | numeric | ❌ | Para CLT/Bolsa: valor fixo mensal |
| `valor_hora` | numeric | ❌ | Para PJ/RPA por hora |
| `valor_sessao` | numeric | ❌ | Para PJ/RPA por sessão |
| `adicional_aba` | numeric | ❌ | Por sessão ABA |
| `beneficios` | jsonb | ❌ | `{vt: 220, vr: 600, plano_saude: 350}` |

#### Disponibilidade declarada (reusa modelo CALC)
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `disponibilidade` | jsonb | ❌ | Ver formato §4.7 |

#### Anexos
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `cv_url` | text | ❌ | |
| `certificado_aba_url` | text | ❌ | |
| `contrato_url` | text | ❌ | Contrato assinado |
| `ctps_url` | text | ❌ | Carteira de trabalho (CLT) |
| `rg_url` | text | ❌ | |
| `cpf_url` | text | ❌ | |
| `comprovante_residencia_url` | text | ❌ | |

#### Auditoria
| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `observacoes` | text | ❌ | |
| `criado_em` | timestamptz | ✅ | |
| `atualizado_em` | timestamptz | ✅ | |

### 4.4 Tabela `pagamentos`
Um registro por funcionário × competência (mês/ano).

| Campo | Tipo | Obrig. | Observação |
|---|---|---|---|
| `id` | uuid (PK) | ✅ | |
| `funcionario_id` | uuid (FK) | ✅ | |
| `competencia` | text | ✅ | Formato `YYYY-MM` |
| `tipo_contrato_snapshot` | enum | ✅ | Snapshot do tipo no momento (caso mude depois) |
| `salario_base` | numeric | ❌ | Snapshot |
| `valor_hora` | numeric | ❌ | Snapshot |
| `valor_sessao` | numeric | ❌ | Snapshot |
| `horas_trabalhadas` | numeric | ❌ | Lançamento manual |
| `horas_extras` | numeric | ❌ | Lançamento manual |
| `sessoes_realizadas` | int | ❌ | Lançamento manual |
| `sessoes_aba` | int | ❌ | Lançamento manual |
| `bonus` | numeric | ❌ | Bônus avulso |
| `descontos` | numeric | ❌ | Faltas, adiantamentos |
| `descricao_descontos` | text | ❌ | Justificativa |
| `beneficios_snapshot` | jsonb | ❌ | VT, VR, etc |
| `valor_bruto` | numeric | ✅ | Calculado |
| `valor_liquido` | numeric | ✅ | Calculado (bruto − descontos) |
| `status` | enum | ✅ | `Rascunho`, `Aprovado`, `Pago` |
| `data_prevista` | date | ✅ | Calculada a partir de `dia_pagamento` + competência |
| `data_efetiva` | date | ❌ | Quando foi pago de fato |
| `comprovante_url` | text | ❌ | Print do PIX/TED |
| `recibo_url` | text | ❌ | PDF gerado pelo sistema |
| `observacoes` | text | ❌ | |
| `criado_em` | timestamptz | ✅ | |
| `aprovado_em` | timestamptz | ❌ | |
| `pago_em` | timestamptz | ❌ | |

### 4.5 Tabela `configuracoes`
Singleton com parâmetros do sistema.

| Campo | Tipo | Observação |
|---|---|---|
| `id` | int (PK) | sempre 1 |
| `nome_clinica` | text | |
| `cnpj` | text | |
| `logo_url` | text | |
| `carga_horaria_padrao_clt` | numeric | default 220 |
| `feriados` | date[] | Lista de feriados do ano |
| `cargos_disponiveis` | text[] | Para autocomplete |
| `especialidades_disponiveis` | text[] | Para multi-select |

### 4.6 Tabela `historico` (auditoria opcional)
Log de mudanças críticas.

| Campo | Tipo |
|---|---|
| `id` | uuid (PK) |
| `usuario_id` | uuid (FK) |
| `entidade` | text (`candidato`, `funcionario`, `pagamento`) |
| `entidade_id` | uuid |
| `acao` | text (`criou`, `atualizou`, `aprovou_pagamento`, etc) |
| `dados_antes` | jsonb |
| `dados_depois` | jsonb |
| `criado_em` | timestamptz |

### 4.7 Formato de `disponibilidade` (JSONB)

Reusa o modelo do CALC: dia da semana × bloco de 10 min entre 08:00–18:00.

```json
{
  "Seg": ["08:00-12:10", "13:00-18:00"],
  "Ter": ["08:00-12:10"],
  "Qua": ["13:00-18:00"],
  "Qui": [],
  "Sex": ["08:00-18:00"]
}
```

Ou em formato simplificado por turno:

```json
{
  "Seg": ["manha", "tarde"],
  "Ter": ["manha"],
  "Qua": ["tarde"],
  "Qui": [],
  "Sex": ["integral"]
}
```

**Decisão recomendada:** começar com turnos (manha/tarde/integral) — UI mais simples — e migrar para blocos de 10 min se a clínica pedir.

---

## 5. Regras de Negócio

### 5.1 Etapas do candidato
```
CV recebido
   ↓
Agendada Triagem
   ↓
Entrevista Agendada
   ↓
Aprovada ──────────────→ Aguardando Documentação ──→ Contratada (→ vira Funcionário)
   ↓
Reprovada / Declinou / Sem Disponibilidade / Banco
```

### 5.2 Transição "Contratada → Funcionário"
Ao mover candidato para `Contratada`:
1. Modal abre com wizard de 3 passos:
   - **Passo 1:** confirmar/completar dados pessoais (puxa do candidato)
   - **Passo 2:** preencher dados contratuais (tipo, salário, dia de pagamento)
   - **Passo 3:** upload de documentos (contrato, RG, CPF)
2. Cria registro em `funcionarios`.
3. Atualiza `candidatos.funcionario_id` apontando para o novo registro.
4. Candidato some das abas de pipeline ativo, fica disponível em "Encerrados → Contratados".

### 5.3 Cálculo do `valor_bruto` por tipo de contrato

**CLT / Estagiário CLT / Bolsista:**
```
valor_bruto = salario_base
            + (horas_extras × (salario_base / carga_horaria_mensal) × 1.5)
            + (sessoes_aba × adicional_aba)
            + bonus
            + soma(beneficios)
```

**PJ por hora:**
```
valor_bruto = (horas_trabalhadas × valor_hora)
            + (sessoes_aba × adicional_aba)
            + bonus
```

**PJ por sessão / RPA:**
```
valor_bruto = (sessoes_realizadas × valor_sessao)
            + (sessoes_aba × adicional_aba)
            + bonus
```

**`valor_liquido` em todos:**
```
valor_liquido = valor_bruto - descontos
```

(Cálculo de INSS/IRRF fica com contador. Sistema só registra o que foi pago.)

### 5.4 Cálculo de `data_prevista` de pagamento
```
1. Pega competencia + dia_pagamento
2. Se dia_pagamento == 0: usa último dia útil do mês
3. Senão: usa o dia X do mês seguinte (folha de maio paga em junho)
4. Se cair em sábado/domingo/feriado: antecipa para o dia útil anterior
```

### 5.5 Fechamento mensal
Ação batch na tela de Pagamentos:
1. Usuário escolhe competência (ex: 2026-05).
2. Sistema lista todos os funcionários **Ativos** naquela competência.
3. Pra cada um, cria registro `pagamento` em `Rascunho` com valores base preenchidos.
4. Usuário ajusta horas/sessões/descontos um a um.
5. Aprovação individual ou em lote.
6. Após aprovado, status vira `Aprovado` e pode ser marcado como `Pago` quando o PIX/transferência for feito.

### 5.6 Validações
- Não pode criar 2 pagamentos pra mesmo funcionário × competência.
- Funcionário desligado não entra no fechamento de meses posteriores ao desligamento.
- Não pode editar pagamento com status `Pago` (só admin pode reverter).
- CPF único entre funcionários.
- E-mail válido em candidatos e funcionários.

---

## 6. UI / UX

### 6.1 Princípios de design
- **Continuidade visual** com `entrevistas_clinica.html`: paleta azul, cards, badges arredondados, tabelas com hover.
- **Densidade alta** — clínica vai usar no dia a dia, sem tempo pra scroll desnecessário.
- **Mobile responsivo**, mas otimizado pra desktop (uso primário em recepção/RH).
- **Feedback imediato**: toast no canto superior pra cada ação (salvou, aprovou, erro).
- **Confirmação em ações destrutivas** (excluir, desligar, reverter pagamento) com modal "tem certeza?".

### 6.2 Paleta de cores
```
Primário:        #1A4E6B  (header, botões principais)
Secundário:      #2E86AB  (hover, badges ativos)
Sucesso:         #22C55E  (aprovado, pago, ativo)
Atenção:         #F59E0B  (rascunho, aguardando)
Erro/Crítico:    #EF4444  (atrasado, reprovado, desligado)
Roxo:            #8B5CF6  (sincronização, ações secundárias)
Fundo:           #F0F4F8
Texto:           #1A1A2E
Texto secundário: #64748B
Borda:           #E2E8F0
```

### 6.3 Tipografia
- Família: `Arial, sans-serif` (mesma do app atual).
- Tamanhos: 10px (label), 12px (corpo pequeno), 14px (corpo), 18px (h2), 26px (números de card), 32px (h1).

### 6.4 Componentes globais
- **Header fixo**: logo + nome da clínica à esquerda, avatar/menu do usuário à direita.
- **Tabs principais**: barra abaixo do header com ícones emoji + label + badge de contagem.
- **Status banner**: faixa colorida que aparece no topo após ações (info azul, ok verde, warn amarelo, erro vermelho).
- **Toast**: notificação flutuante canto superior direito, some em 4s.
- **Modal overlay**: fundo preto translúcido + caixa branca centralizada com max-width 720px.
- **Drawer lateral**: pra edição de ficha (entra da direita, ocupa 600px).

### 6.5 Tela: Login

```
┌─────────────────────────────────────────────┐
│                                             │
│              🏥                              │
│        Sistema RH — Clínica                 │
│                                             │
│    ┌─────────────────────────────────┐     │
│    │ E-mail                          │     │
│    └─────────────────────────────────┘     │
│    ┌─────────────────────────────────┐     │
│    │ Senha                       👁  │     │
│    └─────────────────────────────────┘     │
│                                             │
│    ☐ Manter conectado neste dispositivo    │
│                                             │
│    [    🔐 Entrar    ]                      │
│                                             │
│    Esqueci minha senha                      │
│                                             │
│    🔒 Conexão segura HTTPS                  │
│                                             │
└─────────────────────────────────────────────┘
```

**Comportamento:**
- Fundo gradiente azul `#1A4E6B → #2E86AB`.
- Card branco central, sombra suave.
- Validação de e-mail no formato.
- Senha mascarada por padrão, ícone 👁 alterna visibilidade.
- **"Esqueci minha senha"** envia link de redefinição com expiração de 1h via Supabase.
- **"Manter conectado"** estende sessão de 1h para 30 dias (refresh token).
- Após **5 tentativas erradas em 15 minutos**, bloqueio temporário de 30 minutos com mensagem clara.
- **Sem opção de cadastro público** — usuários são convidados via tela de Configurações por um admin.
- **Sem login com Google/GitHub/social** (decisão de segurança — dado sensível de saúde).

### 6.5.1 Primeiro acesso (convite)
1. Admin cadastra novo usuário em Configurações com e-mail + papel.
2. Supabase envia e-mail com link de **definição de senha** (expira em 24h).
3. Usuário clica, define senha forte, faz login pela primeira vez.
4. Sistema força aceite dos **Termos de Uso e Política de Privacidade** antes de entrar.

### 6.5.2 Política de senha
- Mínimo **10 caracteres**.
- Pelo menos 1 letra maiúscula, 1 minúscula, 1 número.
- Não pode conter o nome ou e-mail do usuário.
- Indicador visual de força (fraca/média/forte) ao digitar.
- Recomendação de uso de gerenciador de senhas (texto informativo).

### 6.5.3 Sessão
- Token JWT do Supabase com expiração de **1h** (refresh automático até 30 dias com "Manter conectado").
- Logout limpa token local e revoga no servidor.
- **Logout automático após 2h de inatividade** (com aviso de 1 minuto).
- Sessão única por dispositivo opcional (configurável depois).

### 6.6 Tela: Painel

```
┌────────────────────────────────────────────────────────────────┐
│  🏥 Sistema RH — Clínica          [Maria 👤▼]                  │
├────────────────────────────────────────────────────────────────┤
│  📊 Painel | 📋 Recrutamento | 👥 Funcionários | 💰 Pagamentos │
├────────────────────────────────────────────────────────────────┤
│  ┌──────┬──────┬──────┬──────┬──────┬──────┐                  │
│  │ 12   │ 8    │ 25   │ 3    │ R$   │ 2    │                  │
│  │ Cand.│ Em   │ Func.│ Pag. │ 48k  │ Pag. │                  │
│  │ Ativ.│ Triag│ Ativ.│ Próx.│ Mês  │ Atras│                  │
│  └──────┴──────┴──────┴──────┴──────┴──────┘                  │
│                                                                │
│  ┌─────────────────────────┬────────────────────────────────┐ │
│  │ Próximos pagamentos     │ Alertas                        │ │
│  │ ─────────────────────── │ ──────────────────────────────│ │
│  │ • João Silva — 15/06    │ ⚠️ 2 pagamentos atrasados      │ │
│  │   R$ 3.500 — em 2 dias  │ ⚠️ 3 funcionários sem disp.    │ │
│  │ • Ana Lima — 20/06      │ 📋 5 candidatos parados +15 dias│ │
│  │   R$ 4.200 — em 7 dias  │                                │ │
│  └─────────────────────────┴────────────────────────────────┘ │
│                                                                │
│  ┌─────────────────────────┬────────────────────────────────┐ │
│  │ Candidatos por etapa    │ Funcionários por vínculo       │ │
│  │ [gráfico de barras]     │ [gráfico pizza]                │ │
│  └─────────────────────────┴────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘
```

**Cards de KPI** (clicáveis, levam para a aba correspondente):
1. Candidatos ativos (em qualquer etapa do pipeline)
2. Em triagem/entrevista
3. Funcionários ativos
4. Pagamentos próximos (7 dias)
5. Total da folha do mês corrente
6. Pagamentos atrasados

### 6.7 Tela: Recrutamento

Mantém estrutura atual com abas + adições:

```
┌────────────────────────────────────────────────────────────────┐
│  📋 CV Recebido (5) | ⏳ Em Andamento (8) | ✅ Aprovação (2)   │
│  | 🚫 Encerrados (12) | 🗂️ Banco (45)                          │
├────────────────────────────────────────────────────────────────┤
│  🔍 [Buscar...] [Etapa ▼] [Tipo ▼] [Vínculo ▼] [Dia ▼] [Limpar]│
│                                          [+ Novo Candidato]    │
├────────────────────────────────────────────────────────────────┤
│  Nome ↕  | Cargo ↕ | Vínculo | Tipo | Disp. | Entr. | Etapa ↕ │
│ ──────────────────────────────────────────────────────────────│
│  Ana S.  | Psicó.  | [PJ]    | Form.| S T Q | 12/06 | [CV]    │
│          | 📎 CV    📎 ABA                          [✏️] [🗑️]  │
│  ...                                                           │
└────────────────────────────────────────────────────────────────┘
```

**Novidades vs versão atual:**
- Coluna "Vínculo" (CLT, PJ, RPA, Bolsista) com badge colorido.
- Ícones 📎 indicando se tem CV e certificado ABA anexados (clique abre preview).
- Botão "Contratar" aparece quando etapa = "Aprovada" ou "Aguardando Documentação".

### 6.8 Modal: Cadastro/Edição de Candidato

Estrutura em **seções colapsáveis** (acordeão), por padrão tudo aberto:

```
┌── Modal ─────────────────────────────────────────────────┐
│  ➕ Novo Candidato                                    [✕] │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ▼ 👤 Dados Pessoais e Profissionais                    │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Nome completo *           [_________________]     │  │
│  │ Cargo *      [______]  Tipo * [Formada ▼]        │  │
│  │ Telefone     [______]  E-mail [______]            │  │
│  │ Salário pret. [R$___]  CV recebido por [______]  │  │
│  │ Vínculo desejado *  [⚪ CLT ⚪ PJ ⚪ RPA ⚪ Bolsa]│  │
│  │ Especialidades * [☐ Psico ☐ ABA ☐ Fono ☐ TO]    │  │
│  │ Possui curso ABA  [Selecione ▼]                  │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ▼ 📅 Disponibilidade                                   │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Dias: [☐ Seg ☐ Ter ☐ Qua ☐ Qui ☐ Sex]            │  │
│  │ Horários:                                         │  │
│  │  ☀️ Manhã  08:00–12:10  [☐ Seg ☐ Ter ☐ Qua...]   │  │
│  │  🌤️ Tarde  13:00–18:00  [☐ Seg ☐ Ter ☐ Qua...]   │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ▼ 📎 Anexos                                            │
│  ┌───────────────────────────────────────────────────┐  │
│  │ CV * [📁 Selecionar arquivo... ] (PDF/DOC, máx 10MB)│  │
│  │   ✅ cv_ana_silva.pdf (2.3 MB) [🗑️ remover]       │  │
│  │ Certificado ABA [📁 Selecionar... ] (PDF/JPG/PNG) │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│  ▼ 📝 Etapa e Observações                               │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Etapa atual *  [CV recebido ▼]                    │  │
│  │ Data entrevista  [📅 ___]  Hora [⏰ ___]          │  │
│  │ Observações                                       │  │
│  │ [_______________________________]                 │  │
│  │ [_______________________________]                 │  │
│  └───────────────────────────────────────────────────┘  │
│                                                          │
│              [Cancelar]  [💾 Salvar Candidato]          │
└──────────────────────────────────────────────────────────┘
```

**Comportamentos:**
- Campos obrigatórios marcados com `*`.
- Validação em tempo real: e-mail formato, telefone máscara, salário só números.
- Upload com preview: PDF mostra ícone + nome, imagem mostra thumbnail.
- Auto-save de rascunho a cada 30s (chave `rascunho_candidato_{id}` em localStorage).
- Botão "Contratar este candidato" aparece se etapa = `Aprovada` ou `Aguardando Documentação`.

### 6.9 Tela: Funcionários

```
┌────────────────────────────────────────────────────────────────┐
│  ✅ Ativos (25) | 🏖️ Férias (2) | 🤕 Afastados (1) | 🚫 Deslig.│
├────────────────────────────────────────────────────────────────┤
│  🔍 [Buscar...] [Cargo ▼] [Vínculo ▼] [Especialidade ▼]        │
│                                       [+ Novo Funcionário]     │
├────────────────────────────────────────────────────────────────┤
│  Foto | Nome ↕         | Cargo    | Vínculo | Admissão | Próx. │
│       |                |          |         |          | Pgto  │
│ ──────────────────────────────────────────────────────────────│
│  👤   | Ana Silva      | Psicól.  | [PJ]    | 12/03/24 | 05/06 │
│       | CRP 06/12345                                           │
│       | 📎📎📎                            [✏️] [💰] [🚫]       │
│  ...                                                           │
└────────────────────────────────────────────────────────────────┘
```

**Ações por linha:**
- ✏️ Editar (abre drawer lateral)
- 💰 Ver histórico de pagamentos
- 🚫 Desligar (modal de confirmação com data + motivo)

### 6.10 Drawer: Ficha do Funcionário

Drawer lateral 600px que abre da direita ao clicar ✏️. Abas internas:

```
┌── Ficha: Ana Silva ──────────────────────[✕]┐
│  👤 Dados | 📄 Contrato | 📎 Docs | 💰 Pgtos│
├──────────────────────────────────────────────┤
│  [conteúdo da aba selecionada]              │
│                                              │
│  ...campos editáveis em linhas...            │
│                                              │
├──────────────────────────────────────────────┤
│              [Cancelar]  [💾 Salvar]         │
└──────────────────────────────────────────────┘
```

**Aba "👤 Dados":** dados pessoais + contato + endereço + foto.
**Aba "📄 Contrato":** cargo, vínculo, datas, status, carga horária, dia/forma de pagamento, dados bancários, disponibilidade.
**Aba "📎 Docs":** lista de anexos com botão de upload/download/excluir.
**Aba "💰 Pgtos":** tabela de pagamentos do funcionário com status + valores.

### 6.11 Tela: Pagamentos

```
┌────────────────────────────────────────────────────────────────┐
│  💰 Pagamentos                                                 │
├────────────────────────────────────────────────────────────────┤
│  Competência: [Maio/2026 ▼]    [🔄 Gerar fechamento do mês]   │
│  Status: [Todos ▼] [Rascunho ▼] [Aprovado ▼] [Pago ▼]         │
├────────────────────────────────────────────────────────────────┤
│  Total bruto: R$ 48.350  |  Total líquido: R$ 46.120          │
│  Pagos: 12  |  Aprovados: 8  |  Rascunho: 5                    │
├────────────────────────────────────────────────────────────────┤
│  ☐ | Funcionário    | Vínc.| Bruto | Líq.   | Prev.  | Status │
│ ──────────────────────────────────────────────────────────────│
│  ☐ | Ana Silva      | PJ   | 4.200 | 4.200  | 05/06  | [✓Pgo] │
│  ☐ | João Costa     | CLT  | 3.500 | 3.200  | 05/06  | [⏳Apr]│
│  ☐ | Maria Lima     | RPA  | 1.800 | 1.620  | 10/06  | [📝Ras]│
│                                          [✏️] [👁️] [💵Pagar] │
│  ...                                                           │
├──────────────────────────────────────────────────────────────│
│  [Aprovar selecionados] [Marcar como pago] [Exportar CSV]    │
└────────────────────────────────────────────────────────────────┘
```

### 6.12 Modal: Editar Pagamento

```
┌── Pagamento — Ana Silva / Mai 2026 ──────────────────[✕]──┐
│                                                            │
│  Vínculo: PJ por sessão                                    │
│  Valor sessão: R$ 120,00                                   │
│                                                            │
│  ─── Lançamentos do mês ───                                │
│  Sessões realizadas    [_35_]                              │
│  Sessões ABA (extras)  [__8_]  × R$ 30,00 = R$ 240,00     │
│  Horas extras          [____]  (não aplicável a PJ)       │
│  Bônus                 [R$___]                             │
│  Descontos             [R$___]  Motivo [_______________]   │
│                                                            │
│  ─── Cálculo ───                                           │
│  Sessões: 35 × R$ 120,00      =  R$ 4.200,00              │
│  ABA:      8 × R$  30,00      =  R$   240,00              │
│  Bônus:                       =  R$     0,00              │
│  Descontos:                   = -R$     0,00              │
│  ─────────────────────────────────────────                 │
│  Total bruto:                   R$ 4.440,00                │
│  Total líquido:                 R$ 4.440,00                │
│                                                            │
│  Data prevista: 05/06/2026 (5º dia útil)                   │
│  Observações [________________________]                    │
│                                                            │
│  [Cancelar] [Salvar Rascunho] [✅ Aprovar]                │
└────────────────────────────────────────────────────────────┘
```

### 6.13 Tela: Configurações

```
┌────────────────────────────────────────────────────────────┐
│  ⚙️ Configurações                                          │
├────────────────────────────────────────────────────────────┤
│  ▼ 🏥 Dados da Clínica                                    │
│     Nome [_______]  CNPJ [_______]  Logo [📁 upload]      │
│                                                            │
│  ▼ 💼 Cargos e Especialidades                             │
│     Cargos:           [+ adicionar]                        │
│       • Psicóloga ABA  [🗑️]                                │
│       • Recepcionista  [🗑️]                                │
│     Especialidades:   [+ adicionar]                        │
│       • Psicologia    [🗑️]                                 │
│       • ABA           [🗑️]                                 │
│                                                            │
│  ▼ 📅 Feriados {ano corrente}                             │
│     [+ adicionar feriado]                                  │
│       • 01/01 Confraternização Universal  [🗑️]            │
│       • 25/12 Natal                       [🗑️]             │
│                                                            │
│  ▼ 👥 Usuários do sistema                                 │
│     [+ convidar usuário por e-mail]                        │
│       • maria@clinica.com    [admin] [🗑️]                 │
│       • joao@clinica.com     [rh]    [🗑️]                 │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 7. Permissões (RLS no Supabase)

| Papel | Candidatos | Funcionários | Pagamentos | Configurações |
|---|---|---|---|---|
| `admin` | CRUD | CRUD | CRUD + aprovar + reverter | CRUD |
| `rh` | CRUD | CRUD | CRUD + aprovar | Leitura |
| `consulta` | Leitura | Leitura | Leitura | Leitura |

Políticas RLS:
```sql
-- Exemplo: pagamentos podem ser inseridos/editados por admin e rh
create policy "rh_e_admin_editam_pagamentos" on pagamentos
  for all using (
    auth.jwt() ->> 'papel' in ('admin', 'rh')
  );

-- Pagamento pago só admin pode editar
create policy "pago_so_admin" on pagamentos
  for update using (
    status != 'Pago' or auth.jwt() ->> 'papel' = 'admin'
  );
```

---

## 8. Anexos (Supabase Storage)

### 8.1 Buckets
```
candidatos/
├── {candidato_id}/cv.pdf
└── {candidato_id}/certificado_aba.pdf

funcionarios/
├── {funcionario_id}/cv.pdf
├── {funcionario_id}/certificado_aba.pdf
├── {funcionario_id}/contrato.pdf
├── {funcionario_id}/ctps.pdf
├── {funcionario_id}/rg.pdf
├── {funcionario_id}/cpf.pdf
├── {funcionario_id}/comprovante_residencia.pdf
└── {funcionario_id}/foto.jpg

pagamentos/
├── {pagamento_id}/comprovante.pdf
└── {pagamento_id}/recibo.pdf
```

### 8.2 Regras
- Tamanho máximo por arquivo: 10 MB.
- Tipos aceitos: PDF, JPG, PNG, DOC, DOCX.
- URLs assinadas (signed URLs) com expiração de 1h pra download.
- Apenas usuários autenticados acessam.

---

## 9. Notificações e Alertas

Sem e-mail/push externo no MVP — só visuais no painel.

### 9.1 Tipos
| Alerta | Critério | Onde aparece |
|---|---|---|
| Pagamento próximo | data_prevista entre hoje e +3 dias | Painel + card amarelo |
| Pagamento atrasado | data_prevista < hoje e status != Pago | Painel + card vermelho |
| Candidato parado | sem mudança de etapa há +15 dias | Recrutamento + ícone ⏰ na linha |
| Funcionário sem disponibilidade | disponibilidade vazia | Funcionários + ícone ⚠️ |
| Documento faltando | sem CV ou contrato | Drawer da ficha + aba "📎 Docs" destacada |

---

## 10. Fluxos principais (passo a passo)

### 10.1 Fluxo: Cadastrar candidato → Contratar
1. Usuário clica "+ Novo Candidato" na aba Recrutamento.
2. Preenche modal, anexa CV, salva.
3. Candidato aparece em "CV Recebido".
4. Usuário muda etapa: CV → Triagem → Entrevista → Aprovada.
5. Quando aprova, botão "Contratar" aparece.
6. Wizard de 3 passos: completa dados pessoais, define contrato, anexa documentos.
7. Sistema cria funcionário, marca candidato como "Contratada" e movimenta pra "Encerrados".

### 10.2 Fluxo: Fechar folha do mês
1. Usuário entra em Pagamentos.
2. Seleciona competência (ex: Maio/2026).
3. Clica "🔄 Gerar fechamento do mês".
4. Sistema cria 1 registro de pagamento por funcionário ativo, status `Rascunho`, valores base preenchidos.
5. Usuário abre cada um e ajusta horas/sessões/descontos.
6. Após revisar, seleciona todos e clica "Aprovar selecionados".
7. No dia do pagamento, faz PIX/transferência, volta no sistema, marca como "Pago" e (opcional) anexa comprovante.

### 10.3 Fluxo: Desligar funcionário
1. Na lista de funcionários, clica 🚫 na linha.
2. Modal pede: data de desligamento, motivo (demissão, pedido, fim de contrato).
3. Confirma.
4. Funcionário muda pra status `Desligado`, some das listas de fechamento futuras.
5. Histórico de pagamentos preservado.

---

## 11. Roadmap de implementação

### Fase 1 — Fundação (3 semanas)
- [ ] Setup Supabase (auth, banco, storage, RLS)
- [ ] Migrar dados do Notion atual pra Postgres
- [ ] Login
- [ ] Tela de Recrutamento (refatorada com Supabase no lugar do Notion)
- [ ] Upload de CV e certificado ABA
- [ ] Painel básico (KPIs principais)

### Fase 2 — Funcionários (3 semanas)
- [ ] Tabela `funcionarios` + RLS
- [ ] Tela de listagem com filtros
- [ ] Drawer de ficha com 4 abas
- [ ] Wizard "Contratar candidato"
- [ ] Upload de documentos contratuais
- [ ] Disponibilidade declarada (modelo CALC)
- [ ] Desligamento

### Fase 3 — Pagamentos (4 semanas)
- [ ] Tabela `pagamentos` + RLS
- [ ] Cálculo por tipo de contrato (5 fórmulas)
- [ ] Geração de fechamento mensal em lote
- [ ] Modal de edição com cálculo em tempo real
- [ ] Aprovação individual e em lote
- [ ] Marcar como pago + anexar comprovante
- [ ] Recibo simplificado em PDF (jsPDF)
- [ ] Cálculo de data prevista com ajuste pra dia útil

### Fase 4 — Polimento (2 semanas)
- [ ] Painel completo (gráficos, alertas)
- [ ] Tela de Configurações
- [ ] Notificações visuais
- [ ] Exportações CSV em todas as listas
- [ ] Histórico/auditoria de mudanças
- [ ] Testes manuais com a clínica
- [ ] Documentação de uso

**Total estimado: ~12 semanas (3 meses).**

---

## 12. Checklist de aceite (definition of done)

- [ ] Cadastro de candidato com anexos funciona
- [ ] Pipeline de etapas com filtros e busca
- [ ] Conversão de candidato em funcionário via wizard
- [ ] Cadastro completo de funcionário com 4 abas
- [ ] Cálculo correto pra cada um dos 5 tipos de contrato
- [ ] Fechamento mensal em lote
- [ ] Aprovação e marcação de pagamento
- [ ] Geração de recibo PDF
- [ ] Painel com KPIs e alertas
- [ ] Login funcional com 3 papéis
- [ ] Mobile responsivo (testado em 360px e 768px)
- [ ] Backup automático do Supabase configurado
- [ ] Domínio próprio apontando pra Cloudflare Pages
- [ ] Treinamento da equipe da clínica (1 sessão de 1h)

---

## 13. Riscos e mitigações

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Cliente pedir cálculo fiscal real (INSS/IRRF) | Média | Alto | Deixar claro no contrato que é "recibo simplificado", não holerite |
| Estouro de plano grátis do Supabase | Baixa | Médio | Monitorar uso; migração pra Pro custa US$ 25/mês |
| Perda de dados | Baixa | Crítico | Backup automático Supabase + export CSV manual mensal |
| Mudança de regras trabalhistas | Média | Médio | Sistema é interno, não emite documentos legais — fica fora do risco |
| Cliente trocar de banco/PIX | Alta | Baixo | Dados bancários editáveis na ficha |

---

## 14. Segurança e Proteção de Dados (LGPD)

### 14.1 Classificação dos dados tratados

O sistema lida com dados de **três categorias** segundo a LGPD:

| Categoria | Exemplos | Tratamento exigido |
|---|---|---|
| **Pessoal comum** | Nome, e-mail, telefone, cargo | Base legal: execução de contrato (art. 7º, V) |
| **Pessoal sensível** | CPF, RG, dados bancários | Base legal: cumprimento de obrigação legal (art. 11, II, a) |
| **Dado de saúde (indireto)** | Especialidade ABA, registro CRP, vínculo com clínica de psicologia | **Categoria especial** — base legal: cumprimento de obrigação legal trabalhista (art. 11, II, a) + medidas de segurança reforçadas |

> **Importante:** o sistema não armazena prontuários de pacientes, mas o vínculo com clínica de psicologia já é considerado dado sensível por associação.

### 14.2 Princípios da LGPD aplicados

| Princípio | Como o sistema cumpre |
|---|---|
| **Finalidade** | Dados só usados pra gestão de RH da clínica. Termos de uso explicitam isso. |
| **Adequação** | Cada campo coletado tem propósito documentado neste escopo. |
| **Necessidade** | Coleta mínima — só campos efetivamente usados. Sem coleta "por garantia". |
| **Livre acesso** | Funcionário pode pedir cópia dos próprios dados (export JSON na tela de perfil — fase 4). |
| **Qualidade** | Edição permitida; histórico de alterações em auditoria. |
| **Transparência** | Política de privacidade obrigatória no primeiro acesso. |
| **Segurança** | Ver §15.4 abaixo. |
| **Prevenção** | Sistema de alertas + logs de acesso. |
| **Não discriminação** | Sem uso de dados pra decisões automatizadas. |
| **Responsabilização** | Logs de auditoria, política documentada, controlador identificado. |

### 14.3 Autenticação e autorização

#### Login
- **E-mail + senha** via Supabase Auth.
- Senhas armazenadas com **bcrypt** (hashing forte, fator 10) — Supabase faz por padrão, sem texto puro em lugar nenhum.
- **HTTPS obrigatório** (Cloudflare força TLS 1.3).
- **Rate limiting** no login: 5 tentativas por 15 min → bloqueio 30 min.
- **Sem registro público** — só admins criam usuários.
- **Sem login social** (decisão consciente: dado sensível não atravessa terceiros).

#### Recuperação de senha
- Link por e-mail com **expiração de 1h**.
- Token de uso único.
- E-mail de notificação após troca bem-sucedida.

#### Política de senha forte
- 10+ caracteres, maiúscula, minúscula, número.
- Sem palavras comuns ou dados pessoais do usuário.
- Sem reuso das últimas 3 senhas (Supabase suporta).

#### Sessão
- JWT com expiração de 1h, refresh token de 30 dias (opcional via "Manter conectado").
- **Logout por inatividade** após 2h.
- Revogação imediata no logout (lista de tokens revogados).

#### Autorização (3 papéis)
- **admin**: tudo, incluindo gerenciar usuários e reverter pagamentos pagos.
- **rh**: cadastrar candidatos/funcionários, fechar folha, aprovar pagamentos.
- **consulta**: apenas leitura (ex: contador externo).
- Aplicado via **Row Level Security (RLS) no Postgres** — segurança no banco, não só na UI. Mesmo se alguém burlar o frontend, o banco recusa.

### 14.4 Medidas técnicas de segurança

| Camada | Medida |
|---|---|
| **Transporte** | HTTPS/TLS 1.3 obrigatório (Cloudflare) |
| **Autenticação** | bcrypt para senhas, JWT para sessão, MFA opcional (fase futura) |
| **Autorização** | RLS no Postgres por papel + ownership |
| **Armazenamento** | Postgres com criptografia em repouso (Supabase usa AES-256) |
| **Backups** | Backups automáticos diários (Supabase) + export manual mensal CSV/JSON |
| **Storage de anexos** | URLs assinadas com expiração de 1h, bucket privado |
| **Frontend** | Content Security Policy (CSP) headers; sanitização de inputs |
| **Injeção** | Queries parametrizadas (PostgREST faz por padrão) |
| **XSS** | Escape automático de saídas, sem `innerHTML` de dado de usuário |
| **CSRF** | JWT em header (não em cookie) elimina risco |
| **Logs** | Tabela `historico` registra ações críticas (criar/editar/excluir/aprovar) |
| **Rate limiting** | Login e endpoints sensíveis (Supabase faz nativamente) |
| **Validação** | No frontend e no banco (constraints + RLS) — defesa em profundidade |

### 14.5 Direitos do titular (LGPD art. 18)

Implementação por fase:

| Direito | MVP | Pós-MVP |
|---|---|---|
| Confirmação de tratamento | ✅ Termos de uso | — |
| Acesso aos dados | ✅ Visualização na ficha | Export JSON |
| Correção | ✅ Edição da ficha | — |
| Anonimização/eliminação | Manual via admin | Botão "Excluir meus dados" |
| Portabilidade | ✅ Export CSV | Export JSON estruturado |
| Eliminação após fim do tratamento | Manual após desligamento + prazo legal | Automatização |
| Informação sobre compartilhamento | ✅ Política | — |
| Revogação de consentimento | N/A (base é obrigação legal, não consentimento) | — |

### 14.6 Retenção de dados
- **Funcionário ativo**: dados mantidos enquanto vinculado.
- **Funcionário desligado**: mantém por **5 anos** após desligamento (prazo CLT/Receita) e depois é anonimizado.
- **Candidato não contratado**: mantém por **2 anos** ou até pedido de exclusão.
- **Anexos**: mesma regra do registro principal.

### 14.7 Tratamento de incidentes (vazamento de dados)

Procedimento documentado (entregue junto do sistema):

1. **Detecção** (logs de acesso anômalo, aviso de Supabase, denúncia).
2. **Contenção imediata** (revogar tokens, trocar credenciais, isolar conta comprometida).
3. **Avaliação de impacto** (quais dados, quantos titulares).
4. **Notificação à ANPD** em até **2 dias úteis** se risco relevante (art. 48 LGPD).
5. **Notificação aos titulares afetados**.
6. **Pós-mortem e correção da causa raiz**.

Sistema fornece:
- Logs imutáveis na tabela `historico`.
- Lista de usuários e últimos acessos (tela de Configurações).
- Botão "Revogar todas as sessões" pra admin em caso de emergência.

### 14.8 Documentos legais entregues junto do sistema

Templates editáveis pelo cliente:

1. **Política de Privacidade** — apresentada no primeiro acesso, com aceite registrado.
2. **Termos de Uso** — idem.
3. **Termo de Confidencialidade** — assinado por todos os usuários do sistema fora do app.
4. **Plano de Resposta a Incidentes** — documento PDF com o procedimento acima.
5. **Registro de Operações de Tratamento (ROPA)** — planilha com todas as categorias de dado, finalidade, base legal, retenção.

> **Importante:** os documentos são templates. Recomendamos revisão por advogado especializado em LGPD antes de ativar o sistema em produção. Não é responsabilidade do desenvolvedor a validação jurídica.

### 14.9 Itens fora do escopo do MVP (roadmap futuro)
- **MFA (2 fatores)** via TOTP — recomendado adicionar quando tiver +10 usuários.
- **SSO corporativo** (Google Workspace, Microsoft 365) — não aplicável a clínica pequena.
- **Detecção de comportamento anômalo** (login de país diferente) — Supabase fornece via webhooks.
- **Criptografia ponta a ponta** de anexos — overkill pra esse contexto.
- **Auditoria externa** — só faz sentido com +50 funcionários.

### 14.10 Responsabilidades

| Papel | Responsabilidade |
|---|---|
| **Controlador** (Clínica) | Decide finalidades, garante consentimento quando aplicável, responde por incidentes |
| **Operador** (Desenvolvedor, no plano de manutenção) | Executa tratamento conforme instruções do controlador, mantém segurança técnica |
| **Encarregado (DPO)** | Pessoa indicada pela clínica como ponto de contato com a ANPD (não precisa ser o dev) |

Contrato de manutenção deve incluir cláusula de **operador de dados** com obrigações da LGPD art. 39.

---

## 15. Glossário

- **Vínculo**: tipo de contrato de trabalho (CLT, PJ, RPA, Bolsista).
- **Competência**: mês de referência do pagamento (ex: Maio/2026 = trabalho prestado em maio).
- **Recibo simplificado**: documento gerado pelo sistema só para registro interno, sem valor fiscal.
- **Disponibilidade declarada**: dias e horários que o profissional informou que pode trabalhar (não é agenda — é só referência).
- **Fechamento**: ação de gerar todos os pagamentos de uma competência de uma vez.
- **RLS**: Row Level Security — controle de acesso por linha no Postgres.
- **RPA**: Recibo de Pagamento Autônomo — vínculo de autônomo.
- **LGPD**: Lei Geral de Proteção de Dados (Lei 13.709/2018).
- **ANPD**: Autoridade Nacional de Proteção de Dados — órgão regulador.
- **Dado sensível**: categoria especial da LGPD (saúde, biometria, religião, etc) com proteção reforçada.
- **Titular**: pessoa natural a quem os dados pessoais se referem.
- **Controlador**: a quem competem as decisões sobre o tratamento de dados (a clínica).
- **Operador**: realiza o tratamento de dados em nome do controlador (o desenvolvedor na manutenção).
- **DPO / Encarregado**: pessoa indicada pelo controlador como canal entre titulares, ANPD e empresa.
- **JWT**: JSON Web Token — formato seguro de token de autenticação.
- **bcrypt**: algoritmo de hashing de senhas, resistente a ataques de força bruta.
- **MFA / 2FA**: autenticação de dois fatores (senha + código temporário).
- **TLS**: protocolo de criptografia em trânsito (sucessor do SSL).
- **ROPA**: Registro de Operações de Tratamento de Dados (exigido pela LGPD).

---

**Fim do documento.**
