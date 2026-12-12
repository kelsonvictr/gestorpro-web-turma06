# GestorPRO Web · Turma 06

Front do GestorPRO em React (Vite), feito para a aula de deploy do curso Fullstack da Programa AI (Cap 15).
É o **plano B** da aula: use se o front que o seu agente criou não ficou funcionando.

Ele conversa com a [API do GestorPRO](https://github.com/kelsonvictr/gestorpro-api-turma06): login com JWT, produtos e fornecedores.

## Como rodar no seu computador

```bash
git clone https://github.com/kelsonvictr/gestorpro-web-turma06.git gestorpro-web
```

```bash
cd gestorpro-web && npm install && npm run dev
```

Com a API no ar em `http://localhost:8080`, abra o endereço que o terminal mostrar.
Toda chamada começa com `/api`; o `vite.config.js` repassa para a porta 8080.

## Como publicar na Vercel

No arquivo `vercel.json`, troque `IP_DO_SERVIDOR` pelo IP do seu servidor na AWS. Suba o projeto num
repositório seu e importe na Vercel. A Vercel repassa `/api/...` para `http://SEU_IP:8080/...`.
