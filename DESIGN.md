# Design do Lucra

O Lucra usa fundo preto, contraste discreto atrás dos cards, bordas claras e verde da marca nas ações e nos destaques. Os títulos das abas ficam no cabeçalho. A marca fica no menu e no login.

- Preserve a hierarquia dos dados. Use números tabulares nos resumos e deixe valores e nomes longos quebrarem em telas estreitas.
- Use movimento para indicar abertura, fechamento e sincronização. Mantenha abertura e fechamento reversíveis e respeite a preferência por movimento reduzido.
- Deixe o conteúdo salvo visível durante a sincronização. Reserve espaço para o retorno do gráfico para evitar que o toque desloque o alvo.
- Preserve a rolagem da página ao usar gráficos e ofereça controles acessíveis para interações por gesto.
- Em mudanças visuais maiores, apresente uma prévia antes de publicar.

As 23 skills em `.agents/skills` vêm de [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/82d613b20ae1ef6e8c1951232d8f8edabf784f95), sob licença MIT. Use as orientações de Swift, Expo e Sonner quando houver uma tarefa que use essas tecnologias. As skills de pesquisa, prototipagem e revisão orientam o trabalho de design.
