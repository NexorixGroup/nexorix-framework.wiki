# Sistema de Hooks

O sistema de hooks do Nexorix permite que **múltiplos sistemas** escutem o mesmo callback sem conflito.

## Como funciona

Sem hooks, se dois arquivos definem `OnPlayerConnect`, o segundo sobrescreve o primeiro. Com o sistema de hooks:

```
OnPlayerConnect disparado
    → Hook 1 (priority=2, sistema auth)    → roda
    → Hook 2 (priority=3, sistema veiculo) → roda  
    → Hook 3 (priority=5, main.lua)        → roda por último
```

## Registrar um hook

```lua
NX.Hook("OnPlayerConnect", function(playerid)
    nx_print("Jogador conectou: " .. nx_GetPlayerName(playerid))
end)
```

Com prioridade:
```lua
NX.Hook("OnPlayerConnect", fn, NX.HOOK_PRIORITY.HIGH)
```

## Prioridades

| Constante | Valor | Quando usar |
|---|---|---|
| `NX.HOOK_PRIORITY.HIGHEST` | 1 | Anti-cheat, segurança crítica |
| `NX.HOOK_PRIORITY.HIGH` | 2 | Auth, login, validações |
| `NX.HOOK_PRIORITY.NORMAL` | 3 | Sistemas comuns (padrão) |
| `NX.HOOK_PRIORITY.LOW` | 4 | Logs, Discord, estatísticas |
| `NX.HOOK_PRIORITY.LOWEST` | 5 | Fallback, main.lua |

## Retorno dos hooks

| Retorno | Efeito |
|---|---|
| `nil` / nada | Continua para o próximo hook |
| `true` | Para a cadeia (comando tratado) — só em `OnPlayerCommand` |
| `false` | Para a cadeia imediatamente (bloqueia) |

### Exemplo — OnPlayerCommand

```lua
NX.Hook("OnPlayerCommand", function(playerid, cmdtext)
    if cmdtext == "/ping" then
        local ping = nx_GetPlayerPing(playerid)
        nx_SendClientMessage(playerid, NX.COR.AMARELO, "Ping: " .. ping .. "ms")
        return true  -- para a cadeia, comando tratado
    end
    -- retornar nil = não tratou, passa para o próximo hook
end, NX.HOOK_PRIORITY.NORMAL)
```

### Exemplo — OnPlayerText (bloquear)

```lua
NX.Hook("OnPlayerText", function(playerid, text)
    if not NX.logado(playerid) then
        return false  -- bloqueia a mensagem
    end
    -- nil = permite
end, NX.HOOK_PRIORITY.HIGH)
```

## Remover um hook

```lua
local id = NX.Hook("OnPlayerSpawn", fn)
-- ... mais tarde:
NX.UnHook(id)
```

## Debug

```lua
nx_print(NX.HookList("OnPlayerConnect"))
-- [NX.Hook] OnPlayerConnect (3 hooks):
--   [1] id=1 priority=2
--   [2] id=3 priority=3
--   [3] id=2 priority=5
```

## Callbacks disponíveis

Todos os callbacks que suportam hooks:

```
OnGameModeInit    OnGameModeExit
OnPlayerConnect   OnPlayerDisconnect
OnPlayerSpawn     OnPlayerDeath
OnDialogResponse  OnTick
OnPlayerText      OnPlayerCommand   OnPlayerUpdate
```

## Namespace NX

O framework expõe a tabela global `NX` com utilitários:

```lua
NX.jogador[playerid]        -- dados do jogador
NX.logado(playerid)         -- bool: está logado?
NX.is_admin(playerid, nivel)-- bool: é admin nível X?
NX.msg(pid, cor, texto)     -- atalho para SendClientMessage
NX.msg_all(cor, texto)      -- atalho para SendClientMessageToAll

NX.COR.VERDE    NX.COR.VERMELHO  NX.COR.AMARELO
NX.COR.AZUL     NX.COR.CINZA     NX.COR.LARANJA
NX.COR.BRANCO   NX.COR.ADMIN     NX.COR.MOD

NX.PLAYER_STATE.ONFOOT   NX.PLAYER_STATE.DRIVER
NX.WEAPON.AK47           NX.WEAPON.SNIPER
NX.KEY.FIRE              NX.KEY.SPRINT
```
