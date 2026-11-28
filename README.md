# Simulado IGEDUC — Farmacêutico

Site estático (HTML/CSS/JavaScript), preparado para hospedagem no GitHub Pages.

## Conteúdo

- 3 provas, 50 questões por prova (150 questões no total).
- Enunciados, alternativas, gabaritos, pesos e organização preservados em relação ao HTML recebido.
- Aulas individualizadas para as questões, mostradas após a resposta.
- 149 questões com exercício curto de fixação; a questão anulada permanece sem exercício de pontuação.
- Avisos pedagógicos em casos nos quais a leitura do enunciado/alternativas aparenta divergir do gabarito armazenado. O gabarito original não é alterado.

## Publicar no GitHub Pages Free

No GitHub Free, o Pages está disponível para repositórios públicos. O conteúdo publicado fica acessível publicamente na internet; não envie dados pessoais ou conteúdo confidencial.

1. Crie um repositório **público** chamado `simulado-igeduc-farmaceutico`.
2. Envie `index.html` e `.nojekyll` para a raiz do branch `main`.
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Selecione `main` e `/(root)`; clique em **Save**.
6. Após o workflow de Pages concluir, o endereço esperado será `https://luandev93.github.io/simulado-igeduc-farmaceutico/`.

Documentação oficial:
- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Salvamento de respostas

- O progresso é salvo automaticamente no `localStorage` do navegador.
- Ao reabrir o mesmo endereço no mesmo navegador/dispositivo, o simulado recupera as respostas e a questão atual.
- O armazenamento é local à origem e ao navegador. Não há sincronização em nuvem entre aparelhos ou navegadores.
- Use **Exportar progresso** para baixar um arquivo JSON e **Importar backup** para transferi-lo a outro aparelho/navegador.
- **Zerar esta prova** limpa somente a prova selecionada e preserva as outras.

## Arquivos

- `index.html`: aplicação completa, sem dependências de build.
- `.nojekyll`: evita processamento Jekyll de arquivos/paths.
- `AUDITORIA.md`: resumo dos testes de integridade e ressalvas editoriais.