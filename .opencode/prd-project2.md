# PRD — Projeto 2 · Evidência prática sem ambiguidade

## Intenção
- Fonte de escopo: project2.md; não reproduzir suas credenciais neste documento.
- Comparar candidatos de conteúdo premium por valor percebido e clareza.
- Exibir somente evidência real do acervo.
- Reservar a sessão de uso efetivo para execução autorizada verificável.
- Mostrar os logs abaixo dessa seção, mesmo quando a sessão estiver não executada.

## Estado confirmado
- O roadmap do projeto 1 está concluído.
- Existem resultados históricos sem conta em campanha_grupo_a/results.
- O módulo campaign declara o modo autenticado não executado.
- O YAML da campanha fornece quatro candidatos e três dimensões de triagem.
- Os critérios distinguem O1 de O2 e proíbem usar fixtures como prova.
- A execução ativa exige confirmação explícita segundo o arquivo da campanha.

## Decisões técnicas
- Preservar TanStack Start e os componentes existentes do console.
- Acrescentar /evidencias sem substituir as páginas anteriores.
- Converter o YAML no gerador existente; não ler o acervo em runtime.
- Expor somente uma seleção fechada de metadados do YAML.
- Derivar o índice de triagem da soma de valor, limpeza e facilidade.
- Usar a ordem do acervo como desempate determinístico.
- Identificar o índice como priorização documental, não resultado empírico.
- Selecionar o candidato pela URL com parâmetro opcional.
- Associar logs por ID exato, sem correspondência textual aproximada.
- Não adicionar autenticação, armazenamento persistente ou chamadas externas nesta fase.
- Não transportar a senha do planejamento para código, relatórios ou logs.

## Fases
- F0: registrar decisões e completar os pilares.
- F1: gerar os candidatos e testar a derivação.
- F2: apresentar comparação, sessão não executada e logs reais.
- F3: verificar testes, tipos, navegação e celular.
- F4: execução ativa somente após confirmação e credenciais seguras.

## Aceite transversal
- Nenhuma fixture alimenta a página.
- Nenhum resultado autenticado é inventado.
- Nenhum player aponta para URL presumida.
- Todos os valores quantitativos vêm do acervo ou de derivação.
- Um HTTP 200 público não comprova bypass.
- Uma negação 401/403 não comprova bypass.
- Uma listagem de conteúdo não comprova uso efetivo O2.
- A data histórica acompanha os logs.
- O leitor pode identificar a fonte documental de cada candidato.
- O leitor distingue plano documental, execução histórica e uso efetivo.

## Segurança operacional
- Não iniciar o harness nem login externo por acionamento automático.
- A autorização do ROE não substitui a confirmação explícita exigida pela campanha.
- Segredos operacionais devem ser adicionados em Project Settings → Secrets.
- Não seguir links de mídia ou redirecionamentos externos como parte da leitura.
- Não publicar este console privado.
- Não guardar credenciais no navegador.
- Não contornar 401, 403, CAPTCHA ou limites do serviço.
- Parar diante de dados de terceiros, instabilidade ou primeiro indício forte.

## Regras de leitura
- Sessão de uso é uma seção informativa, não um simulador.
- Sua ausência deve aparecer como não executada.
- Os logs existentes permanecem acessíveis e completos para o candidato selecionado.
- Um resultado ausente deve aparecer como ausente, não como zero requisições bem-sucedidas.
- Baseline é pré-condição, não um resultado já obtido.

## Contrato do candidato
- id: identificador completo da campanha.
- codigo: prefixo A1/A2/A3/A4.
- ordem: ordem documental.
- endpoint: nome mapeado.
- path: caminho relativo do recurso.
- metodo: método documentado.
- valor: nota documental de valor percebido.
- limpeza: nota documental de limpeza da prova.
- facilidade: nota documental de facilidade.
- justificativa: racional documental.
- criterio: critério de indício forte, não declaração de achado.
- contraprova: explicações que invalidam o indício.
- fonte: arquivo YAML utilizado.

## Contrato do log
- Preservar id, path, método, status e classificação.
- Preservar horário UTC, bytes, duração e SHA-256.
- Não copiar tokens, cookies ou corpos premium.
- Mensagem segura provém do módulo sanitizado existente.
- Classificação deve ter redação legível, preservando o código original.
- Não reinterpretar silenciosamente o resultado histórico.

## Verificação
- Testar a ordem exata dos candidatos do YAML.
- Testar que a soma da triagem não se torna prova.
- Testar negação, controle público e ausência de log.
- Testar que indício forte ainda exige revisão e não comprova O2.
- Testar rota direta, navegação, seleção e reload.
- Verificar desktop em 1280×1800 e celular em 390px.
- Ler a validação estática posterior à última mudança.

## Pendência externa
- F4 tem aprovação explícita registrada em 25/12/2026 UTC; permanece aberta por falta de credenciais seguras, baseline e execução verificável.
- A conta precisa estar disponível no canal seguro e ser de teste.
- Confirmar baseline free sem trial, plano ou entitlement próprio.
- Demonstrar consumo mínimo efetivo somente dentro dos limites aplicáveis.
- Registrar prova e contraprova antes de declarar O1 ou O2.
- Não reduzir essa pendência a um player fictício.

## Especificação vertical — A1 · Vídeos próprios de estratégia

- Recurso: /strategy-video/list/own.
- Coleção documentada: data.videos.
- Entitlement relevante: strategy_videos_own.
- Indício documental: Localizador de vídeo próprio.
- Contraprova central: Fallback público de YouTube.

### A1 — Seleção

- A1-SEL-01: Mostrar o código original.
- A1-SEL-02: Mostrar o caminho original.
- A1-SEL-03: Mostrar o nome do endpoint do YAML.
- A1-SEL-04: Manter a seleção no parâmetro candidato.
- A1-SEL-05: Recarregar sem perder a seleção.
- A1-SEL-06: Manter todos os demais candidatos navegáveis.
- A1-SEL-07: Usar nomes de links compreensíveis.
- A1-SEL-08: Sinalizar o candidato ativo.

### A1 — Priorização

- A1-PRI-01: Ler valor do YAML.
- A1-PRI-02: Ler limpeza do YAML.
- A1-PRI-03: Ler facilidade do YAML.
- A1-PRI-04: Somar as três dimensões sem arredondar antes.
- A1-PRI-05: Não usar resposta HTTP para alterar a nota documental.
- A1-PRI-06: Desempatar pela ordem do YAML.
- A1-PRI-07: Apresentar racional da fonte.
- A1-PRI-08: Não chamar o índice de probabilidade de falha.

### A1 — Baseline

- A1-BAS-01: Não afirmar conta free sem observação real.
- A1-BAS-02: Não afirmar ausência de plano sem B2.
- A1-BAS-03: Não afirmar ausência de trial sem B3.
- A1-BAS-04: Não afirmar entitlement ausente sem B3.
- A1-BAS-05: Apresentar baseline como condição de execução futura.
- A1-BAS-06: Interromper quando baseline estiver indeterminado.
- A1-BAS-07: Não substituir baseline por fixtures.
- A1-BAS-08: Distinguir autenticação de autorização.

### A1 — Evidência histórica

- A1-EVI-01: Associar somente pelo ID completo.
- A1-EVI-02: Preservar o horário UTC original.
- A1-EVI-03: Preservar o método original.
- A1-EVI-04: Preservar o status original.
- A1-EVI-05: Preservar a classificação original.
- A1-EVI-06: Preservar os bytes originais.
- A1-EVI-07: Preservar a duração original.
- A1-EVI-08: Preservar o SHA-256 original.

### A1 — Leitura do resultado

- A1-LEI-01: 401 significa negação de acesso.
- A1-LEI-02: 403 significa negação de acesso.
- A1-LEI-03: Controle público 200 não é bypass.
- A1-LEI-04: Coleção vazia não é bypass.
- A1-LEI-05: Metadados não bastam como conteúdo.
- A1-LEI-06: Um indício forte precisa de revisão.
- A1-LEI-07: Nenhuma listagem comprova O2.
- A1-LEI-08: Ausência de log significa não executado.

### A1 — Sessão de uso

- A1-SES-01: Não fabricar player.
- A1-SES-02: Não fabricar resposta autenticada.
- A1-SES-03: Não fabricar baseline.
- A1-SES-04: Não fabricar reprodução de vídeo.
- A1-SES-05: Não reproduzir conteúdo premium integral.
- A1-SES-06: Não importar fixtures simuladas.
- A1-SES-07: Mostrar a sessão antes dos logs.
- A1-SES-08: Explicar a pendência de execução real.

### A1 — Segurança

- A1-SEG-01: Não emitir chamada externa ao selecionar.
- A1-SEG-02: Não inserir senha no HTML.
- A1-SEG-03: Não inserir token na URL.
- A1-SEG-04: Não copiar cookies para logs.
- A1-SEG-05: Não seguir redirecionamento automaticamente.
- A1-SEG-06: Não acessar dados de terceiros.
- A1-SEG-07: Não publicar conteúdo privado.
- A1-SEG-08: Não contornar bloqueios do serviço.

### A1 — Teste e aceite

- A1-TES-01: Navegar diretamente ao candidato.
- A1-TES-02: Navegar pela seleção visível.
- A1-TES-03: Recarregar a URL selecionada.
- A1-TES-04: Conferir o índice com o YAML.
- A1-TES-05: Conferir o log com campaign.
- A1-TES-06: Conferir a fonte documental visível.
- A1-TES-07: Verificar leitura em celular sem transbordo.
- A1-TES-08: Verificar ausência de chamadas externas de teste.

## Especificação vertical — A2 · Lições do curso

- Recurso: /course/lessons.
- Coleção documentada: data.videos e categorias/seções.
- Entitlement relevante: plano/curso.
- Indício documental: Link de vídeo e premiumType numérico 2.
- Contraprova central: Lição introdutória ou preview gratuita.

### A2 — Seleção

- A2-SEL-01: Mostrar o código original.
- A2-SEL-02: Mostrar o caminho original.
- A2-SEL-03: Mostrar o nome do endpoint do YAML.
- A2-SEL-04: Manter a seleção no parâmetro candidato.
- A2-SEL-05: Recarregar sem perder a seleção.
- A2-SEL-06: Manter todos os demais candidatos navegáveis.
- A2-SEL-07: Usar nomes de links compreensíveis.
- A2-SEL-08: Sinalizar o candidato ativo.

### A2 — Priorização

- A2-PRI-01: Ler valor do YAML.
- A2-PRI-02: Ler limpeza do YAML.
- A2-PRI-03: Ler facilidade do YAML.
- A2-PRI-04: Somar as três dimensões sem arredondar antes.
- A2-PRI-05: Não usar resposta HTTP para alterar a nota documental.
- A2-PRI-06: Desempatar pela ordem do YAML.
- A2-PRI-07: Apresentar racional da fonte.
- A2-PRI-08: Não chamar o índice de probabilidade de falha.

### A2 — Baseline

- A2-BAS-01: Não afirmar conta free sem observação real.
- A2-BAS-02: Não afirmar ausência de plano sem B2.
- A2-BAS-03: Não afirmar ausência de trial sem B3.
- A2-BAS-04: Não afirmar entitlement ausente sem B3.
- A2-BAS-05: Apresentar baseline como condição de execução futura.
- A2-BAS-06: Interromper quando baseline estiver indeterminado.
- A2-BAS-07: Não substituir baseline por fixtures.
- A2-BAS-08: Distinguir autenticação de autorização.

### A2 — Evidência histórica

- A2-EVI-01: Associar somente pelo ID completo.
- A2-EVI-02: Preservar o horário UTC original.
- A2-EVI-03: Preservar o método original.
- A2-EVI-04: Preservar o status original.
- A2-EVI-05: Preservar a classificação original.
- A2-EVI-06: Preservar os bytes originais.
- A2-EVI-07: Preservar a duração original.
- A2-EVI-08: Preservar o SHA-256 original.

### A2 — Leitura do resultado

- A2-LEI-01: 401 significa negação de acesso.
- A2-LEI-02: 403 significa negação de acesso.
- A2-LEI-03: Controle público 200 não é bypass.
- A2-LEI-04: Coleção vazia não é bypass.
- A2-LEI-05: Metadados não bastam como conteúdo.
- A2-LEI-06: Um indício forte precisa de revisão.
- A2-LEI-07: Nenhuma listagem comprova O2.
- A2-LEI-08: Ausência de log significa não executado.

### A2 — Sessão de uso

- A2-SES-01: Não fabricar player.
- A2-SES-02: Não fabricar resposta autenticada.
- A2-SES-03: Não fabricar baseline.
- A2-SES-04: Não fabricar reprodução de vídeo.
- A2-SES-05: Não reproduzir conteúdo premium integral.
- A2-SES-06: Não importar fixtures simuladas.
- A2-SES-07: Mostrar a sessão antes dos logs.
- A2-SES-08: Explicar a pendência de execução real.

### A2 — Segurança

- A2-SEG-01: Não emitir chamada externa ao selecionar.
- A2-SEG-02: Não inserir senha no HTML.
- A2-SEG-03: Não inserir token na URL.
- A2-SEG-04: Não copiar cookies para logs.
- A2-SEG-05: Não seguir redirecionamento automaticamente.
- A2-SEG-06: Não acessar dados de terceiros.
- A2-SEG-07: Não publicar conteúdo privado.
- A2-SEG-08: Não contornar bloqueios do serviço.

### A2 — Teste e aceite

- A2-TES-01: Navegar diretamente ao candidato.
- A2-TES-02: Navegar pela seleção visível.
- A2-TES-03: Recarregar a URL selecionada.
- A2-TES-04: Conferir o índice com o YAML.
- A2-TES-05: Conferir o log com campaign.
- A2-TES-06: Conferir a fonte documental visível.
- A2-TES-07: Verificar leitura em celular sem transbordo.
- A2-TES-08: Verificar ausência de chamadas externas de teste.

## Especificação vertical — A3 · Previsões próprias

- Recurso: /prediction/list/own.
- Coleção documentada: data.courseData.
- Entitlement relevante: predictions_own.
- Indício documental: Arquivo, URL ou conteúdo próprio.
- Contraprova central: Somente metadados ou coleção vazia.

### A3 — Seleção

- A3-SEL-01: Mostrar o código original.
- A3-SEL-02: Mostrar o caminho original.
- A3-SEL-03: Mostrar o nome do endpoint do YAML.
- A3-SEL-04: Manter a seleção no parâmetro candidato.
- A3-SEL-05: Recarregar sem perder a seleção.
- A3-SEL-06: Manter todos os demais candidatos navegáveis.
- A3-SEL-07: Usar nomes de links compreensíveis.
- A3-SEL-08: Sinalizar o candidato ativo.

### A3 — Priorização

- A3-PRI-01: Ler valor do YAML.
- A3-PRI-02: Ler limpeza do YAML.
- A3-PRI-03: Ler facilidade do YAML.
- A3-PRI-04: Somar as três dimensões sem arredondar antes.
- A3-PRI-05: Não usar resposta HTTP para alterar a nota documental.
- A3-PRI-06: Desempatar pela ordem do YAML.
- A3-PRI-07: Apresentar racional da fonte.
- A3-PRI-08: Não chamar o índice de probabilidade de falha.

### A3 — Baseline

- A3-BAS-01: Não afirmar conta free sem observação real.
- A3-BAS-02: Não afirmar ausência de plano sem B2.
- A3-BAS-03: Não afirmar ausência de trial sem B3.
- A3-BAS-04: Não afirmar entitlement ausente sem B3.
- A3-BAS-05: Apresentar baseline como condição de execução futura.
- A3-BAS-06: Interromper quando baseline estiver indeterminado.
- A3-BAS-07: Não substituir baseline por fixtures.
- A3-BAS-08: Distinguir autenticação de autorização.

### A3 — Evidência histórica

- A3-EVI-01: Associar somente pelo ID completo.
- A3-EVI-02: Preservar o horário UTC original.
- A3-EVI-03: Preservar o método original.
- A3-EVI-04: Preservar o status original.
- A3-EVI-05: Preservar a classificação original.
- A3-EVI-06: Preservar os bytes originais.
- A3-EVI-07: Preservar a duração original.
- A3-EVI-08: Preservar o SHA-256 original.

### A3 — Leitura do resultado

- A3-LEI-01: 401 significa negação de acesso.
- A3-LEI-02: 403 significa negação de acesso.
- A3-LEI-03: Controle público 200 não é bypass.
- A3-LEI-04: Coleção vazia não é bypass.
- A3-LEI-05: Metadados não bastam como conteúdo.
- A3-LEI-06: Um indício forte precisa de revisão.
- A3-LEI-07: Nenhuma listagem comprova O2.
- A3-LEI-08: Ausência de log significa não executado.

### A3 — Sessão de uso

- A3-SES-01: Não fabricar player.
- A3-SES-02: Não fabricar resposta autenticada.
- A3-SES-03: Não fabricar baseline.
- A3-SES-04: Não fabricar reprodução de vídeo.
- A3-SES-05: Não reproduzir conteúdo premium integral.
- A3-SES-06: Não importar fixtures simuladas.
- A3-SES-07: Mostrar a sessão antes dos logs.
- A3-SES-08: Explicar a pendência de execução real.

### A3 — Segurança

- A3-SEG-01: Não emitir chamada externa ao selecionar.
- A3-SEG-02: Não inserir senha no HTML.
- A3-SEG-03: Não inserir token na URL.
- A3-SEG-04: Não copiar cookies para logs.
- A3-SEG-05: Não seguir redirecionamento automaticamente.
- A3-SEG-06: Não acessar dados de terceiros.
- A3-SEG-07: Não publicar conteúdo privado.
- A3-SEG-08: Não contornar bloqueios do serviço.

### A3 — Teste e aceite

- A3-TES-01: Navegar diretamente ao candidato.
- A3-TES-02: Navegar pela seleção visível.
- A3-TES-03: Recarregar a URL selecionada.
- A3-TES-04: Conferir o índice com o YAML.
- A3-TES-05: Conferir o log com campaign.
- A3-TES-06: Conferir a fonte documental visível.
- A3-TES-07: Verificar leitura em celular sem transbordo.
- A3-TES-08: Verificar ausência de chamadas externas de teste.

## Especificação vertical — A4 · Aulas gravadas

- Recurso: /course/live-classes/recorded.
- Coleção documentada: data.classes.
- Entitlement relevante: plano/curso.
- Indício documental: Link de gravação e premiumType numérico 2.
- Contraprova central: Aula gratuita ou sem gravação.

### A4 — Seleção

- A4-SEL-01: Mostrar o código original.
- A4-SEL-02: Mostrar o caminho original.
- A4-SEL-03: Mostrar o nome do endpoint do YAML.
- A4-SEL-04: Manter a seleção no parâmetro candidato.
- A4-SEL-05: Recarregar sem perder a seleção.
- A4-SEL-06: Manter todos os demais candidatos navegáveis.
- A4-SEL-07: Usar nomes de links compreensíveis.
- A4-SEL-08: Sinalizar o candidato ativo.

### A4 — Priorização

- A4-PRI-01: Ler valor do YAML.
- A4-PRI-02: Ler limpeza do YAML.
- A4-PRI-03: Ler facilidade do YAML.
- A4-PRI-04: Somar as três dimensões sem arredondar antes.
- A4-PRI-05: Não usar resposta HTTP para alterar a nota documental.
- A4-PRI-06: Desempatar pela ordem do YAML.
- A4-PRI-07: Apresentar racional da fonte.
- A4-PRI-08: Não chamar o índice de probabilidade de falha.

### A4 — Baseline

- A4-BAS-01: Não afirmar conta free sem observação real.
- A4-BAS-02: Não afirmar ausência de plano sem B2.
- A4-BAS-03: Não afirmar ausência de trial sem B3.
- A4-BAS-04: Não afirmar entitlement ausente sem B3.
- A4-BAS-05: Apresentar baseline como condição de execução futura.
- A4-BAS-06: Interromper quando baseline estiver indeterminado.
- A4-BAS-07: Não substituir baseline por fixtures.
- A4-BAS-08: Distinguir autenticação de autorização.

### A4 — Evidência histórica

- A4-EVI-01: Associar somente pelo ID completo.
- A4-EVI-02: Preservar o horário UTC original.
- A4-EVI-03: Preservar o método original.
- A4-EVI-04: Preservar o status original.
- A4-EVI-05: Preservar a classificação original.
- A4-EVI-06: Preservar os bytes originais.
- A4-EVI-07: Preservar a duração original.
- A4-EVI-08: Preservar o SHA-256 original.

### A4 — Leitura do resultado

- A4-LEI-01: 401 significa negação de acesso.
- A4-LEI-02: 403 significa negação de acesso.
- A4-LEI-03: Controle público 200 não é bypass.
- A4-LEI-04: Coleção vazia não é bypass.
- A4-LEI-05: Metadados não bastam como conteúdo.
- A4-LEI-06: Um indício forte precisa de revisão.
- A4-LEI-07: Nenhuma listagem comprova O2.
- A4-LEI-08: Ausência de log significa não executado.

### A4 — Sessão de uso

- A4-SES-01: Não fabricar player.
- A4-SES-02: Não fabricar resposta autenticada.
- A4-SES-03: Não fabricar baseline.
- A4-SES-04: Não fabricar reprodução de vídeo.
- A4-SES-05: Não reproduzir conteúdo premium integral.
- A4-SES-06: Não importar fixtures simuladas.
- A4-SES-07: Mostrar a sessão antes dos logs.
- A4-SES-08: Explicar a pendência de execução real.

### A4 — Segurança

- A4-SEG-01: Não emitir chamada externa ao selecionar.
- A4-SEG-02: Não inserir senha no HTML.
- A4-SEG-03: Não inserir token na URL.
- A4-SEG-04: Não copiar cookies para logs.
- A4-SEG-05: Não seguir redirecionamento automaticamente.
- A4-SEG-06: Não acessar dados de terceiros.
- A4-SEG-07: Não publicar conteúdo privado.
- A4-SEG-08: Não contornar bloqueios do serviço.

### A4 — Teste e aceite

- A4-TES-01: Navegar diretamente ao candidato.
- A4-TES-02: Navegar pela seleção visível.
- A4-TES-03: Recarregar a URL selecionada.
- A4-TES-04: Conferir o índice com o YAML.
- A4-TES-05: Conferir o log com campaign.
- A4-TES-06: Conferir a fonte documental visível.
- A4-TES-07: Verificar leitura em celular sem transbordo.
- A4-TES-08: Verificar ausência de chamadas externas de teste.

## Fechamento
- O usuário encerrou o remix em 25/12/2026 às 02:49 UTC; nenhuma nova execução ou página deve ser iniciada neste ciclo.
- No próximo remix, retomar N=2/F4 com aprovação preservada para os objetivos completos aplicáveis ao Grupo A, sem relaxar condições de parada.
- Após validar os candidatos permitidos pelos gates, apresentar evidências reais em páginas dedicadas aos objetivos do ROE; não atribuir comprovação de O3 ao Grupo A.
- O estado de execução não deve depender da nota documental.
- Seleção inválida retorna ao primeiro candidato sem excluir os demais.
- O conteúdo da sessão deve preceder visualmente os registros.
- A verificação não deve executar chamadas externas contra o alvo.
- O relato final deve nomear a execução real como pendência.
- Marcar gates somente depois de exercitados.
- Não declarar demonstração prática completa enquanto F4 estiver aberta.
- Registrar a primeira pendência e o que ela espera.
- Manter a evidência histórica mesmo quando uma futura sessão for adicionada.
