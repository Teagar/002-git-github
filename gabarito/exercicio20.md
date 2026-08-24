# Gabarito 20

```bash
git add -p src/app.php
git commit -m "Corrige cálculo do total"
git add README.md
git commit -m "Documenta cálculo do total"
```

`git add -p` seleciona trechos. O temporário deve entrar no `.gitignore`, não no commit. Separar correção e documentação facilita revisão e reversão.
