# Projeto Python Step

API simples de cadastro de usuarios desenvolvida com FastAPI e SQLite.

## Visao Geral

Este projeto foi criado para praticar fundamentos de backend com Python:

- criacao de API REST com FastAPI
- persistencia de dados com SQLite
- organizacao basica de projeto por modulos

Atualmente, a API permite operacoes de usuarios e produtos.

## Estrutura do Projeto

```text
projeto-python-step/
	projeto_api/
		app/
			database/
				db.py
		main.py
		database.db
```

## Tecnologias

- Python
- FastAPI
- SQLite
- Uvicorn

## Requisitos

- Python 3.10+ (recomendado)
- pip

## Como Executar

1. Entre na pasta do projeto:

```bash
cd projeto_api
```

2. (Opcional, recomendado) Ative seu ambiente virtual.

3. Instale as dependencias:

```bash
pip install fastapi uvicorn
```

4. Inicie a API:

```bash
uvicorn main:app --reload
```

5. Acesse no navegador:

- API: http://127.0.0.1:8000
- Documentacao interativa (Swagger): http://127.0.0.1:8000/docs

## Endpoints Disponiveis

### GET /

Retorna mensagem de status da API.

Resposta esperada:

```json
{"msg": "API rodando"}
```

### GET /usuarios

Lista todos os usuarios cadastrados no banco.

### POST /usuarios

Cria um novo usuario.

Parametros (query):

- nome: string
- idade: int

Exemplo de requisicao:

```text
POST /usuarios?nome=Maria&idade=25
```

Resposta esperada:

```json
{"msg": "Usuario criado"}
```

### GET /usuarios/{id}

Retorna um usuario especifico pelo id.

### PUT /usuarios

Atualiza nome e idade de um usuario existente.

Parametros (query):

- id: int
- nome: string
- idade: int

### DELETE /usuarios

Remove um usuario pelo id.

Parametros (query):

- id: int

### POST /produtos

Cria um novo produto.

Parametros (query):

- nome: string
- categoria: string
- preco: float

### GET /produtos/id/{id}

Busca um produto especifico pelo id.

### GET /produtos/{categoria}

Lista produtos de uma categoria especifica.

### GET /produtos/preco/{preco_min}/{preco_max}

Lista produtos com preco no intervalo informado.

## Banco de Dados

O arquivo `database.db` e criado automaticamente na primeira execucao.

A tabela criada e:

- usuarios (id, nome, idade)
- produtos (id, nome, categoria, preco)

## Proximos Passos Sugeridos

- Validar dados com Pydantic (body JSON no POST)
- Tratar erros com mensagens mais claras
- Separar rotas, schemas e servicos em modulos
- Adicionar testes automatizados

## Autor

Projeto academico para estudo de Python Backend.