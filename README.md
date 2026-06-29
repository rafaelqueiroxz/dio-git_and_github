<div align="center">

# 💻 DIO | Git & GitHub

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

Repository created during the **Git and GitHub: First Steps and Environment Setup** course by [Digital Innovation One (DIO)](https://dio.me/).

**Jump to:** [🇺🇸 English](#-english) · [🇧🇷 Português](#-português)

</div>

---

# 🇺🇸 English

## Documentation
- [Git Docs](https://git-scm.com/docs/git)
- [GitHub Docs](https://docs.github.com/en)

## Course Lessons

| # | Lesson | Summary |
|---|--------|---------|
| 1 | Creating and Cloning Repositories | Initialize or clone a Git repository |
| 2 | Saving Changes to the Local Repository | Stage and commit your changes |
| 3 | Undoing Changes in the Local Repository | Revert, reset, and restore your work |
| 4 | Pushing and Pulling from the Remote Repository | Sync between local and remote |
| 5 | Branches — Creating, Merging, and Handling Conflicts | Parallel development and conflict resolution |
| 6 | Branches — Useful Day-to-Day Commands | `fetch`, `diff`, `stash`, and more |

---

### Lesson 1 — Creating and Cloning Repositories

**Option 1 — Initialize a new repository:**
```bash
mkdir folder-name && cd folder-name/
git init
git remote add origin https://github.com/your-username/your-repo.git
```

**Option 2 — Clone an existing repository:**
```bash
git clone https://github.com/username/repo.git

# Clone into a custom-named folder:
git clone https://github.com/username/repo.git custom-name
```

> 💡 Cloning automatically sets up the `origin` remote — no need to run `git remote add` separately.

---

### Lesson 2 — Saving Changes to the Local Repository

The Git workflow moves files through three states:
```
Working Directory  →  Staging Area  →  Repository
     (edited)           (git add)       (git commit)
```

```bash
git status                          # Check the state of your files
git add README.md                   # Stage a specific file
git add .                           # Stage all modified files
git commit -m "description"         # Save staged changes
git log                             # View commit history
```

> ⚠️ Git does not track empty directories. Add a `.gitkeep` file inside them.  
> 🔒 Keep sensitive files (like `.env`) out of commits by adding them to `.gitignore`:
```bash
echo .env >> .gitignore
```

---

### Lesson 3 — Undoing Changes in the Local Repository

```bash
rm -rf .git                              # Remove Git from a folder (use with caution!)
git restore README.md                    # Discard unsaved changes to a file
git commit --amend -m "new message"      # Edit the last commit message
git reflog                               # View full history, including deleted commits
git reset <file>                         # Unstage a file
git restore --staged <file>              # Alternative to unstage a file
```

**Reverting to a previous commit — choose your mode:**

| Command | What happens |
|---------|-------------|
| `git reset --soft <hash>` | Undoes commit, keeps changes **staged** |
| `git reset --mixed <hash>` | Undoes commit, keeps changes in **working directory** (default) |
| `git reset --hard <hash>` | Undoes commit and **permanently deletes** all subsequent changes |

> ⚠️ `--hard` is irreversible. Always double-check the commit hash before running it.

---

### Lesson 4 — Pushing and Pulling from the Remote Repository

```bash
git push -u origin main    # Send commits to GitHub (-u sets the default upstream)
git pull                   # Download and merge remote changes
```

> 💡 **Pro tip:** Press `.` while browsing any repository on GitHub to open a VS Code-like editor directly in your browser.

---

### Lesson 5 — Branches: Creating, Merging, and Handling Conflicts

A branch is an independent line of development — a parallel copy of your project.
```
main:     A --- B --- C
                       \
feature:                D --- E
```

```bash
git checkout -b branch-name    # Create and switch to a new branch
git checkout main              # Switch back to main
git branch                     # List all branches
git merge branch-name          # Merge a branch into the current one
git branch -d branch-name      # Delete a branch after merging
```

**Resolving merge conflicts:**
1. Run `git pull` to trigger conflict markers in the affected files.
2. Open the file and edit the conflict zone:
```
<<<<<<< HEAD
Your local version
=======
Remote version
>>>>>>> origin/main
```
3. Keep the correct version, remove the markers, then:
```bash
git add . && git commit -m "resolved merge conflict" && git push origin main
```

---

### Lesson 6 — Branches: Useful Day-to-Day Commands

```bash
git fetch origin main          # Download remote changes WITHOUT merging
git diff main origin/main      # Compare local and remote branches
git merge origin/main          # Merge remote changes after fetching

# Clone only a specific branch:
git clone <url> --branch branch-name --single-branch
```

**Stashing uncommitted changes temporarily:**
```bash
git stash          # Save current changes and clean the working directory
git stash list     # List all stashed entries
git stash pop      # Restore the latest stash and remove it from the list
git stash apply    # Restore the latest stash but keep it in the list
```

---

### ⚡ Quick Command Reference

| Command | Description |
|---------|-------------|
| `git init` | Initialize a repository |
| `git clone <url>` | Clone a remote repository |
| `git status` | Check file states |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Commit staged changes |
| `git log` / `git reflog` | View commit history |
| `git push -u origin main` | Push commits to GitHub |
| `git pull` | Fetch + merge remote changes |
| `git fetch origin main` | Fetch without merging |
| `git checkout -b <name>` | Create and switch branch |
| `git merge <branch>` | Merge a branch |
| `git branch -d <name>` | Delete a branch |
| `git stash` / `git stash pop` | Stash and restore changes |
| `git reset --hard <hash>` | Hard reset to a commit |
| `git restore <file>` | Discard file changes |

---
---

# 🇧🇷 Português

## Documentação
- [Documentação do Git](https://git-scm.com/docs/git)
- [Documentação do GitHub](https://docs.github.com/pt)

## Aulas do Curso

| # | Aula | Resumo |
|---|------|--------|
| 1 | Criando e Clonando Repositórios | Inicializar ou clonar um repositório Git |
| 2 | Salvando Alterações no Repositório Local | Adicionar ao stage e fazer commits |
| 3 | Desfazendo Alterações no Repositório Local | Reverter, resetar e restaurar seu trabalho |
| 4 | Enviando e Baixando Alterações com o Repositório Remoto | Sincronizar local e remoto |
| 5 | Branches — Criando, Mesclando e Resolvendo Conflitos | Desenvolvimento paralelo e resolução de conflitos |
| 6 | Branches — Comandos Úteis do Dia a Dia | `fetch`, `diff`, `stash` e mais |

---

### Aula 1 — Criando e Clonando Repositórios

**Opção 1 — Inicializar um novo repositório:**
```bash
mkdir nome-da-pasta && cd nome-da-pasta/
git init
git remote add origin https://github.com/seu-usuario/seu-repositorio.git
```

**Opção 2 — Clonar um repositório existente:**
```bash
git clone https://github.com/usuario/repositorio.git

# Clonar em uma pasta com nome personalizado:
git clone https://github.com/usuario/repositorio.git nome-personalizado
```

> 💡 Ao clonar, o Git já configura o `origin` automaticamente — não é necessário rodar `git remote add` separadamente.

---

### Aula 2 — Salvando Alterações no Repositório Local

O fluxo do Git move arquivos por três estados:
```
Diretório de Trabalho  →  Área de Staging  →  Repositório
       (editado)              (git add)          (git commit)
```

```bash
git status                          # Verifica o estado dos arquivos
git add README.md                   # Adiciona um arquivo específico ao stage
git add .                           # Adiciona todos os arquivos modificados
git commit -m "descrição"           # Salva as alterações staged
git log                             # Visualiza o histórico de commits
```

> ⚠️ O Git não rastreia diretórios vazios. Adicione um arquivo `.gitkeep` dentro deles.  
> 🔒 Mantenha arquivos sensíveis (como `.env`) fora dos commits adicionando-os ao `.gitignore`:
```bash
echo .env >> .gitignore
```

---

### Aula 3 — Desfazendo Alterações no Repositório Local

```bash
rm -rf .git                              # Remove o Git de uma pasta (use com cuidado!)
git restore README.md                    # Descarta alterações não salvas em um arquivo
git commit --amend -m "nova mensagem"    # Edita a mensagem do último commit
git reflog                               # Histórico completo, incluindo commits deletados
git reset <arquivo>                      # Remove um arquivo do staging
git restore --staged <arquivo>           # Alternativa para remover do staging
```

**Revertendo para um commit anterior — escolha o modo:**

| Comando | O que acontece |
|---------|----------------|
| `git reset --soft <hash>` | Desfaz o commit, mantém alterações **no stage** |
| `git reset --mixed <hash>` | Desfaz o commit, mantém alterações no **diretório de trabalho** (padrão) |
| `git reset --hard <hash>` | Desfaz o commit e **deleta permanentemente** todas as alterações subsequentes |

> ⚠️ `--hard` é irreversível. Sempre verifique o hash do commit antes de executar.

---

### Aula 4 — Enviando e Baixando Alterações com o Repositório Remoto

```bash
git push -u origin main    # Envia commits para o GitHub (-u define o upstream padrão)
git pull                   # Baixa e mescla as alterações remotas
```

> 💡 **Dica:** Pressione `.` enquanto navega em qualquer repositório no GitHub para abrir um editor idêntico ao VS Code direto no navegador.

---

### Aula 5 — Branches: Criando, Mesclando e Resolvendo Conflitos

Uma branch é uma linha de desenvolvimento independente — uma cópia paralela do seu projeto.
```
main:     A --- B --- C
                       \
feature:                D --- E
```

```bash
git checkout -b nome-da-branch    # Cria e acessa uma nova branch
git checkout main                 # Volta para a main
git branch                        # Lista todas as branches
git merge nome-da-branch          # Mescla uma branch na atual
git branch -d nome-da-branch      # Deleta uma branch após o merge
```

**Resolvendo conflitos de merge:**
1. Execute `git pull` para acionar os marcadores de conflito nos arquivos afetados.
2. Abra o arquivo e edite a zona de conflito:
```
<<<<<<< HEAD
Sua versão local
=======
Versão remota
>>>>>>> origin/main
```
3. Mantenha a versão correta, remova os marcadores e então:
```bash
git add . && git commit -m "conflito de merge resolvido" && git push origin main
```

---

### Aula 6 — Branches: Comandos Úteis do Dia a Dia

```bash
git fetch origin main          # Baixa alterações remotas SEM mesclar
git diff main origin/main      # Compara branch local e remota
git merge origin/main          # Mescla as alterações remotas após o fetch

# Clonar apenas uma branch específica:
git clone <url> --branch nome-da-branch --single-branch
```

**Guardando alterações temporariamente com stash:**
```bash
git stash          # Salva as alterações atuais e limpa o diretório de trabalho
git stash list     # Lista todas as entradas do stash
git stash pop      # Restaura o stash mais recente e o remove da lista
git stash apply    # Restaura o stash mais recente, mas o mantém na lista
```

---

### ⚡ Referência Rápida de Comandos

| Comando | Descrição |
|---------|-----------|
| `git init` | Inicializa um repositório |
| `git clone <url>` | Clona um repositório remoto |
| `git status` | Verifica o estado dos arquivos |
| `git add .` | Adiciona todas as alterações ao stage |
| `git commit -m "msg"` | Faz commit das alterações staged |
| `git log` / `git reflog` | Visualiza o histórico de commits |
| `git push -u origin main` | Envia commits para o GitHub |
| `git pull` | Baixa e mescla alterações remotas |
| `git fetch origin main` | Baixa sem mesclar |
| `git checkout -b <nome>` | Cria e acessa uma branch |
| `git merge <branch>` | Mescla uma branch |
| `git branch -d <nome>` | Deleta uma branch |
| `git stash` / `git stash pop` | Guarda e restaura alterações |
| `git reset --hard <hash>` | Reset total para um commit |
| `git restore <arquivo>` | Descarta alterações em um arquivo |

---

<div align="center">

## 🏆 Certificado de Conclusão

![DIO Certificate](CursoGitEGitHub.pdf)

**Rafael Arão Queiroz** — *Git e GitHub: Primeiros Passos e Configuração do Ambiente*  
Concluído em 28 de Junho de 2026 · Digital Innovation One (DIO)

</div>