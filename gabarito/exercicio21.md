# Gabarito 21

```bash
mkdir remoto.git && git init --bare remoto.git
git clone remoto.git autor && cd autor
git switch -c main
git config user.name Autor
git config user.email autor@example.com
printf 'linha base\n' > perfil.txt
git add perfil.txt && git commit -m "Inicia projeto"
git push -u origin main
cd .. && git clone remoto.git colaborador && cd colaborador
git switch -c feature/perfil origin/main
git config user.name Colaborador
git config user.email colaborador@example.com
printf 'perfil do colaborador\n' > perfil.txt
git add perfil.txt && git commit -m "Adiciona perfil do colaborador"
printf 'instruções\n' > COMO_USAR.md
git add COMO_USAR.md && git commit -m "Documenta uso do perfil"
git push -u origin feature/perfil
cd ../autor
printf 'perfil principal\n' > perfil.txt
git add perfil.txt && git commit -m "Atualiza perfil principal"
git push
cd ../colaborador
git fetch origin
git merge origin/main
# resolver perfil.txt combinando as intenções
git add perfil.txt && git commit -m "Resolve conflito com a branch principal"
git status
git push
git log --oneline --graph --decorate --all
```

No GitHub, a branch `feature/perfil` originaria um PR para `main`. A descrição listaria os dois commits e os testes; outro colaborador revisaria o diff e aprovaria antes do merge. Na simulação, o grafo final contém `main`, a feature e um merge com dois pais.
