<header>

# Olá, GitHub Actions

_Crie e execute um fluxo de trabalho do GitHub Actions._

</header>

## Etapa 1: Crie um arquivo de fluxo de trabalho

_Bem-vindo ao "Olá, GitHub Actions"! :wave:_

**O que é _GitHub Actions_?**: O GitHub Actions é uma maneira flexível de automatizar quase todos os aspectos do fluxo de trabalho de software da sua equipe. Você pode automatizar testes, implantar continuamente, revisar código, gerenciar problemas e pull requests e muito mais. A melhor parte é que esses fluxos de trabalho são armazenados como código no seu repositório e facilmente compartilhados e reutilizados entre as equipes. Para saber mais, confira estes recursos:

- A página de recursos do GitHub Actions, consulte [GitHub Actions](https://github.com/features/actions).
- A documentação do usuário do "GitHub Actions", consulte [GitHub Actions](https://docs.github.com/actions).

**O que é um _fluxo de trabalho_?**: Um fluxo de trabalho é um processo automatizado configurável que executará uma ou mais tarefas. Os fluxos de trabalho são definidos em arquivos especiais no diretório `.github/workflows` e são executados com base no evento escolhido. Para este exercício, usaremos um evento `pull_request`.

- Para ler mais sobre fluxos de trabalho, tarefas e eventos, consulte "[Entendendo as Ações do GitHub](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)".
- Se quiser saber mais sobre o evento `pull_request` antes de usá-lo, consulte "[pull_request](https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads#pull_request)".

Para começar, executamos um fluxo de trabalho de Ações em seu novo repositório que, entre outras coisas, criou uma ramificação para você trabalhar, chamada `welcome-workflow`.

### :keyboard: Atividade: Criar um arquivo de fluxo de trabalho

1. Abra uma nova aba do navegador e navegue até o mesmo repositório. Em seguida, siga as etapas da sua segunda aba enquanto lê as instruções nesta aba.
1. Crie um pull request. Ele conterá todas as alterações que você fará ao longo desta parte do curso.

Clique na aba **Pull Requests**, clique em **Novo pull request**, defina `base: main` e `compare:welcome-workflow`, clique em **Criar pull request** e, em seguida, clique em **Criar pull request** novamente.

1. Navegue até a aba **Código**.
1. No menu suspenso do branch **main**, clique no branch **welcome-workflow**.

1. Navegue até a pasta `.github/workflows/`, selecione **Adicionar arquivo** e clique em **Criar novo arquivo**.
1. No campo **Nomeie seu arquivo**, insira `welcome.yml`.
1. Adicione o seguinte conteúdo ao arquivo `welcome.yml`:

``yaml copy
name: Post welcome comment
on:
pull_request:
types: [opened]
permissions:
pull-requests: write
```

1. Para confirmar suas alterações, clique em **Confirmar alterações**.
1. Digite uma mensagem de confirmação, selecione **Confirmar diretamente na ramificação welcome-workflow** e clique em **Confirmar alterações**.
1. Aguarde cerca de 20 segundos e atualize esta página (aquela da qual você está seguindo as instruções). Um fluxo de trabalho de Ações separado no repositório (não o fluxo de trabalho que você criou) será executado e substituirá automaticamente o conteúdo deste arquivo README pelas instruções para a próxima etapa.

<footer>

---

Obtenha ajuda: [Publique em nosso fórum de discussão](https://github.com/orgs/skills/discussions/categories/hello-github-actions) &bull; [Consulte a página de status do GitHub](https://www.githubstatus.com/)

&copy; GitHub 2023 &bull; [Código de Conduta](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [Licença MIT](https://gh.io/mit)

</footer>
