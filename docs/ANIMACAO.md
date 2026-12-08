# Manutenção da animação do perfil

O workflow [Generate Snake](../.github/workflows/snake.yml) gera as versões clara e escura em `dist` e publica os SVGs na raiz da branch `output`, de onde o README os carrega. A publicação precisa de `contents: write` no job; não precisa de token pessoal.

Se a animação parar de atualizar, consulte a última execução em **Actions → Generate Snake** e confira na branch `output` se `github-snake.svg` e `github-snake-dark.svg` existem. O cron está configurado para 03h UTC e também há atualização em push para `main`. Se precisar regenerar, use **Run workflow** na branch `main`. Não copie os SVGs para `main` nem mude os nomes sem atualizar o `<picture>` do README.
