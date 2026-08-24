# Gabarito 09

```gitignore
.env
*.log
```

```bash
mkdir -p src
touch .env debug.log src/app.txt
git status --short
git check-ignore -v .env debug.log
```

As regras só ocultam arquivos não rastreados. Para parar de rastrear um arquivo já commitado, usa-se `git rm --cached arquivo` e registra-se essa mudança.
