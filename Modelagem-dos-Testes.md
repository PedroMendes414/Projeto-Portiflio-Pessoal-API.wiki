
### Checklists de Teste - US 001 (Login de Usuário)
| ID | Usuario | Senha | Perfil | Resultado esperado | Status | Token |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Válida | Admin | Login bem-sucedido | 200 | Gerado |
| 2 | Válido | Válida | Normal | Login bem-sucedido | 200 | Gerado |
| 3 | Válido | Vazia | Admin | Credenciais inválidas | 401 | Não gerado |
| 4 | Válido | Vazia | Normal | Credenciais inválidas | 401 | Não gerado |
| 5 | Vazio | Válida | Admin | Credenciais inválidas | 401 | Não gerado |
| 6 | Vazio | Válida | Normal | Credenciais inválidas | 401 | Não gerado |
| 7 | Vazio | Vazia | Admin | Credenciais inválidas | 401 | Não gerado |
| 8 | Vazio | Vazia | Normal | Credenciais inválidas | 401 | Não gerado |

***

### Checklists de Teste - US 002 Registro (Criação) de Artigo
| ID | Token | Titulo | Descrição | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|
| 1 | Inserido | Preenchido | Preenchido | Artigo criado | 201 |
| 2 | Inserido | Preenchido | Vazio | Título e conteúdo são obrigatórios | 400 |
| 3 | Inserido | Vazio | Preenchido | Título e conteúdo são obrigatórios | 400 |
| 4 | Inserido | Vazio | Vazio | Título e conteúdo são obrigatórios | 400 |
| 5 | Inválido | Preenchido | Preenchido | Token Inválido | 403 |
| 6 | Inválido | Preenchido | Vazio | Token Inválido | 403 |
| 7 | Vazio | Preenchido | Preenchido | Token não fornecido | 401 |
| 8| Vazio | Preenchido | Vazio | Token não fornecido | 401 |
| 9| Vazio | Vazio | Preenchido | Token não fornecido | 401 |

***
### Checklists de Teste - US 003 Remoção de Artigo (Regras de Permissão)
| C ID | Token | Perfil | Contexto | Artigo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Admin | Próprio usuário | Existente | Artigo removido | 204 |
| 2 | Válido | Admin | Próprio usuário | Inexistente | Artigo não encontrado | 404 |
| 3 | Válido | Admin | Usuário diferente | Existente | Artigo removido | 204 |
| 4 | Válido | Normal | Próprio usuário | Existente | Sem permissão para remover este artigo ou token inválido | 403 |
| 5 | Inválido | Admin | Próprio usuário | Existente | Sem permissão para remover este artigo ou token inválido | 403 |
| 6 | Vazio | Admin | Próprio usuário | Existente | Token não fornecido | 401 |

***
### Checklists de Teste - US 004.1 Busca de artigos por Texto
| ID | Token | Campo de texto | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Artigo existente | Artigos encontrados | 200 |
| 2 | Válido | Artigo inexistente | Artigos não encontrados | 400 |
| 3 | Inválido | Artigo existente | Token inválido | 403 |
| 4 | Inválido | Artigo inexistente | Token inválido | 403 |
| 5 | Vazio | Artigo existente | Token não fornecido | 401 |
| 6 | Vazio | Artigo inexistente | Token não fornecido | 401 |

### Checklists de Teste - US 004.2 Listagem de artigos
| ID | Token | Tela inicial | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Existem artigos cadastrados | Lista de artigos | 200 |
| 2 | Válido | Nenhum artigo cadastrado | Lista vazia | 200 |
| 3 | Inválido | Existem artigos cadastrados | Token inválido | 403 |
| 4 | Inválido | Nenhum artigo cadastrado | Token inválido | 403 |
| 5 | Vazio | Existem artigos cadastrados | Token não fornecido | 401 |
| 6 | Vazio | Nenhum artigo cadastrado | Token não fornecido | 401 |

***

### Checklists de Teste - US 005 Registro de Novo Usuário (Normal e Admin)
| ID | Usuario | Senha | Tipo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|:---|
| 1 | Válido | Válida | Admin | Usuario criado | 200 |
| 2 | Válido | Válida | Normal | Usuario criado | 200 |
| 3 | Válido | Vazia | Admin | Usuario não cadastrado | 400 |
| 5 | Válido | Inválida | Admin | Usuario não cadastrado | 400 |
| 7 | Vazio | Válida | Admin | Usuario não cadastrado | 400 |
| 13 | Já cadastrado | Válida | Admin | Usuario já cadastrado | 400 |

***
### Checklists de Teste - U5 006 Detalhe de Artigo por ID 
| Caso de Teste ID | Token | Artigo | Resultado esperado | Status |
|:---|:---|:---|:---|:---|
| 1 | Válido | Cadastrado | Artigo encontrado | 201 |
| 2 | Válido | Não cadastrado | Artigo não encontrado | 404 |
| 3 | Inválido | Cadastrado | Token Inválido | 403 |
| 4 | Inválido | Não cadastrado | Token Inválido | 403 |
| 5 | Vazio | Cadastrado | Token Vazio | 401 |
| 6 | Vazio | Não cadastrado | Token Vazio | 401 |

