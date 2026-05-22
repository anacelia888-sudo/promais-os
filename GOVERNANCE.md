# Governança do ProMais OS

Este documento define **como decisões são tomadas, quem é responsável pelo quê, e quais são os limites de operação** dos 48 agentes de IA que compõem o ProMais OS.

> **Princípio guia:** nenhum agente opera sem regra, sem registro e sem responsável humano.

---

## 1. Papéis e Responsabilidades

### 1.1 Mantenedor(es) do Projeto
- Aprova mudanças no código-base e nas políticas de governança.
- Responsável final por decisões estratégicas.
- Tem permissão de desligar/pausar qualquer agente.

### 1.2 Revisores
- Avaliam propostas de mudança (Pull Requests).
- Verificam se a mudança respeita os guardrails definidos aqui.
- Mínimo de 1 revisor humano antes de qualquer merge na branch principal.

### 1.3 Operadores de Agente
- Monitoram a execução dos agentes em produção.
- Acionam o **kill switch** em caso de comportamento anômalo.
- Reportam incidentes.

### 1.4 Agentes de IA (os 48)
- Executam tarefas dentro do escopo definido por sua política individual.
- **Não tomam decisões fora do seu escopo.**
- Toda ação relevante deve ser registrada (audit log).

---

## 2. Classificação dos Agentes

Cada agente deve ser classificado em um dos níveis abaixo:

| Nível | Descrição | Aprovação Humana? |
|-------|-----------|-------------------|
| **L1 — Consultivo** | Apenas sugere/responde. Não executa ações externas. | Não |
| **L2 — Operacional** | Executa ações reversíveis (ex: rascunhar email, criar tarefa). | Não, mas com log |
| **L3 — Sensível** | Ações com impacto financeiro, contratual ou em dados pessoais. | **Sim, sempre** |
| **L4 — Crítico** | Acesso a sistemas de produção, pagamentos, autenticação. | **Sim + dupla aprovação** |

---

## 3. Guardrails (Limites de Operação)

Todo agente deve respeitar:

1. **Escopo declarado** — só pode executar o que está descrito em sua especificação.
2. **Limite financeiro** — agentes L3/L4 têm teto de gasto por operação e por dia.
3. **Dados sensíveis** — proibido logar, expor ou repassar dados pessoais sem mascaramento.
4. **Cadeia de comando** — agentes não podem instanciar/comandar outros agentes fora da hierarquia definida.
5. **Transparência** — toda resposta ao usuário final deve indicar que foi gerada por IA.

---

## 4. Processo de Mudança

Qualquer alteração no comportamento dos agentes ou no código-base segue:

1. **Issue** descrevendo o problema ou proposta.
2. **Pull Request** vinculado à issue.
3. **Revisão** por pelo menos 1 mantenedor.
4. **Testes** automatizados passando.
5. **Merge** apenas na branch principal após aprovação.

Mudanças em agentes **L3/L4** exigem:
- Aprovação de 2 mantenedores.
- Plano de rollback documentado no PR.

---

## 5. Auditoria e Registro (Logs)

- **Todas** as ações de agentes L2+ devem gerar log estruturado.
- Logs incluem: timestamp, agente, ação, input, output, usuário envolvido.
- Logs são retidos por no mínimo 90 dias.
- Acesso aos logs é restrito a mantenedores e operadores.

---

## 6. Emergência e Kill Switch

Em caso de comportamento inesperado:

1. **Pausar** o agente imediatamente via painel de controle.
2. **Isolar** o incidente (snapshot dos logs).
3. **Comunicar** o mantenedor em até 1h.
4. **Postmortem** público (sem dados sensíveis) em até 7 dias.

Qualquer operador ou mantenedor tem autoridade para acionar o kill switch sem aprovação prévia.

---

## 7. Código de Conduta

- Respeito mútuo entre contribuidores.
- Zero tolerância a assédio, discriminação ou má-fé.
- Discussões técnicas são bem-vindas; ataques pessoais não.

---

## 8. Revisão deste Documento

Este documento deve ser revisado **a cada 6 meses** ou sempre que:
- Um novo agente L3/L4 for adicionado.
- Houver incidente relevante.
- Mudanças regulatórias exigirem.

---

## 9. Contato

Dúvidas, sugestões ou reportes de incidente devem ser abertos via **Issue** neste repositório com o rótulo apropriado (`governance`, `incident`, `question`).
