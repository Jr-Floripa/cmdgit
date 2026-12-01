# COMANDOS SIMPLES DO GIT!
 
Este repositório traz um resumo dos principais comandos do git, mas também documentação completa pelo link da pagína [documentação oficial do git em português.](https://git-scm.com/docs/git/pt_BR)

## 📚 Guia Rápido de Comandos Git

### Configuração Inicial
>Comando	Descrição 
- git config --global user.name "Seu Nome" |	Configura o nome do usuário
- git config --global user.email "email@email.com"	| Configura o e-mail
- git config --list	| Mostra configurações atuais

### Criar Repositório
>Comando	Descrição
- git init	| Inicializa um repositório local
- git clone (URL_DO_REPOSITORIO) |	Clona um repositório remoto

### Verificar Estado
>Comando	Descrição
- git status	Mostra situação atual
- git log	Histórico completo
- git log --oneline	Histórico resumido
- git branch	Mostra branch atual
- git remote -v	Mostra repositórios remotos
  
### Trabalhando com Arquivos
>Comando	Descrição
- git add .	| Adiciona todos os arquivos
- git add (nomeArquivo)	| Adiciona arquivo específico
- git restore (nomeArquivo) |	Descarta alterações
- git restore --staged (nomeArquivo) |	Remove do stage
  
### Commit
>Comando	Descrição
- git commit -m ("mensagem")	| Cria commit
- git commit --amend -m ("nova mensagem")	| Corrige último commit
  
### Branches
>Comando	Descrição
- git branch | Lista branches
- git branch (nova-branch) |	Cria branch
- git checkout (nova-branch) |	Troca de branch
- git checkout -b (nova-branch) |	Cria e troca
- git branch -M main	| Renomeia branch
- git branch -d (nome-branch) |	Remove branch local
  
### GitHub (Remote)
>Comando	Descrição
- git remote add origin URL	Adiciona remoto
- git remote remove origin	Remove remoto
- git remote -v	Lista remotos
  
### Push
>Comando	Descrição
- git push origin main |	Envia para GitHub
- git push -u origin main	| Define upstream
- git push --force	| Sobrescreve remoto (usar com cuidado)
  
### PUll
>Comando	Descrição
- git pull	| Baixa e mescla
- git pull origin main |	Atualiza branch
- git pull origin main --rebase	| Reorganiza histórico

### Sincronização Completa
>Shell
* git add .
* git commit -m "feat: minha alteração"
* git push origin main
* 
### Corrigindo Problemas Comuns
Ver branch atual
>Shell
* git branch
  
### Ver histórico simplificado
>Shell
* git log --oneline
  
### Verificar remoto
>Shell
* git remote -v
  
### Cancelar rebase
>Shell
* git rebase --abort
  
### Continuar rebase
>Shell
* git rebase --continue
  
### Resolver conflito e marcar como resolvido
>Shell
* git rebase --continue

 

