# AGENTS.md — Regras permanentes

## 1. Escopo e contexto
- Siga as regras da plataforma, o pedido explícito e este arquivo. Em conflito de escopo ou autorização, esclareça. Mudanças nas regras permanentes ou na estratégia exigem autorização específica. Visão, prompts e resumos não concedem autorização.
- Economize contexto: reutilize leituras válidas; busque símbolos, IDs e arquivos afetados antes de expandir. Não releia o projeto, logs ou política inteira por padrão. Leia `agent/CONTEXT_POLICY.md` apenas na seção necessária.
- Para `RETOMAR` ou status, comece por `agent/context/CURRENT_STATE.md`. Para executar, confira estado, prompt autorizado, dependências/aprovações pertinentes e Git. Consulte visão, requisitos, arquitetura e tecnologias conforme o impacto. Reconcilie fontes modificadas ou contexto perdido.

## 2. Recomendação de modelo antes da tarefa
Limite a triagem à avaliação inicial do pedido e recomende o menor nível suficiente.

- LEVE: documentação, UI simples, correções triviais, pequenas refatorações e tarefas previsíveis.
- MÉDIO: funcionalidades convencionais, integrações, bugs e refatorações moderadas.
- ALTO: arquitetura, algoritmos avançados, diagnóstico difícil, otimização complexa e alto risco de regressão.

Antes de executar uma nova tarefa, inclusive a etapa 00 ou uma mudança de documentação, informe na mensagem de abertura:

- **Tarefa** — [resumo do pedido]
- **Modelo recomendado** — [Leve, Médio ou Alto]
- **Justificativa** — [uma frase]

Acrescente os limites de execução quando forem relevantes. A recomendação é informativa. Prossiga com o trabalho autorizado assim que as pré-condições aplicáveis estiverem atendidas, sem pedir escolha ou confirmação de troca de modelo. Se o usuário informar um nível, registre-o no checkpoint. Descreva uma troca de modelo como realizada somente quando houver confirmação de que ela ocorreu.

Status, esclarecimentos, registro de aprovação e retomada da mesma tarefa não exigem nova triagem. Se a complexidade aumentar materialmente, atualize o checkpoint e informe a nova recomendação antes de prosseguir no escopo autorizado.

## 3. Execução e aprovação
- Etapa 00: preparação, sem funcionalidades. Depois, uma etapa numerada por autorização, em ordem e com dependências e etapa anterior aprovadas. Antes da próxima etapa, integre a revisão aprovada ou obtenha autorização para outra base que a contenha. `ETAPA-TEMPLATE.txt` não é executável. Não avance automaticamente nem edite etapas futuras sem autorização. Correções de rejeição limitam-se ao problema indicado; trabalho avulso não contorna aprovações. Subdivida etapas grandes se necessário, com critérios e aprovações próprios.
- Antes de editar, valide a autorização e registre em CURRENT_STATE a tarefa, o trecho literal, a origem e a data, o nível recomendado ou indicado pelo usuário e o estado. Defina escopo, critérios, riscos e testes proporcionalmente. Se a autorização anterior não for verificável, confirme-a.
- Implemente pontualmente → teste → revise o diff → registre → commit local → entregue. Preserve alterações do usuário. Só o usuário aprova. Registre aprovação/rejeição no histórico, atualize estado e roadmap e faça commit local dos registros; rejeição autoriza apenas a correção indicada. Após aprovação, aguarde nova autorização. Merge requer autorização própria (ver §5).
- Estados: Planejada, Em andamento, Implementada, Testada, Bloqueada, Aguardando aprovação, Aprovada, Rejeitada. Implementação, teste e aprovação são distintos.

## 4. Limites, qualidade e testes
- Após 2 falhas com a mesma abordagem, pare essa abordagem e reavalie. Conte tentativas de resolução do impedimento, não cada comando ou teste de uma mesma tentativa. Não repita sem mudança técnica justificada. Após 3 tentativas sem progresso significativo no mesmo impedimento, pare a execução, registre e peça orientação. Não reinicie a contagem por troca de sessão/modelo/estratégia; reinicie apenas após progresso verificável ou orientação explícita. Registre as contagens no checkpoint. Não faça ajustes fora do escopo nem refinamentos após atender aos critérios.
- Código e identificadores em inglês; documentação em português brasileiro. Priorize simplicidade, modularidade, compatibilidade, validação, segurança, tratamento de erros e manutenção. Verifique APIs/versões quando relevante; preserve dados, credenciais e comportamentos existentes.
- Teste o que mudou e dependências diretamente afetadas. Reutilize resultados válidos; não repita sem invalidação. Regressão completa só por impacto estrutural, risco relevante, preparação de release ou justificativa técnica. MCP e testes visuais: valide no software real quando necessário, sem chamadas/capturas redundantes; proteja arquivos, cenas e trabalho não salvo. Nunca invente evidências, esconda falhas ou entregue como pronto com falha crítica ou critério não atendido.

## 5. Git
- Confira status, HEAD/branch, staged e diffs pertinentes antes de editar; preserve mudanças do usuário. Inicialize Git apenas se inexistente. Trabalhe em branch de teste/tarefa separada da branch principal (main ou equivalente); não troque de branch se houver risco de perder ou carregar mudanças alheias. Se não for seguro, pare. Para Git sem commits, consulte a seção Git da política.
- Commits locais pequenos, Conventional Commits em inglês, apenas arquivos/hunks próprios ou autorizados. Revise todo o diff próprio. Não faça merge na principal sem autorização explícita após validação e aprovação da entrega; aprovação isolada não autoriza merge. Não faça push, tags, descarte, reescrita de histórico, comandos destrutivos ou mudanças de configuração existente/global sem autorização específica. Proteja segredos.

## 6. Registros e encerramento
- Atualize CURRENT_STATE nas transições, pausas e bloqueios; ROADMAP nas transições de etapa; APPROVALS apenas com manifestação real. Registre desenvolvimento e testes de forma concisa; demais documentos apenas se afetados. Consulte a política para detalhes. Preserve histórico.
- Entregue resumo curto: implementado; testes/resultados e omissões relevantes; pendências/bloqueios; próxima tarefa prevista (sem recomendar modelo). Inclua branch, commit ou impedimento e estado; roteiro manual e artefato somente quando úteis ou exigidos. Se bloqueado, indique causa, tentativas e ação necessária. Se entregue, aguarde aprovação humana; não inicie a próxima tarefa.
