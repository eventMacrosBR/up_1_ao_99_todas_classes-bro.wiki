## Terminologia

- **upstream**: repositório do projeto principal (https://github.com/eventMacrosBR/up_1_ao_99_todas_classes-bro)
- **origin**: seu fork do repositório (exemplo https://github.com/vitorsilverio/up_1_ao_99_todas_classes-bro)

## Antes de começar

- Faça um fork do projeto no seu Github
![fork-image](https://i.imgur.com/TajIzAn.png)
- Clone seu fork no GitHub localmente

   - Lembrando que: no lugar de `seu-usuario`, coloque o seu nome de usuário no github

```
git clone https://github.com/seu-usuario/up_1_ao_99_todas_classes-bro.git
```
![](https://i.imgur.com/csyIMlO.png)
- Baixe os submodulos
```
git submodule update --init --recursive
```
![](https://i.imgur.com/VJYy7KY.png)
- Defina seu upstream para o repositório principal
```
git remote add upstream https://github.com/eventMacrosBR/up_1_ao_99_todas_classes-bro.git
```
Obs: é normal não aparecer nenhuma mensagem

![](https://i.imgur.com/Cr8drsV.png)

- Defina suas configurações de identificação Git

```
git config --global user.name "seu-usuario"
git config --global user.email seu-email@exemplo.com
```
![](https://i.imgur.com/TqTKIha.png)

## Crie novos branch

- Crie seu branch a partir do ultimo upstream master (Obs: por favor use branchs-com-nomes-nesse-formato)

    - `git fetch upstream && git checkout -b branch-novo upstream master`
- `Push` seu branch novo para `origin` (necessário depois para um `pull request`)

    - `git push origin branch-novo`

- Como podem ver na imagem, o branch pode ter qualquer nome, desde que:
   - **NÃO** tenha espaços no nome
   - Não contenha caracteres especiais (eu evitaria)
   - Preferencialmente siga esse padrão: separar cada palavra com um hífen (isso aqui: - )

![](https://i.imgur.com/ItTK9vn.png)

## Criando um commit
- Modifique ou crie arquivos que deseja fazer a mudança
   - Ou seja, qualquer coisa que vc queria adicionar ao repositório, foi pra isso que vc seguiu todo esse tutorial até agora certo?
- Use o comando `git status` para checar quais arquivos tem mudanças
![](https://i.imgur.com/N68znh4.png)
- Adicione as mudanças com `git add nome-do-arquivo` ou `git add .` caso queira adicionar todas as mudanças ao seu commit
- Crie seu commit `git commit -m "Mensagem descritiva do que mudei"`
  - Nesse exemplo específico, eu fiz uma alteração no arquivo de builds do arcano, e coloquei uma mensagem de commit bem descritiva, para que outras pessoas que vejam saiba do que se trata
![](https://i.imgur.com/6HtSnvo.png)

## Seu branch está perto de ficar pronto, agora você está pronto para fazer o pull request!

- Do seu branch, faça o rebase upstream/master
```
git checkout branch-novo
git rebase -i upstream/master
```
- Atualize origin/branch-novo

```
git push origin branch-novo --force
```

- Crie um pull request no GitHub para merge origin/branch-novo em upstream/master

## Receba o feedback do time

- Corrija cada comentário com um commit quando necessário
## Uma vez que seu pull request estiver pronto ele está pronto para o merge

- De seu branch, rebase interativamente para squash todos os novos commits (que foram resultados do feedback) em commit que eles estavam corrigindo
```
git checkout branch-novo
git rebase -i upstream/master
```
- Agora, você deve ver um arquivo contendo todos commits do seu branch.
- Para todos os commits que foram correções de feedback, substitua pick por fixup. Reordene se preciso (atenção, você pode criar conflitos nesse estágio! Resolva-os cuidadosamente, então use `git rebase --continue`)
- Você também pode mudar as mensagens de commit com reword.
- Os seguintes passos são direcionados ao Git (Eles não especificos do projeto, então não deveria ter problemas se utilizar o Git regularmente.)
- Rebase completo!
- Update origin/branch-novo
```
git push origin branch-novo --force
```
## Merge seu branch no repositório

- Sempre merge usando o botão >merge< no pull request do GitHub

---
Está foi uma tradução e adaptação do fluxo em https://citra-emu.org/wiki/typical-git-workflow/

### Cenário A: Você fez algum trabalho no seu branch… Então, alguém commitou algo em `upstream/master` que vocÊ quer!

- Tenha certeza que está no seu `branch`

- `git checkout branch-novo`
Faça o rebase upstream/master nele. Com o rebase, mova todas suas alterações para o topo, e ponha todas as novas mudanças imediatamente depois de onde você criou o branch. O objetivo é que o branch agora apareça como se você tivesse criado ele neste momento a partir upstream/master, e então commitou todas as coisas novas.

```
git rebase upstream/master
```

### Cenario B: Você fez mais algum trabalho em seu branch… Então, alguém commitou algo ao upstream/master que vai causa um conflito com o que você está tentando fazer para subir no upstream/master!

- Do seu branch, rebase upstream/master
```
git checkout branch-novo
git rebase -i upstream/master
```
