# API Lua — Banco de Dados (SQLite)

O Nexorix inclui SQLite 3 embutido com uma API simples e segura contra SQL injection.

## Abrir e Fechar

```lua
local db = nx_db_open("meu_banco.db")
-- O arquivo é criado em gm-nexorix/ se não existir

nx_db_close(db)
```

## Executar Queries (sem retorno)

```lua
-- CREATE, INSERT, UPDATE, DELETE
nx_db_exec(db, "CREATE TABLE IF NOT EXISTS jogadores (nome TEXT PRIMARY KEY, nivel INTEGER DEFAULT 1)")

-- Com parâmetros (previne SQL injection)
nx_db_exec(db, "INSERT INTO jogadores (nome, nivel) VALUES (?, ?)", nome, nivel)
nx_db_exec(db, "UPDATE jogadores SET nivel = ? WHERE nome = ?", novo_nivel, nome)
nx_db_exec(db, "DELETE FROM jogadores WHERE nome = ?", nome)
```

## Consultar (com retorno)

```lua
local rows = nx_db_query(db, "SELECT * FROM jogadores WHERE nome = ?", nome)

-- rows é uma tabela de linhas
-- Cada linha tem campos pelo nome da coluna
if #rows > 0 then
    local nivel = rows[1].nivel
    local nome  = rows[1].nome
end

-- Iterar todos os resultados
for _, row in ipairs(rows) do
    nx_print(row.nome .. " - nivel " .. row.nivel)
end
```

## Utilitários

```lua
-- ID do último INSERT
local id = nx_db_last_insert_id(db)

-- Linhas afetadas pelo último UPDATE/DELETE
local count = nx_db_changes(db)
```

## Statements Preparados (alta performance)

Para queries executadas muitas vezes (ex: em OnPlayerUpdate):

```lua
local stmt = nx_db_prepare(db, "SELECT nivel FROM jogadores WHERE nome = ?")

-- Executar
nx_db_bind(stmt, 1, nome)  -- bind parâmetro 1
local status = nx_db_step(stmt)  -- "row", "done" ou "error"

if status == "row" then
    local nivel = nx_db_column(stmt, 0)  -- coluna 0-indexed
end

nx_db_reset(stmt)    -- reutilizar com novos parâmetros
nx_db_finalize(stmt) -- liberar quando não precisar mais
```

## Exemplo Completo — Sistema de Contas

```lua
local db

local function init_db()
    db = nx_db_open("contas.db")
    nx_db_exec(db, [[
        CREATE TABLE IF NOT EXISTS contas (
            nome     TEXT PRIMARY KEY,
            senha    TEXT NOT NULL,
            dinheiro INTEGER DEFAULT 0,
            score    INTEGER DEFAULT 0,
            nivel    INTEGER DEFAULT 1
        )
    ]])
end

local function conta_existe(nome)
    local rows = nx_db_query(db, "SELECT nome FROM contas WHERE nome = ? COLLATE NOCASE", nome)
    return #rows > 0
end

local function criar_conta(nome, senha)
    nx_db_exec(db, "INSERT INTO contas (nome, senha) VALUES (?, ?)", nome, senha)
end

local function verificar_senha(nome, senha)
    local rows = nx_db_query(db, "SELECT senha FROM contas WHERE nome = ? COLLATE NOCASE", nome)
    return #rows > 0 and rows[1].senha == senha
end

local function carregar_conta(playerid, nome)
    local rows = nx_db_query(db, "SELECT dinheiro, score, nivel FROM contas WHERE nome = ? COLLATE NOCASE", nome)
    if #rows == 0 then return end
    NX.jogador[playerid].dinheiro = rows[1].dinheiro
    NX.jogador[playerid].score    = rows[1].score
    NX.jogador[playerid].nivel    = rows[1].nivel
end

local function salvar_conta(playerid)
    if not NX.logado(playerid) then return end
    local nome = nx_GetPlayerName(playerid)
    nx_db_exec(db,
        "UPDATE contas SET dinheiro = ?, score = ? WHERE nome = ? COLLATE NOCASE",
        nx_GetPlayerMoney(playerid),
        nx_GetPlayerScore(playerid),
        nome)
end

-- Inicializa ao carregar
init_db()
```

## Boas Práticas

- **Sempre use `?`** para parâmetros — nunca concatene strings SQL
- **Feche o banco** no `OnGameModeExit`
- **Use `COLLATE NOCASE`** para comparações de nome case-insensitive
- **Use WAL mode** para melhor performance (ativado automaticamente pelo Nexorix)
- **Não deixe conexões abertas** desnecessariamente em sistemas de alta carga
