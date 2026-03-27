# Roteiro Passo a Passo: Enviar o Projeto para o GitHub

Este roteiro mostra como:

1. iniciar o Git no projeto;
2. enviar o projeto inteiro para o GitHub;
3. fazer commits de cada alteracao;
4. compartilhar o projeto com o professor.

## 1. Conferir a pasta do projeto

Abra o terminal na pasta do projeto:

```powershell
cd "C:\Users\luis.oliveira\Documents\VueJs\rotas\projeto-firebase-pinia"
```

## 2. Criar um repositorio no GitHub

No site do GitHub:

1. faca login;
2. clique em `New repository`;
3. escolha um nome para o projeto;
4. clique em `Create repository`.

Sugestao: nao marque a opcao de criar `README`, `.gitignore` ou licenca, porque o projeto ja possui esses arquivos.

## 3. Iniciar o Git no projeto

No terminal, rode:

```powershell
git init
```

Esse comando transforma a pasta em um repositorio Git.

## 4. Verificar os arquivos do projeto

Rode:

```powershell
git status
```

Esse comando mostra os arquivos novos e alterados.

## 5. Adicionar os arquivos para o primeiro commit

Para adicionar tudo:

```powershell
git add .
```

Observacao:
- `node_modules` e `dist` nao entram no envio porque ja estao ignorados no `.gitignore`.

## 6. Criar o primeiro commit

Rode:

```powershell
git commit -m "feat: versao inicial do projeto"
```

Esse commit registra a primeira versao do projeto.

## 7. Definir a branch principal

Rode:

```powershell
git branch -M main
```

## 8. Conectar com o repositorio do GitHub

Copie a URL do repositorio criado no GitHub e rode:

```powershell
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
```

Troque:

- `SEU_USUARIO` pelo seu usuario do GitHub;
- `NOME_DO_REPOSITORIO` pelo nome escolhido.

## 9. Enviar o projeto para o GitHub

Rode:

```powershell
git push -u origin main
```

Depois disso, o projeto ja estara publicado no GitHub.

## 10. Como fazer commit de cada alteracao

Sempre que modificar algo no projeto, siga esta ordem.

### Passo 1. Ver o que mudou

```powershell
git status
```

Se quiser ver o conteudo da mudanca:

```powershell
git diff
```

### Passo 2. Adicionar apenas os arquivos daquela mudanca

Exemplo:

```powershell
git add src/App.vue
git add src/router/index.js
```

Ou em uma linha:

```powershell
git add src/App.vue src/router/index.js
```

### Passo 3. Criar o commit

Exemplo:

```powershell
git commit -m "refactor: remove views de perfil e detalhe"
```

### Passo 4. Enviar para o GitHub

```powershell
git push
```

## 11. Como organizar commits corretamente

O ideal e fazer um commit para cada assunto.

Exemplos:

- um commit para remover telas;
- um commit para ajustar rotas;
- um commit para mudar o layout;
- um commit para corrigir um erro.

Evite misturar varias coisas diferentes no mesmo commit.

## 12. Exemplos de mensagens de commit

```text
feat: adiciona login com Firebase
fix: corrige redirecionamento apos login
refactor: remove telas nao utilizadas
docs: atualiza instrucoes do projeto
```

## 13. Como compartilhar com o professor

Voce tem 3 opcoes.

### Opcao 1. Repositorio publico

Se o repositorio for publico, basta enviar o link para o professor.

Exemplo:

```text
https://github.com/seu-usuario/projeto-firebase-pinia
```

### Opcao 2. Repositorio privado

Se o repositorio for privado:

1. abra o repositorio no GitHub;
2. entre em `Settings`;
3. clique em `Collaborators`;
4. adicione o usuario do professor.

### Opcao 3. Enviar em ZIP

Se preferir, voce tambem pode mandar um `.zip` do projeto.

Nesse caso, envie:

- `src`;
- `package.json`;
- `package-lock.json`;
- `vite.config.js`;
- `index.html`;
- `README.md`.

Evite enviar:

- `node_modules`;
- `dist`.

## 14. Resumo rapido dos comandos principais

Primeiro envio:

```powershell
git init
git add .
git commit -m "feat: versao inicial do projeto"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
git push -u origin main
```

Proximos commits:

```powershell
git status
git add arquivo-ou-arquivos
git commit -m "mensagem do commit"
git push
```
