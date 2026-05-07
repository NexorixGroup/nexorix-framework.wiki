# API Lua — Mundo

## 3D Text Labels

```lua
-- Cria label global
local id = nx_Create3DTextLabel(
    "texto",    -- conteúdo
    0xFFFFFFFF, -- cor RGBA
    x, y, z,    -- posição
    40.0,       -- draw distance
    0,          -- virtual world (0 = todos)
    false       -- test LOS
)

nx_Delete3DTextLabel(id)
nx_Update3DTextLabelText(id, 0xFF4444FF, "novo texto")
```

## TextDraws (HUD)

```lua
-- Criar
local td = nx_TextDrawCreate(x, y, "texto")

-- Configurar
nx_TextDrawLetterSize(td, 0.3, 1.5)
nx_TextDrawTextSize(td, 200.0, 10.0)
nx_TextDrawAlignment(td, 2)          -- 1=esq, 2=centro, 3=dir
nx_TextDrawColor(td, 0xFFFFFFFF)
nx_TextDrawBoxColor(td, 0x00000080)
nx_TextDrawUseBox(td, true)
nx_TextDrawFont(td, 1)               -- 0-3=fontes, 4=sprite, 5=preview
nx_TextDrawSetShadow(td, 1)
nx_TextDrawSetOutline(td, 1)
nx_TextDrawSetProportional(td, true)
nx_TextDrawSetSelectable(td, false)
nx_TextDrawSetString(td, "novo texto")

-- Mostrar/esconder
nx_TextDrawShowForPlayer(playerid, td)
nx_TextDrawHideForPlayer(playerid, td)
nx_TextDrawShowForAll(td)
nx_TextDrawHideForAll(td)

-- Destruir
nx_TextDrawDestroy(td)
```

### Cores em TextDraw

Use `~r~`, `~g~`, `~b~`, `~w~`, `~y~` para colorir texto:

```lua
nx_TextDrawSetString(td, "~r~Vermelho ~g~Verde ~w~Branco")
```

## Objetos

```lua
-- Criar
local obj = nx_CreateObject(
    model,          -- ID do modelo
    x, y, z,        -- posição
    rx, ry, rz,     -- rotação (opcional, padrão 0)
    drawdist        -- draw distance (0 = padrão)
)

nx_DestroyObject(obj)

-- Posição e rotação
nx_SetObjectPos(obj, x, y, z)
nx_GetObjectPos(obj)             -- retorna x, y, z
nx_SetObjectRot(obj, rx, ry, rz)

-- Mover
nx_MoveObject(obj, x, y, z, speed, rx, ry, rz)
nx_StopObject(obj)
```

## Pickups

```lua
-- Tipos comuns: 1=arma, 2=permanente, 3=destruído ao pegar
local pk = nx_CreatePickup(
    model,      -- ID do modelo (ex: 1242=coração, 1210=armadura)
    type,       -- tipo
    x, y, z,    -- posição
    vworld      -- virtual world (0 = todos)
)

nx_DestroyPickup(pk)
```

### Modelos de Pickup comuns

| Modelo | Item |
|---|---|
| 1242 | Coração (vida) |
| 1210 | Armadura |
| 1212 | Dinheiro |
| 1239 | Estrela (wanted) |
| 1274 | Arma genérica |

## Checkpoints

```lua
-- Checkpoint normal (cilindro vermelho)
nx_SetPlayerCheckpoint(playerid, x, y, z, radius)
nx_DisablePlayerCheckpoint(playerid)
nx_IsPlayerInCheckpoint(playerid)    -- bool
```

## GangZones

```lua
-- Criar zona
local gz = nx_GangZoneCreate(minx, miny, maxx, maxy)
nx_GangZoneDestroy(gz)

-- Mostrar/esconder por jogador
nx_GangZoneShowForPlayer(playerid, gz, 0xFF000080)  -- cor RGBA
nx_GangZoneHideForPlayer(playerid, gz)

-- Flash (piscar)
nx_GangZoneFlashForPlayer(playerid, gz, 0xFFFF0080)
nx_GangZoneStopFlashForPlayer(playerid, gz)

-- Para todos
nx_GangZoneShowForAll(gz, 0xFF000080)
nx_GangZoneHideForAll(gz)
```

## Servidor

```lua
nx_SetGameModeText("Nome do Mode")
nx_SetWeather(weatherid)         -- 0-45
nx_SetWorldTime(hour)            -- 0-23 (para todos)
nx_SetGravity(0.008)             -- padrão Nexorix
nx_GetMaxPlayers()               -- int
nx_GetTickCount()                -- int ms desde início
nx_print("mensagem no console")
nx_GameModeExit()                -- encerra o servidor
```

## Exemplo — Sistema de Checkpoint de Missão

```lua
local missao_ativa = {}

NX.Hook("OnPlayerConnect", function(playerid)
    missao_ativa[playerid] = false
end)

NX.Hook("OnPlayerCommand", function(playerid, cmdtext)
    if cmdtext == "/missao" then
        nx_SetPlayerCheckpoint(playerid, 1958.3, 1343.1, 15.3, 5.0)
        missao_ativa[playerid] = true
        nx_SendClientMessage(playerid, NX.COR.AMARELO, "Va ate o checkpoint!")
        return true
    end
end)

NX.Hook("OnPlayerUpdate", function(playerid)
    if missao_ativa[playerid] and nx_IsPlayerInCheckpoint(playerid) then
        missao_ativa[playerid] = false
        nx_DisablePlayerCheckpoint(playerid)
        nx_GivePlayerMoney(playerid, 5000)
        nx_SendClientMessage(playerid, NX.COR.VERDE, "[+] Missao concluida! +$5000")
    end
    return true
end)
```
