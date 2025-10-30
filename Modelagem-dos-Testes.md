# Modelagem dos testes

### Checklists de Teste - US 001 (Login de Usuário)
| ID | Input (Usuário) | Input (Senha) | Input (Perfil) | Resultado Esperado |
|:---|:---|:---|:---|:---|
| 1 | Usuário Válido | Senha Válida | admin | Login com sucesso |
| 2 | Usuário Válido | Senha Válida | normal | Login com sucesso |
| 3 | Usuário Válido | Senha não inserida | admin | Login sem sucesso (Senha obrigatória) |
| 4 | Usuário Válido | Senha não inserida | normal | Login sem sucesso (Senha obrigatória) |
| 5 | Usuário Válido | Senha vazia | admin | Login sem sucesso (Senha obrigatória) |
| 6 | Usuário Válido | Senha vazia | normal | Login sem sucesso (Senha obrigatória) |

***

### Checklists de Teste - US 002 Registro (Criação) de Artigo
| ID | Input (Título) | Input (Descrição) | Resultado Esperado |
|:---|:---|:---|:---|
| 1 | Preenchido | Preenchida | Artigo salvo (Sucesso) |
| 2 | Preenchido | Vazio | Artigo salvo (Erro- A descrição é obrigatória) |
| 3 | Vazio | Preenchida | Artigo não salvo (Erro - Título é obrigatório) |
| 4 | Vazio | Vazio | Artigo não salvo (Erro - Título é obrigatório) |

***
### Checklists de Teste - US 003 Remoção de Artigo (Regras de Permissão)
| ID | Perfil (Usuário Logado) | Contexto (Dono do Artigo) | Resultado Esperado |
|:---|:---|:---|:---|
| 1 | Admin | Próprio usuário | Artigo removido com sucesso |
| 2 | Admin | Usuário diferente | Artigo removido com sucesso |
| 3 | Normal | Próprio usuário | Artigo removido com sucesso |
| 4 | Normal | Usuário diferente | Permissão não concedida (Erro) |

***
### Checklists de Teste - US 004.1 Busca de artigos por Texto
| ID | Ação (Campo de Texto) | Resultado Esperado |
|:---|:---|:---|
| 1 | Pesquisar artigo existente | Artigo encontrado com sucesso |
| 2 | Pesquisar artigo inexistente | Nenhum resultado encontrado |

### Checklists de Teste - US 004.2 Listagem de artigos
| ID | Contexto (Tela Inicial) | Resultado Esperado |
|:---|:---|:---|
| 1 | Existem artigos cadastrados | Retorna os artigos cadastrados |
| 2 | Nenhum artigo cadastrado | Nenhum resultado encontrado (Lista vazia) |

***

### Checklists de Teste - US 005 Registro de Novo Usuário (Normal e Admin)
### Casos de Teste - US 005 (Cadastro de Usuário)

| ID | Input (Usuário/Email) | Input (Senha) | Input (Tipo) | Resultado Esperado |
|:---|:---|:---|:---|:---|
| 1 | Válido (Novo) | Válida | Admin | Usuário cadastrado com sucesso |
| 2 | Válido (Novo) | Válida | Normal | Usuário cadastrado com sucesso |
| 3 | Válido (Novo) | Vazia | Admin | Usuario não cadastrado (Senha obrigatória) |
| 4 | Válido (Novo) | Vazia | Normal | Usuario não cadastrado (Senha obrigatória) |
| 5 | Válido (Novo) | Inválida (Ex: < 6 chars) | Admin | Usuario não cadastrado (Senha não cumpre requisitos) |
| 6 | Válido (Novo) | Inválida (Ex: < 6 chars) | Normal | Usuario não cadastrado (Senha não cumpre requisitos) |
| 7 | Vazio | Válida | Admin | Usuario não cadastrado (Email obrigatório) |
| 9 | Vazio | Vazia | Admin | Usuario não cadastrado (Campos obrigatórios) |
| 10 | Vazio | Vazia | Normal | Usuario não cadastrado (Campos obrigatórios) |
| 11 | Vazio | Inválida | Admin | Usuario não cadastrado (Email obrigatório) |
| 12 | Vazio | Inválida | Normal | Usuario não cadastrado (Email obrigatório) |
| 13 | Já cadastrado (usuario existe) | Válida | Admin | Usuario não cadastrado (Usuario já em uso) |

