# Política de contexto — V6

Consulta sob demanda, por seção. `AGENTS.md` contém as regras obrigatórias. Não é necessário carregar este documento inteiro por tarefa.

## Recuperação seletiva
| Necessidade | Fonte mínima |
|---|---|
| Recomendação de modelo | Pedido e, se necessário, estado ou trecho do roadmap |
| Status / RETOMAR | CURRENT_STATE; Git se houver retomada de execução |
| Etapa autorizada | Prompt da etapa, linha do ROADMAP, aprovação anterior/dependências e estado |
| Mudança estratégica | PROJECT_VISION e requisitos afetados |
| Código / integração | Símbolos, testes, requisitos, interfaces, tecnologias e decisões afetados |
| Histórico / release | Buscar por etapa, ID, versão ou commit nos registros pertinentes |

Arquivos de contexto ficam em `agent/context/`. Use `rg` ou equivalente, trechos com contexto suficiente e leitura integral quando necessária (incluindo o prompt autorizado antes de executar). Não abra prompts futuros sem necessidade. Leia o roadmap integral apenas no planejamento geral. Na etapa 00, inspecione os modelos e a estrutura pertinentes. Reutilize conteúdo disponível e não alterado; reconcilie mudanças ou compactação com fontes reais e Git.

## Ferramentas, risco e testes
Triagem Git: `git status --short --branch`, HEAD, `git diff --stat`, `git diff --cached --stat`; inspecione staged e diffs relevantes, e histórico recente se houver dúvida de origem. Antes de editar, leia conteúdo atual suficiente; revise integralmente o diff próprio antes do commit. Use alterações pequenas. Limite saídas a resultados, erros e trechos úteis; preserve evidências e expanda quando necessário. Não descarte riscos pelo limite de contexto.

| Impacto | Validação proporcional |
|---|---|
| Baixo: texto/UI isolada | Verificação focal, sintaxe/links ou comportamento afetado |
| Médio: feature, integração, bug | Testes focais + dependências e caminhos afetados |
| Alto: arquitetura, compartilhados críticos, release | Amplie a cobertura; regressão completa se justificada pelo risco/impacto ou release |

Reutilize teste anterior somente se código, dependências, configuração, ambiente relevante e entradas/critério não tiverem mudado de forma que invalide o resultado; referencie teste e revisão de origem. Se não puder demonstrar validade, reexecute. Registre comando/ambiente, resultado real e omissões justificadas. Testes manuais, integração, instalação, compatibilidade, desempenho e regressão entram conforme risco e critérios. Não afrouxe critérios para economizar tokens.

MCP: verifique capacidades/versão quando necessário, inspecione só objetos afetados e agrupe leituras compatíveis. Prefira instância/arquivo de teste; não substitua cena ativa ou dados não salvos. Capture evidência visual suficiente, sem repetir capturas válidas; use alternativa segura se MCP indisponível e informe limitação.

## Checkpoints e documentos
CURRENT_STATE: alvo de 150–250 palavras, sem histórico cumulativo. Atualize antes de editar e em transições, bloqueios, pausas ou trocas de sessão ou modelo. Guarde escopo, autorização (trecho, origem real e data), nível recomendado ou indicado pelo usuário, branch, última entrega ou aprovação, progresso, testes pendentes, tentativas sem progresso (total e por abordagem) e próxima ação permitida. Indique quando a origem estiver indisponível. Confirme a autorização se ela não for verificável. Referencie o hash da entrega em commit posterior ou na mensagem de entrega.

| Arquivo | Atualizar quando |
|---|---|
| PROJECT_VISION | Etapa 00 e mudança estratégica autorizada; versão conforme fonte oficial |
| REQUIREMENTS / ARCHITECTURE / USED-TECHS | Requisitos, interfaces, decisões ou tecnologias mudarem |
| ROADMAP | Planejamento ou transição de etapa |
| APPROVALS | Aprovação/rejeição explícita: data, etapa, revisão/commit, manifestação e origem; merge autorizado e revisão integrada, quando houver |
| DEVELOPMENT_LOG / TEST_LOG | Entrega ou bloqueio relevante: mudança e evidências/testes concisos |
| DECISIONS / BUG_LOG | Decisão relevante ou bug que exija rastreabilidade |
| CHANGELOG | Mudança de versão/entrega que mereça registro, sem inventar release |
| README | Instalação, uso ou comportamento público afetado |

Não copie o mesmo relatório em vários arquivos: use referências. Registros históricos são cronológicos; corrija por entrada rastreável, não apagando fatos. Visão: alvo de 400 palavras, lacunas explícitas. Esses alvos são flexíveis quando houver informações críticas; não descarte conteúdo necessário. Modularize documentos/arquive históricos só quando o volume justificar e preserve índices e referências. Não crie agentes, processos ou arquivos preventivos.

## Git, aprovação e distribuição
Use uma branch por etapa/tarefa, por exemplo `task/01-feature`, a partir da base correta; preserve branches existentes. Se a principal não existir, confirme a base. Em repositório sem commits, a etapa 00 pode criar um commit-base apenas com o template já existente e autorizado, sem incluir trabalho alheio; se não houver base segura/autorizada, solicite orientação. Crie a branch de tarefa a partir desse commit. Não invente histórico. Após rejeição, corrija na mesma branch. Antes da etapa seguinte, aguarde merge autorizado ou autorização explícita de base alternativa contendo as dependências aprovadas. Registre aprovação vinculada ao commit entregue (e versão, quando aplicável); faça commit local dos registros sem alterar código aprovado. Merge só após autorização explícita, verificando base, alterações locais, revisão aprovada e conflitos. Se código aprovado mudar ou conflito exigir ajuste funcional, revalide e reapresente. Atualize estado/roadmap após merge, sem avançar automaticamente. Aprovação e autorização de merge podem vir na mesma mensagem. Não execute push automaticamente.

Se a entrega exigir distribuição, informe caminho, SHA-256, requisitos e instalação/atualização; roteiro manual com cenários e resultados esperados quando necessário. Não gere pacote, tags ou release sem necessidade/autorização correspondente.
