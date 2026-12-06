# Estudos-Pessoais-de-Git-e-GitHub
Estudos pessoais de Git e Github

# Guia Rápido: Git e GitHub

## Configuração Inicial

1. Baixe e instale o **Git**.
2. Acesse a pasta onde você vai colocar o código, clique com o **botão direito** e selecione **Git Bash Here**.
   > **Dica:** Caso não veja a pasta oculta `.git` dentro do diretório, vá na aba **Exibir (View)** do explorador de arquivos e marque a opção **Itens ocultos (Hidden items)**.

---

## Comandos Básicos do Git

* **`git init`**  
  Inicia um novo repositório Git na pasta atual.

* **`git status`**  
  Verifica o status atual dos arquivos no repositório (modificados, adicionados, etc.).

* **`git add "nome-do-arquivo"`**  
  Adiciona um arquivo específico para a área de preparação (*staging*).

* **`git add .`**  
  Adiciona todos os arquivos modificados/novos de uma vez.

* **`git commit -m "mensagem"`**  
  Salva as alterações adicionadas no histórico local com uma mensagem descritiva.

* **`git remote add origin <URL-do-repositorio>`**  
  Define o endereço remoto (GitHub) para onde o código será enviado.

* **`git push`**  
  Envia os commits locais para o repositório remoto no GitHub.

* **`git reflog`**  
  Exibe o histórico de versões e movimentações do código (o item do topo é a versão atual).

---

## Fluxo Básico de Envio

1. `git add .` *(prepara os arquivos)*
2. `git commit -m "sua mensagem"` *(salva a versão localmente)*
3. `git push` *(envia para o GitHub)*
