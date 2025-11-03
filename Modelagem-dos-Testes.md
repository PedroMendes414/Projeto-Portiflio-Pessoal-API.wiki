### Checklist de Teste - US 001 (Login de Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 001.1 | Login com sucesso (Admin) | Login com sucesso | API |
| 001.2 | Login com sucesso (Normal) | Login com sucesso | API |
| 001.3 | Login com senha não inserida (Admin) | Login sem sucesso (Senha obrigatória) | API |
| 001.4 | Login com senha não inserida (Normal) | Login sem sucesso (Senha obrigatória) | API |
| 001.5 | Login com senha vazia (Admin) | Login sem sucesso (Senha obrigatória) | API |
| 001.6 | Login com senha vazia (Normal) | Login sem sucesso (Senha obrigatória) | API |

***

### Checklist de Teste - US 002 (Registro de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 002.1 | Criar artigo com título e descrição preenchidos | Artigo salvo (Sucesso) | API |
| 002.2 | Criar artigo com descrição vazia | Artigo salvo (Erro- A descrição é obrigatória) | API |
| 002.3 | Criar artigo com título vazio | Artigo não salvo (Erro - Título é obrigatório) | API |
| 002.4 | Criar artigo com título e descrição vazios | Artigo não salvo (Erro - Título é obrigatório) | API |

***

### Checklist de Teste - US 003 (Remoção de Artigo)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 003.1 | Usuário Admin remove o próprio artigo | Artigo removido com sucesso | API |
| 003.2 | Usuário Admin remove artigo de outro usuário | Artigo removido com sucesso | API |
| 003.3 | Usuário Normal remove o próprio artigo | Artigo removido com sucesso | API |
| 003.4 | Usuário Normal tenta remover artigo de outro usuário | Permissão não concedida (Erro) | API |

***

### Checklist de Teste - US 004.1 (Busca de artigos por Texto)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.1 | Buscar por um termo de artigo existente | Artigo encontrado com sucesso | API |
| 004.2 | Buscar por um termo de artigo inexistente | Nenhum resultado encontrado | API |

### Checklist de Teste - US 004.2 (Listagem de artigos)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 004.3 | Listar artigos (quando existem artigos cadastrados) | Retorna os artigos cadastrados | API |
| 004.4 | Listar artigos (quando não existem artigos cadastrados) | Nenhum resultado encontrado (Lista vazia) | API |

***

### Checklist de Teste - US 005 (Registro de Novo Usuário)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 005.1 | Registrar usuário Admin (dados válidos) | Usuário cadastrado com sucesso | API |
| 005.2 | Registrar usuário Normal (dados válidos) | Usuário cadastrado com sucesso | API |
| 005.3 | Registrar usuário Admin (senha vazia) | Usuario não cadastrado (Senha obrigatória) | API |
| 005.4 | Registrar usuário Normal (senha vazia) | Usuario não cadastrado (Senha obrigatória) | API |
| 005.5 | Registrar usuário Admin (senha inválida) | Usuario não cadastrado (Senha não cumpre requisitos) | API |
| 005.6 | Registrar usuário Normal (senha inválida) | Usuario não cadastrado (Senha não cumpre requisitos) | API |
| 005.7 | Registrar usuário Admin (usuário vazio) | Usuario não cadastrado (Email obrigatório) | API |
| 005.8 | Registrar usuário Admin (usuário e senha vazios) | Usuario não cadastrado (Campos obrigatórios) | API |
| 005.9 | Registrar usuário Normal (usuário e senha vazios) | Usuario não cadastrado (Campos obrigatórios) | API |
| 005.10 | Registrar usuário Admin (usuário vazio, senha inválida) | Usuario não cadastrado (Email obrigatório) | API |
| 005.11 | Registrar usuário Normal (usuário vazio, senha inválida) | Usuario não cadastrado (Email obrigatório) | API |
| 005.12 | Registrar usuário Admin (usuário já existente) | Usuario não cadastrado (Usuario já em uso) | API |

***

### Checklist de Teste - US 006 (Visualizar Detalhes do Artigo por ID)
| ID | Descrição | Resultado Esperado | Camada |
|:---|:---|:---|:---|
| 006.1 | Buscar artigo por ID (ID existente e token válido) | Retorna Status 200 OK e os dados do artigo | API |
| 006.2 | Buscar artigo por ID (ID inexistente) | Retorna Status 404 Not Found | API |
| 006.3 | Buscar artigo por ID (Sem token de autenticação) | Retorna Status 401 Unauthorized | API |