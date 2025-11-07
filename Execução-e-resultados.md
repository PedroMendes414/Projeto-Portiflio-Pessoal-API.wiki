# Login de usuário - US 001
1. Login com sucesso (Admin) ✅
2. Login com sucesso (Normal) ✅
3. Login com senha não inserida(Admin) ✅
4. Login com senha não inserida(Normal) ✅
5. Login com senha vazia (Admin) ✅
6. Login com senha vazia (Normal) ✅

 Casos: 6 
 Sucesso: 6 ✅
 Falha: 0 ❌
 Status: Aprovado 

***
# Cadastro de Artigo - US 002
### Pré Condições: Autenticação com token 

1. Criar artigo com título e descrição preenchidos ✅
2. Criar artigo com descrição vazia ✅
3. Criar artigo com título vazio ✅
4. Criar artigo com título e descrição vazios ✅

Casos: 4 
Sucesso: 4 ✅
Falha: 0 ❌
Status: Aprovado 

***
# Remoção de Artigos - US 003
### Pré Condições: Autenticação com token 

1. Usuário Admin remove o próprio artigo ✅
2. Usuário Admin remove artigo de outro usuário ✅
3. Usuário Normal remove o próprio artigo ✅
4. Usuário Normal tenta remover artigo de outro usuário ✅

Casos: 4 
Sucesso: 4 ✅
Falha: 0 ❌
Status: Aprovado 

***
# Busca de Artigos por Texto - US 004.1
### Pré Condições: Autenticação com token

1. Buscar por um termo de artigo existente ✅
2. Buscar por um termo de artigo inexistente ✅

Casos: 2 
Sucesso: 2 ✅
Falha: 0 ❌
Status: Aprovado 

# Listagem de Artigos - US 004.2
### Pré Condições: Autenticação com token
3. Listar artigos (quando existem artigos cadastrados) ✅
4. Listar artigos (quando não existem artigos cadastrados)✅

Casos: 2 
Sucesso: 2 ✅
Falha: 0 ❌
Status: Aprovado 

***
# Cadastro de Usuário - US 005

1. Registrar usuário Admin (dados válidos) ✅
2. Registrar usuário Normal (dados válidos) ✅
3. Registrar usuário Admin (senha vazia) ❌
4. Registrar usuário Normal (senha vazia) ❌
5. Registrar usuário Admin (senha inválida) ❌
6. Registrar usuário Normal (senha inválida) ❌
7. Registrar usuário Admin (usuário vazio)  ❌
8. Registrar usuário Admin (usuário e senha vazios) ❌
9. Registrar usuário Normal (usuário e senha vazios) ❌
10. Registrar usuário Admin (usuário vazio, senha inválida) ❌
11. Registrar usuário Normal (usuário vazio, senha inválida) ❌
12. Registrar usuário Admin (usuário já existente) ❌

Casos: 12 
Sucesso: 2 ✅
Falha: 10 ❌
Status: Reprovado, bugs serão reportados em 'Issues'

***
# Visualizar Detalhes do Artigo por ID - US 006
### Pré-Condições: Autenticação

1. Buscar artigo por ID (ID existente e token válido) ❌
2. Buscar artigo por ID (ID inexistente) ✅
3. Buscar artigo por ID (Sem token de autenticação) ❌

Casos: 3 
Sucesso: 1 ✅
Falha: 2 ❌
Status: Reprovado, o endpoint está sem a autenticação com token


# Collection do postman:
[Artigos QA.postman_collection.json](https://github.com/user-attachments/files/23423797/Artigos.QA.postman_collection.json)

