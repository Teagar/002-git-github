# Gabarito 03

```bash
ssh-keygen -t ed25519 -C "ana@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-keygen -y -f ~/.ssh/id_ed25519
ssh -T git@github.com
```

A saída de `ssh-keygen -y` é a chave pública a cadastrar em **Settings > SSH and GPG keys**. O arquivo `id_ed25519` é privado e nunca deve ser compartilhado.
