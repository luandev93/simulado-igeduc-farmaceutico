# Auditoria técnica e pedagógica

## Integridade preservada

Comparação automatizada do HTML original recebido com o HTML revisado:

- 3 provas e 150 questões encontradas.
- IDs e nomes das provas preservados.
- 150 enunciados preservados.
- Todas as alternativas preservadas.
- 3 gabaritos originais preservados, sem alteração de chave.
- Matriz de disciplinas, intervalos e pesos preservada.
- Nenhuma divergência nos campos protegidos da comparação.

## Aulas e fixação

- Todas as 150 questões têm título, explicação, quadro/tabela e resolução associados.
- 149 questões têm uma pergunta curta de fixação. Uma questão anulada não recebe exercício de pontuação.
- O HTML passou na verificação sintática de JavaScript (`node --check`).

## Ressalvas editoriais identificadas

Foram incluídos avisos didáticos sem alterar as chaves originais:

- Porto Calvo, questão 1: a grafia/pronúncia apresentada na alternativa apontada pelo gabarito diverge da forma padrão de “rubrica”.
- Porto Calvo, questão 3: a alternativa C parece mais compatível com impessoalidade e formalidade do que a alternativa D indicada no gabarito armazenado.
- Porto Calvo, questão 31: a associação das colunas aparenta produzir sequência diferente da chave armazenada.
- Jati, questão 38: a sequência das assertivas sobre mecanismos farmacológicos aparenta divergir do gabarito armazenado.
- Jati, questão 48: a leitura das assertivas constitucionais aparenta produzir sequência diferente da chave armazenada.

Esses pontos exigem conferência com a publicação oficial da banca ou eventual retificação/recurso. A aplicação mantém os gabaritos originais exatamente como estavam.

## Limite dos testes

A navegação automatizada em navegador real foi bloqueada pelo ambiente de execução (`ERR_BLOCKED_BY_ADMINISTRATOR`), portanto não foi possível concluir E2E visual nesta sessão. Não se declara teste E2E aprovado. A validação de estrutura, integridade dos dados e sintaxe JavaScript foi concluída.