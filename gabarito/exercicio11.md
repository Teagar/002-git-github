# Gabarito 11

```bash
git fetch origin
git log --oneline main..origin/main
git diff main...origin/main
git pull --ff-only
```

`fetch` atualiza referências remotas sem integrar. `pull` busca e integra; `--ff-only` recusa quando os históricos local e remoto divergiram e seria necessário um merge.
