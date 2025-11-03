# Relatório de Sessão
Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

| Data e Hora do Início | Nome do Testador | Módulo |
|:---|:---|:---|
|02 de novembro de 2025 20:06 | Pedro Oliverio | Registro de Usuários|

**Test Charter:** Explore o registro de usuários
Com a Heuristica VADER focada na letra V(Verbs)
Para descobrir se o método post está devidamente implementado na API

**Tamanho da Sessão:** 20 minutos

## Notas:

1. Quando envio uma string vazia para username, senha e role, a api não valida corretamente que os campos não estão preenchidos
2. É possivel cadastrar usuário com campos vázios
3. Quando apaga o campo 'username' do body da requisição e envio, ele não valida a falta do campo

## Defeitos
1. É possível cadastrar usuários enviando strings vazias nos campos do body
2. Mesmo apagando o campo 'username' do body da requisição a api não valida corretamente a falta dele

## Perguntas