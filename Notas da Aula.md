# Principais ações e comandos do git e github

## Conectando um projeto a um repositorio
Para colocar um projeto dentro de um repositorio , o github ja cria o exato comando que você precisa rodar :

git init
git add "nome do arquivo ou usar um '.' para levar tudo"
git commit -m "first commit"
git branch -M main
git remote add "Https(ou ssh) do repositorio do git"
git push -u origin main

## Clonar um repositorio 
para clonar um repositorio, é preciso usar o comando:
  git clone "url do projeto"
isso deve ser rodado no seu terminal, tanto no windows e linux(que é o meu)

## Realizando um commit

comandos usados nessa parte da aula:
-git status : ele mostra o status de atualizaçôes do codigo, se eu quiser mudar algo 
 é preciso usar esse comando. 

git add . : apos realizar as mudanças no codigo, para adicionar, você deve usa-lo para
autalizar todos, se não quiser é so usar | git add 'Nome do Arquivo' |

git commit : ele é para registrar as mudanças feitas no seu codigo para o git hub.
uma pratica boa é , antes de usar esse comando adicionar na frente dele o | -m "(aqui voce escreve sua mudança)" |

git log : ele ve o historico de commits
