# 🚀 Estudos Pessoais de Git e GitHub

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Andamento-brightgreen?style=for-the-badge)

Repositório dedicado às minhas anotações, comandos essenciais e boas práticas aprendidas durante meus estudos sobre controle de versão com **Git** e hospedagem de código no **GitHub**.

---

## 📋 Índice

* [⚙️ Configuração Inicial](#️-configuração-inicial)
* [💻 Comandos Básicos do Git](#-comandos-básicos-do-git)
* [🔄 Fluxo Básico de Envio](#-fluxo-básico-de-envio)

---

## ⚙️ Configuração Inicial

1. Faça o download e instale o [Git](https://git-scm.com/downloads) na sua máquina.
2. Navegue até a pasta onde o seu projeto ficará armazenado.
3. Clique com o **botão direito** dentro da pasta e selecione **Git Bash Here**.

> 💡 **Dica:** Caso não consiga visualizar a pasta oculta `.git` após iniciar o repositório, abra o Explorador de Arquivos do Windows, vá na aba **Exibir (View)** e marque a opção **Itens ocultos (Hidden items)**.

---

## 💻 Comandos Básicos do Git

| Comando | Descrição |
| :--- | :--- |
| `git init` | Inicia um novo repositório Git local na pasta atual. |
| `git status` | Verifica o estado atual dos arquivos (modificados, novos ou prontos para commit). |
| `git add "nome-do-arquivo"` | Adiciona um arquivo específico para a área de preparação (*staging area*). |
| `git add .` | Adiciona **todos** os arquivos modificados ou novos de uma só vez. |
| `git commit -m "mensagem"` | Registra as alterações no histórico local com uma mensagem descritiva. |
| `git remote add origin <URL>` | Conecta o repositório local a um repositório remoto no GitHub. |
| `git push` | Envia os commits locais para o repositório remoto no GitHub. |
| `git reflog` | Exibe o histórico detalhado de versões e movimentações (o item do topo é o atual). |

---

## 🔄 Fluxo Básico de Envio

Para enviar suas alterações locais para o GitHub no dia a dia, siga esta ordem:

```bash
# 1. Prepara todos os arquivos modificados
git add .

# 2. Salva a versão localmente com uma mensagem
git commit -m "feat: descrição das alterações"

# 3. Envia os commits para o repositório remoto
git push
