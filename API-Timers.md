# API Lua — Timers

## Criar Timer

```lua
-- Timer de uma vez (após 5 segundos)
local id = nx_SetTimer(function()
    nx_print("Executou uma vez!")
end, 5000, false)

-- Timer repetitivo (a cada 1 segundo)
local id = nx_SetTimer(function()
    nx_print("Executou de novo!")
end, 1000, true)

-- Também aceita nome de função global
nx_SetTimer("MinhaFuncao", 3000, false)
function MinhaFuncao()
    nx_print("Chamado pelo nome!")
end
```

## Cancelar Timer

```lua
nx_KillTimer(id)
```

## Exemplos Práticos

### Delay antes de spawnar

```lua
NX.Hook("OnDialogResponse", function(playerid, dialogid, response, listitem, inputtext)
    if dialogid == DLG_LOGIN and response == 1 then
        -- Login bem-sucedido
        NX.jogador[playerid].logado = true
        -- Spawna após 100ms (evita problemas de timing)
        nx_SetTimer(function()
            nx_SpawnPlayer(playerid)
        end, 100, false)
    end
end)
```

### Salvar dados periodicamente

```lua
-- Salva todos os jogadores a cada 5 minutos
nx_SetTimer(function()
    for pid = 0, nx_GetMaxPlayers() - 1 do
        if nx_IsPlayerConnected(pid) and NX.logado(pid) then
            salvar_conta(pid)
        end
    end
    nx_print("[Auto-Save] Dados salvos.")
end, 300000, true)  -- 300000ms = 5 minutos
```

### Mensagem temporária

```lua
NX.Hook("OnPlayerConnect", function(playerid)
    nx_SetTimer(function()
        if nx_IsPlayerConnected(playerid) then
            nx_SendClientMessage(playerid, NX.COR.AMARELO,
                "Bem-vindo! Use /ajuda para ver os comandos.")
        end
    end, 3000, false)  -- 3 segundos após conectar
end)
```

### Countdown

```lua
local function countdown(playerid, segundos)
    if segundos <= 0 then
        nx_GameTextForPlayer(playerid, "~g~GO!", 1000, 3)
        return
    end
    nx_GameTextForPlayer(playerid, "~r~" .. segundos, 1000, 3)
    nx_SetTimer(function()
        countdown(playerid, segundos - 1)
    end, 1000, false)
end

-- Uso:
countdown(playerid, 3)  -- 3, 2, 1, GO!
```

## OnTick

Para lógica que precisa rodar todo frame (use com cuidado — muito pesado):

```lua
NX.Hook("OnTick", function(elapsed)
    -- elapsed: microsegundos desde o último tick
    -- Evite operações pesadas aqui
end, NX.HOOK_PRIORITY.LOWEST)
```

> **Dica:** Prefira timers com intervalo em vez de `OnTick` para a maioria dos casos.
