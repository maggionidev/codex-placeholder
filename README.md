# Codex Placeholder — V6

Template genérico para desenvolvimento assistido por IA, com contexto seletivo, testes proporcionais, Git e aprovação humana. A versão V6 é do template, não do produto.

## Começar
1. No GitHub, use **Use this template** (habilite Template repository se necessário) e clone o novo repositório; ou extraia o ZIP. Em projeto existente, integre sem sobrescrever conteúdo ou instruções locais.
2. Abra no Codex a raiz que contém `AGENTS.md`. Adapte a etapa 00 somente se necessário. Consulte `EXEMPLOS.txt` para enviar nome, objetivos, ambições, restrições e tecnologias conhecidas.
3. Envie `EXECUTE: ETAPA 00`. O agente informa a tarefa, o nível recomendado e a justificativa e segue com a preparação autorizada. A implementação de funcionalidades começa nas etapas seguintes.
4. Revise a entrega e aprove ou rejeite. Autorize o merge separadamente (ou na mesma mensagem de aprovação). Depois, autorize a próxima etapa.

## Fluxo

```text
Solicitação → triagem e recomendação de modelo
→ contexto seletivo e verificação da autorização → branch de tarefa
→ implementação → testes proporcionais → revisão → commit local
→ entrega → aprovação humana → merge autorizado → nova solicitação
```

`AGENTS.md` é a fonte das regras permanentes. `agent/CONTEXT_POLICY.md` detalha leitura, testes, registros e Git sob demanda. O agente recomenda o menor nível suficiente e segue com o trabalho autorizado sem aguardar uma resposta sobre o modelo. Os controles de seleção do modelo ativo dependem da interface do Codex.

## Estrutura
| Caminho | Finalidade |
|---|---|
| AGENTS.md | Regras obrigatórias e fluxo |
| agent/CONTEXT_POLICY.md | Política detalhada, seletiva |
| agent/context/PROJECT_VISION.md | Objetivos, ambições, limites e identidade |
| agent/context/CURRENT_STATE.md | Checkpoint curto para retomada |
| agent/context/ROADMAP.md | Etapas e dependências |
| agent/context/REQUIREMENTS.md | Requisitos confirmados |
| agent/context/ARCHITECTURE.md | Arquitetura e interfaces |
| agent/context/USED-TECHS.md | Tecnologias e versões |
| agent/context/APPROVALS.md | Aprovações e rejeições reais |
| agent/context/CHANGELOG.md | Mudanças relevantes |
| agent/prompts/ | Etapas numeradas e modelo de prompt |
| logs/ | Desenvolvimento, testes, decisões e bugs |
| src/, test/, scripts/, docs/, dist/ | Diretórios iniciais adaptáveis ao projeto |

Os modelos e `.gitkeep` são intencionais. O template não inclui implementação, CI ou suíte de testes específica: configure conforme a tecnologia na etapa 00, sem criar infraestrutura desnecessária.

## Comandos
| Mensagem | Efeito |
|---|---|
| `EXECUTE: ETAPA 01` | Solicita a etapa, sujeita às pré-condições |
| `EXECUTE: ETAPA 01 — MODELO: MÉDIO` | Solicita a etapa e informa um nível de preferência |
| `APROVADO: ETAPA 01` | Registra aprovação; não autoriza merge |
| `AUTORIZO MERGE: ETAPA 01` | Autoriza integrar a revisão aprovada na branch principal |
| `REJEITADO: ETAPA 01. [problema]` | Autoriza corrigir somente o problema na branch da etapa |
| `RETOMAR` | Consulta estado e próxima ação; não inicia nova etapa |

A aprovação de testes não substitui a aprovação humana. Em nova sessão, abra a mesma raiz e use `RETOMAR`; o agente recupera estado e verifica autorização antes de continuar. Não é preciso reenviar todos os documentos. Etapas grandes podem ser divididas em entregas menores com critérios e aprovação próprios.
