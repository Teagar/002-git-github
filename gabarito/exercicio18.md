# Gabarito 18

```bash
git push -u origin feature/perfil
gh pr create --base main --head feature/perfil --title "Adiciona perfil" --body "## Mudanças
- adiciona perfil

## Testes
- teste local aprovado"
gh pr checks
```

O autor solicita revisão, responde aos comentários e só mescla após aprovação e checks verdes. A interface web oferece os mesmos campos e etapas.
