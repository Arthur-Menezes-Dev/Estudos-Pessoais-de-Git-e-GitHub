# 🚀 Estudos Pessoais de Git e GitHub

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Andamento-brightgreen?style=for-the-badge)

Repositório dedicado às minhas anotações, comandos essenciais e fluxos de trabalho aprendidos durante meus estudos de **Git e GitHub** (Dev Aprender - Jhonatan & Fernanda Kipper).

* **Git:** Sistema de controle de versão **open source** (código aberto — gratuito, auditável e sem controle de uma única empresa) que guarda o histórico de versões do código através de arquivos de diferenças (**diffs**).
* **GitHub:** Plataforma na nuvem onde armazenamos, sincronizamos e compartilhamos nossos repositórios Git.

---

## 📋 Índice

* [⚙️ Instalação e Configuração Inicial](#️-instalação-e-configuração-inicial)
* [💻 Comandos Básicos e Ciclo de Atualização](#-comandos-básicos-e-ciclo-de-atualização)
* [🔍 Inspecionando e Descartando Alterações](#-inspecionando-e-descartando-alterações)
* [⏪ Histórico e Navegação entre Versões (`log` vs `reflog`)](#-histórico-e-navegação-entre-versões-log-vs-reflog)
* [🌿 Branches (Ramificações), Merge e Fetch](#-branches-ramificações-merge-e-fetch)
* [🤝 Pull Request (Revisão em Equipe)](#-pull-request-revisão-em-equipe)
* [🙈 Ignorando Arquivos (.gitignore)](#-ignorando-arquivos-gitignore)
* [📚 Resumo Rápido de Comandos](#-resumo-rápido-de-comandos)

---

## ⚙️ Instalação e Configuração Inicial

### 1. Instalação
1. Acesse [git-scm.com](https://git-scm.com) e baixe a versão para o seu Sistema Operacional (siga a instalação padrão clicando em *Next*).
2. Para confirmar se deu certo, abra o terminal e digite:
   ```bash
   git --help
   ```
   *(Se aparecer uma lista de comandos, a instalação foi concluída com sucesso).*

### 2. Identificação no Computador
Se for a primeira vez usando o Git na máquina, configure seu nome e e-mail (os mesmos da sua conta do GitHub):

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"
```

### 3. Iniciando um Repositório na Pasta
1. Entre na pasta do seu projeto, clique com o **botão direito** e selecione **Git Bash Here** (ou abra pelo terminal).
2. Inicialize o Git com `git init`.

> 💡 **Dica:** Para visualizar a pasta oculta `.git` no Windows, abra o Explorador de Arquivos, vá na aba **Exibir (View)** e marque **Itens ocultos (Hidden items)**.

---

## 💻 Comandos Básicos e Ciclo de Atualização

### Conectando e Enviando pela Primeira Vez
```bash
# Inicia o repositório local
git init

# Adiciona todos os arquivos para preparação
git add .

# Salva a primeira versão localmente
git commit -m "feat: primeiro commit"

# Conecta sua pasta local ao repositório criado no GitHub
git remote add origin <URL-do-repositorio>

# Define a branch principal e envia o código (hoje usa-se 'main' ou 'master')
git push --set-upstream origin main
```

### Ciclo Padrão de Atualização (Dia a Dia)
Sempre que alterar ou criar novos arquivos no projeto, repita estes 3 passos:

```bash
# 1. Prepara os arquivos (use 'git add "arquivo"' para um específico ou '.' para todos)
git add .

# 2. Cria um ponto na história com uma mensagem descritiva (gera um hash/ID único)
git commit -m "feat: descrição das alterações"

# 3. Envia as alterações para o GitHub
git push origin main
```

---

## 🔍 Inspecionando e Descartando Alterações

Antes de rodar `git add`, você pode conferir exatamente o que mudou no código ou desfazer alterações indesejadas:

* **Ver quais arquivos foram alterados ou não salvos:**
  ```bash
  git status
  ```
* **Ver o que mudou linha por linha dentro dos arquivos (antes do `git add`):**
  ```bash
  git diff
  ```
* **Descartar alterações feitas em um arquivo (antes do commit):**
  ```bash
  git restore index.html
  ```

---

## ⏪ Histórico e Navegação entre Versões (`log` vs `reflog`)

Cada commit possui um **hash** (ID único de identificação), e o ponteiro `(HEAD -> main)` indica em qual versão você está no momento.

| Comando | O que faz | Quando usar |
| :--- | :--- | :--- |
| `git log` | Mostra o histórico oficial de commits (autor, data e mensagem). | Para ler a evolução limpa do projeto. |
| `git reflog` | Mostra o histórico local de todas as movimentações do `HEAD` (inclusive commits apagados). | Como **rede de segurança** para resgatar código após um `reset --hard` ou erro local. |

### Viajando entre versões antigas e atuais
1. **Encontre o hash (ID) do commit desejado:**
   ```bash
   git reflog
   ```
   *(O item no topo da lista é sempre a versão mais atual).*

2. **Volte (ou avance) para o commit específico:**
   ```bash
   git reset --hard <hash-do-commit>
   ```
   > ⚠️ **Atenção:** Use o `--hard` apenas quando tiver certeza, pois ele descarta alterações locais não salvas para restaurar exatamente o estado daquele hash. Para retornar ao ponto mais recente, rode `git reflog`, copie o hash anterior e execute `git reset --hard`.

---

## 🌿 Branches (Ramificações), Merge e Fetch

**Branches** são linhas paralelas de desenvolvimento. A branch principal (`main` ou `master`) guarda a versão estável que está em produção; a partir dela, criamos ramificações para desenvolver novidades sem quebrar o código principal.

### Comandos de Branch
```bash
# Lista todas as branches (a atual aparece em verde com um *)
git branch

# Cria uma nova branch a partir da atual (ex: staging)
git branch staging

# Muda para uma branch existente
git checkout staging

# Cria uma nova branch e já muda para ela automaticamente
git checkout -b nome-da-minha-branch

# Cria uma branch especificando a branch de origem
git checkout -b sistema_de_login main

# Envia a branch recém-criada para o GitHub
git push --set-upstream origin sistema_de_login
```

### Sincronizando com o Remoto (`fetch` vs `pull`)
* **`git fetch`:** Sincroniza o seu repositório local com o histórico do GitHub (traz novas branches criadas na web e atualizações dos colegas), mas **sem alterar** seus arquivos locais ainda. Ideal para ver o que mudou antes de mexer no código.
* **`git pull origin <branch>`:** Baixa os commits do repositório remoto e já aplica/mescla diretamente na sua máquina.

### Fluxo Completo de Trabalho com Branches e Merge
> ⚠️ **Regra de ouro antes do Merge:** Sempre atualize sua branch principal com `git pull` antes de unir códigos, garantindo que você tem as alterações mais recentes feitas por outras pessoas no servidor.

```bash
# 1. Na branch principal, baixe as últimas atualizações do servidor
git checkout main
git pull origin main

# 2. Crie e entre na branch da nova funcionalidade
git checkout -b sistema_de_login

# 3. Desenvolva, teste e salve seu trabalho na nova branch
git add .
git commit -m "feat: adiciona sistema de login"

# 4. Volte para a branch principal e atualize novamente
git checkout main
git pull origin main

# 5. Una (merge) a branch temporária na principal e envie para o GitHub
git merge sistema_de_login
git push origin main
```

---

## 🤝 Pull Request (Revisão em Equipe)

O **Pull Request (PR)** funciona como um "merge democrático". Em equipes, em vez de unir seu código direto na `main`, você envia sua branch para o GitHub e pede para outros programadores revisarem e aprovarem.

1. Envie sua branch de trabalho para o GitHub:
   ```bash
   git push --set-upstream origin sistema_de_login
   ```
2. Acesse o repositório no GitHub e clique no botão verde **Compare & pull request** que aparecerá no topo.
3. Escreva um título claro, descreva o que foi alterado e clique em **Create pull request**.
4. Na aba **Reviewers**, selecione quem vai revisar o código:
   * Se precisarem de ajustes, deixarão comentários de melhoria.
   * Quando aprovado e unido (*merged*), o status do Pull Request ficará **roxo**.

---

## 🙈 Ignorando Arquivos (`.gitignore`)

O arquivo `.gitignore` serve para listar pastas ou arquivos sensíveis/desnecessários que **não** devem ser rastreados pelo Git nem enviados ao GitHub (senhas, chaves de API, arquivos temporários).

1. **Crie o arquivo na raiz do projeto** (logo no início, na branch principal):
   ```bash
   touch .gitignore
   ```
2. **Abra o `.gitignore` no Bloco de Notas** (ou editor de código) e escreva o que deseja ignorar:
   ```text
   # Ignorar uma pasta inteira
   segredos/

   # Ignorar um arquivo específico
   foto.png
   ```
3. **Salve (`Ctrl + S`) e verifique com `git status`:** os arquivos listados não devem mais aparecer como pendentes.
4. **Salve o próprio `.gitignore` no repositório:**
   ```bash
   git add .gitignore
   git commit -m "chore: adiciona arquivo .gitignore"
   git push
   ```

---

## 📚 Resumo Rápido de Comandos

| Comando | O que faz |
| :--- | :--- |
| `git init` | Inicializa um novo repositório Git na pasta atual. |
| `git status` | Mostra o estado atual dos arquivos (modificados, preparados ou não rastreados). |
| `git diff` | Exibe linha por linha o que foi alterado nos arquivos antes do `git add`. |
| `git restore <arquivo>` | Descarta alterações locais não commitadas de um arquivo específico. |
| `git add <arquivo>` / `.` | Adiciona um arquivo específico ou todos (`.`) para o próximo commit. |
| `git commit -m "msg"` | Cria um novo commit salvando as alterações com um hash e mensagem. |
| `git log` | Exibe o histórico oficial de commits da branch atual. |
| `git reflog` | Exibe o histórico local de todas as movimentações e hashes do `HEAD`. |
| `git reset --hard <hash>` | Restaura o código local exatamente para o estado do commit informado. |
| `git remote add <nome> <URL>` | Vincula o repositório local a um repositório remoto (ex: `origin`). |
| `git fetch` | Sincroniza o histórico remoto (novas branches/commits) sem alterar arquivos locais. |
| `git pull <remoto> <branch>` | Baixa e aplica as atualizações do servidor na branch ativa. |
| `git push <remoto> <branch>` | Envia os commits locais para a branch especificada no servidor. |
| `git branch` | Lista as branches existentes e destaca a branch atual. |
| `git checkout <branch>` | Alterna para outra branch existente. |
| `git checkout -b <nova>` | Cria uma nova branch a partir da atual e muda para ela. |
| `git merge <branch>` | Mescla as alterações da branch informada dentro da branch em que você está. |

---

<div align="center">
  Feito com 💙 durante meus estudos de versionamento de código.
</div>
