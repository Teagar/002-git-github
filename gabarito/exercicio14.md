# Gabarito 14

```bash
git switch -c feature/texto
printf 'texto\n' > texto.txt
git add texto.txt
git commit -m "Adiciona texto"
git switch main
git merge --no-ff feature/texto -m "Mescla feature de texto"
git log --oneline --graph --decorate --all
```

`--no-ff` cria um commit com dois pais e deixa explícita a integração da branch.
