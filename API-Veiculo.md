# API Lua — Veículo

## Criar e Destruir

```lua
-- Retorna vehicleid ou -1 em falha
local vid = nx_CreateVehicle(
    model,    -- 400-611
    x, y, z,  -- posição
    angle,    -- rotação Z
    color1,   -- -1 = aleatório
    color2,   -- -1 = aleatório
    respawn   -- segundos para respawn (-1 = nunca)
)

nx_DestroyVehicle(vehicleid)
```

## Posição e Rotação

```lua
nx_SetVehiclePos(vehicleid, x, y, z)
nx_GetVehiclePos(vehicleid)          -- retorna x, y, z

nx_SetVehicleZAngle(vehicleid, angle)
nx_GetVehicleZAngle(vehicleid)       -- float
```

## Saúde e Reparos

```lua
nx_SetVehicleHealth(vehicleid, hp)   -- 0.0 a 1000.0
nx_GetVehicleHealth(vehicleid)       -- float
nx_RepairVehicle(vehicleid)          -- restaura HP e remove danos visuais
```

## Velocidade

```lua
nx_SetVehicleVelocity(vehicleid, x, y, z)
nx_GetVehicleVelocity(vehicleid)     -- retorna x, y, z
```

## Aparência

```lua
nx_ChangeVehicleColor(vehicleid, color1, color2)
nx_SetVehicleNumberPlate(vehicleid, "ABC-1234")
```

## Jogador no Veículo

```lua
nx_PutPlayerInVehicle(playerid, vehicleid, seat)
-- seat: 0=motorista, 1=passageiro frente, 2=trás esq, 3=trás dir

nx_GetPlayerVehicleID(playerid)      -- -1 se não estiver em veículo
nx_IsPlayerInVehicle(playerid)       -- bool
nx_IsPlayerInAnyVehicle(playerid)    -- bool
```

## Modelos de Veículo (referência)

| ID | Veículo | ID | Veículo |
|---|---|---|---|
| 400 | Landstalker | 411 | Infernus |
| 404 | Bobcat | 415 | Cheetah |
| 405 | Mr Whoopee | 421 | Washington |
| 406 | BF Injection | 422 | Buccaneer |
| 407 | Hunter | 429 | Banshee |
| 408 | Patriot | 434 | Hotknife |
| 409 | Quad | 451 | Turismo |
| 410 | Coastguard | 468 | Sanchez |

> Lista completa: [SA-MP Vehicle IDs](https://sampwiki.blast.hk/wiki/Vehicles:All)

## Exemplo — Sistema de Veículos

```lua
NX.Hook("OnPlayerCommand", function(playerid, cmdtext)
    local model = cmdtext:match("^/carro%s+(%d+)$")
    if model then
        model = tonumber(model)
        if model < 400 or model > 611 then
            nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[!] ID invalido (400-611)")
            return true
        end
        local x, y, z = nx_GetPlayerPos(playerid)
        local angle    = nx_GetPlayerFacingAngle(playerid)
        local rad      = math.rad(angle)
        local vid = nx_CreateVehicle(model, x + 5*math.sin(-rad), y + 5*math.cos(-rad), z, angle, -1, -1, 60)
        nx_PutPlayerInVehicle(playerid, vid, 0)
        nx_SendClientMessage(playerid, NX.COR.VERDE, "[OK] Veiculo " .. model .. " criado!")
        return true
    end
end)
```
