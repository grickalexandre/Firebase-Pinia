# Roteiro de Aula (Vue + Firebase + Pinia)

Este roteiro segue a ideia da "casa":
- Alicerce = Firebase centralizado
- Fiacao = Pinia (estado global)
- Portas = Vue Router (protecao)
- Armario = Firestore (CRUD)

---

## Aula 1 — Alicerce (Configurar Firebase)

**Objetivo:** conectar o projeto ao Firebase em um unico lugar.

**Fala sugerida (professor):**
"Antes de pensar em telas, a gente precisa ligar a casa na tomada.  
Vamos criar um unico arquivo que conecta com o Firebase.  
Assim nao repetimos codigo e nao baguncamos o projeto."

**Passos com a turma:**
1. Abrir o console do Firebase e criar um app Web.
2. Copiar o `firebaseConfig`.
3. Colar no `src/firebase/config.js`.
4. Explicar que `auth` e `db` saem deste arquivo.

**Checagem rapida:**
- O arquivo existe?
- O `firebaseConfig` foi colado corretamente?

---

## Aula 2 — Fiacao (Pinia + estado global)

**Objetivo:** guardar o usuario logado para o app todo.

**Fala sugerida (professor):**
"Agora vamos fazer a fiacao.  
Quando o Firebase responde, a gente salva o usuario no Pinia.  
Assim qualquer tela consegue saber se a pessoa esta logada."

**Passos com a turma:**
1. Mostrar o `src/stores/authStore.js`.
2. Explicar `user` e `authIsReady`.
3. Mostrar o `src/main.js` com `onAuthStateChanged`.
4. Explicar por que nao montamos o app antes do Firebase responder.

**Checagem rapida:**
- `authStore.user` muda quando faz login?
- O app so monta depois do `onAuthStateChanged`?

---

## Aula 3 — Portas (Vue Router + guarda)

**Objetivo:** bloquear telas protegidas.

**Fala sugerida (professor):**
"Aqui entram as portas.  
Se a rota e protegida, so entra quem esta logado.  
O guarda fica na porta e barra quem nao tem login."

**Passos com a turma:**
1. Mostrar `src/router/index.js`.
2. Explicar `meta.requiresAuth`.
3. Mostrar o `beforeEach` funcionando.
4. Testar acessando `/dashboard` sem login.

**Checagem rapida:**
- Sem login, ele vai para `/login`?
- Com login, ele entra no `/dashboard`?

---

## Aula 4 — Armario (Firestore CRUD)

**Objetivo:** salvar e ler dados por usuario.

**Fala sugerida (professor):**
"O armario e onde guardamos as coisas.  
No Firestore, cada dado precisa ter o `userId`.  
Sem isso, todo mundo ve tudo — e isso e perigoso."

**Passos com a turma:**
1. Abrir `src/views/DashboardView.vue`.
2. Mostrar `addDoc` salvando dados.
3. Mostrar `onSnapshot` lendo em tempo real.
4. Explicar o filtro por `userId`.

**Checagem rapida:**
- O dado salva com `userId`?
- A lista atualiza sozinha quando salva?

---

## Encerramento (Resumo)

**Resumo em 1 frase:**
Configurar → Autenticar → Proteger → Persistir.

**Fala sugerida (professor):**
"Se voce entende esses quatro passos, consegue criar quase qualquer app real."

