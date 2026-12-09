# 🚀 Estudos Pessoais de Git e GitHub

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Andamento-brightgreen?style=for-the-badge)

Repositório dedicado às minhas anotações, comandos essenciais e fluxos de trabalho aprendidos no curso de **Git e GitHub** (Dev Aprender - Jhonatan).

* **Git:** Sistema de controle de versão distribuído.
* **GitHub:** Plataforma na nuvem onde armazenamos e compartilhamos nossos repositórios Git.

---

## 📋 Índice

* [⚙️ Instalação e Configuração Inicial](#️-instalação-e-configuração-inicial)
* [💻 Comandos Básicos e Ciclo de Atualização](#-comandos-básicos-e-ciclo-de-atualização)
* [⏪ Histórico e Navegação entre Versões](#-histórico-e-navegação-entre-versões)
* [🌿 Branches (Ramificações) e Merge](#-branches-ramificações-e-merge)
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
1. Entre na pasta do seu projeto, clique com o **botão direito** e selecione **Git Bash Here**.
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

# 2. Cria um ponto na história com uma mensagem descritiva
git commit -m "feat: descrição das alterações"

# 3. Envia as alterações para o GitHub
git push
```

---

## ⏪ Histórico e Navegação entre Versões

Você pode consultar o histórico de commits e viajar entre versões antigas e atuais caso algo quebre no código local:

1. **Ver o histórico e copiar o ID do commit:**
   ```bash
   git reflog
   ```
   *(O item no topo da lista é sempre a versão mais atual. Copie o código/ID da versão desejada).*

2. **Voltar (ou avançar) para uma versão específica:**
   ```bash
   git reset --hard <ID-do-commit>
   ```
   > ⚠️ **Atenção:** Use o `--hard` apenas quando tiver certeza, pois ele descarta alterações locais não salvas para restaurar exatamente o estado daquele ID. Para voltar ao estado mais recente, rode `git reflog` novamente, pegue o ID anterior e execute o `git reset --hard`.

---

## 🌿 Branches (Ramificações) e Merge

**Branches** são linhas paralelas de desenvolvimento. Pense na branch principal (`main` ou `master`) como a "realidade original" (código oficial funcionando) e nas outras branches como "realidades paralelas" onde você testa novas funcionalidades sem quebrar o projeto principal.

* **Projetos individuais:** Trabalhar apenas na branch principal costuma ser suficiente.
* **Projetos grandes ou em equipe:** Cada funcionalidade nova é feita em uma branch separada e depois unida (**merge**) à principal.

### Comandos de Branch
```bash
# Lista todas as branches (a atual aparece em verde com um *)
git branch

# Cria uma nova branch (ex: staging)
git branch staging

# Muda para a branch desejada
git checkout staging

# Cria uma nova branch a partir da principal e já muda para ela
git checkout -b sistema_de_login main

# Envia uma branch recém-criada para o GitHub pela primeira vez
git push --set-upstream origin sistema_de_login
```

### Fluxo Completo de Trabalho com Branches e Merge
> ⚠️ **Regra de ouro antes do Merge:** Sempre atualize sua branch principal com `git pull` antes de unir códigos, garantindo que você tem as alterações mais recentes feitas por outras pessoas no servidor.

```bash
# 1. Na branch principal, baixe as últimas atualizações do servidor
git checkout main
git pull

# 2. Crie e entre na branch da nova funcionalidade
git checkout -b sistema_de_login main

# 3. Desenvolva, teste e salve seu trabalho na nova branch
git add .
git commit -m "feat: adiciona sistema de login"

# 4. Volte para a branch principal e atualize novamente
git checkout main
git pull

# 5. Una (merge) a branch temporária na principal e envie para o GitHub
git merge sistema_de_login
git push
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
| `git add "arquivo"` | Adiciona um arquivo específico para o próximo commit. |
| `git add .` | Adiciona todos os arquivos modificados/novos ao próximo commit. |
| `git commit -m "msg"` | Cria um novo commit salvando as alterações com uma mensagem. |
| `git remote add origin <URL>` | Vincula o repositório local ao repositório remoto no GitHub. |
| `git push` | Envia os commits locais para a branch ativa na nuvem. |
| `git pull` | Baixa e aplica as atualizações do servidor na branch ativa. |
| `git reflog` | Exibe o histórico de versões e IDs de commits. |
| `git reset --hard <ID>` | Restaura o código local exatamente para o estado do commit informado. |
| `git branch` | Lista as branches existentes e destaca a branch atual. |
| `git checkout <branch>` | Alterna para outra branch existente. |
| `git checkout -b <nova> <origem>` | Cria uma nova branch a partir da origem e muda para ela. |
| `git merge <branch>` | Une as alterações da branch informada dentro da branch em que você está. |

---

<div align="center">
  Feito com 💙 durante meus estudos de versionamento de código.
</div>
