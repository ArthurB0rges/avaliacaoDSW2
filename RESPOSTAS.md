# Respostas — Prova Prática Individual de DW2 — Versão C

Nome: Arthur Araujo Borges
RA:

## R1 (Item 10)

Status da página  /  : Status code 200 OK

Status da API  /api/oficinas  : Status code 401 UNAUTHORIZED

Explicação: Basicamente essa respostas acontecem por causa de um ser uma resposta de navegação, ou seja, o único retorno dele é um html, mesmo ele fazendo a verificação de usuário e ele não estando logado, não há código 400 por ser uma verificação de navegação. Agora o erro 401 UNAUTHORIZED de "api/oficinas" retorna uma resposta de HTTP diferente por ser uma Api Rest.

## R2 (Item 11)

Status observado: Status code 405 METHOD NOT ALLOWED (isso dentro de inspecionar código na aba Network)

Explicação: Isso ocorre porque foi enviado um método não aceito pelo endpoint da API, o método aceito é apenas "GET" e foi enviado um "PUT".
