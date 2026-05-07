# Anti-Cheat

O Nexorix fornece a base para implementar anti-cheat via hooks Lua.

## Verificações Disponíveis

### HP Hack

```lua
NX.Hook("OnPlayerUpdate", function(playerid)
    local state = nx_GetPlayerState(playerid)
    -- Ignora estados inválidos
    if state == 0 or state == 7 or state == 8 then return true end

    local hp = nx_GetPlayerHealth(playerid)
    if hp > 100.5 then
        nx_SetPlayerHealth(playerid, 100.0)
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[AC] HP corrigido.")
        -- ou: nx_KickPlayer(playerid)
    end
    return true
end, NX.HOOK_PRIORITY.HIGHEST)
```

### Armour Hack

```lua
NX.Hook("OnPlayerUpdate", function(playerid)
    local arm = nx_GetPlayerArmour(playerid)
    if arm > 100.5 then
        nx_SetPlayerArmour(playerid, 0.0)
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[AC] Armadura removida.")
    end
    return true
end, NX.HOOK_PRIORITY.HIGHEST)
```

### Speed Hack (veículo)

```lua
NX.Hook("OnPlayerUpdate", function(playerid)
    if not nx_IsPlayerInAnyVehicle(playerid) then return true end

    local vx, vy, vz = nx_GetVehicleVelocity(nx_GetPlayerVehicleID(playerid))
    local speed = math.sqrt(vx*vx + vy*vy + vz*vz) * 180.0  -- km/h

    if speed > 250.0 then
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[AC] Velocidade suspeita detectada.")
        nx_KickPlayer(playerid)
        return true
    end
    return true
end, NX.HOOK_PRIORITY.HIGHEST)
```

### Weapon Hack

```lua
NX.Hook("OnPlayerUpdate", function(playerid)
    local state = nx_GetPlayerState(playerid)
    if state == 0 or state == 7 or state == 8 then return true end

    local weapon = nx_GetPlayerWeapon(playerid)
    if weapon > 46 then
        nx_ResetPlayerWeapons(playerid)
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[AC] Arma invalida removida.")
    end
    return true
end, NX.HOOK_PRIORITY.HIGHEST)
```

## Sistema de Anti-Cheat Completo

```lua
-- systems/anticheat.lua

local AC_MAX_HP     = 100.5
local AC_MAX_ARM    = 100.5
local AC_MAX_SPEED  = 250.0  -- km/h
local AC_MAX_WEAPON = 46

local violations = {}  -- contador de violações por jogador

local function punir(playerid, motivo, nivel)
    violations[playerid] = (violations[playerid] or 0) + 1
    nx_print("[AC] " .. nx_GetPlayerName(playerid) .. " - " .. motivo ..
             " (violacao " .. violations[playerid] .. ")")

    if violations[playerid] >= 3 then
        nx_BanPlayer(playerid)
    elseif violations[playerid] >= 2 then
        nx_KickPlayer(playerid)
    else
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[AC] " .. motivo)
    end
end

NX.Hook("OnPlayerConnect", function(playerid)
    violations[playerid] = 0
end)

NX.Hook("OnPlayerDisconnect", function(playerid)
    violations[playerid] = nil
end)

NX.Hook("OnPlayerUpdate", function(playerid)
    local state = nx_GetPlayerState(playerid)
    if state == 0 or state == 7 or state == 8 then return true end

    -- HP
    if nx_GetPlayerHealth(playerid) > AC_MAX_HP then
        nx_SetPlayerHealth(playerid, 100.0)
        punir(playerid, "HealthHack detectado")
    end

    -- Armadura
    if nx_GetPlayerArmour(playerid) > AC_MAX_ARM then
        nx_SetPlayerArmour(playerid, 0.0)
        punir(playerid, "ArmourHack detectado")
    end

    -- Arma
    if nx_GetPlayerWeapon(playerid) > AC_MAX_WEAPON then
        nx_ResetPlayerWeapons(playerid)
        punir(playerid, "WeaponHack detectado")
    end

    -- Velocidade (apenas em veículo)
    if nx_IsPlayerInAnyVehicle(playerid) then
        local vid = nx_GetPlayerVehicleID(playerid)
        if vid ~= -1 then
            local vx, vy, vz = nx_GetVehicleVelocity(vid)
            local speed = math.sqrt(vx*vx + vy*vy + vz*vz) * 180.0
            if speed > AC_MAX_SPEED then
                punir(playerid, "SpeedHack detectado (" .. math.floor(speed) .. " km/h)")
            end
        end
    end

    return true
end, NX.HOOK_PRIORITY.HIGHEST)

nx_print("[AntiCheat] Sistema carregado.")
```

## Constantes Recomendadas

| Verificação | Limite | Observação |
|---|---|---|
| HP máximo | 100.5 | +0.5 de margem para flutuação |
| Armadura máxima | 100.5 | Idem |
| Velocidade máxima | 250 km/h | Hydra pode chegar a ~230 |
| Arma máxima | ID 46 | Paraquedas é o último válido |

## Notas

- Use `HOOK_PRIORITY.HIGHEST` para rodar antes de qualquer outro sistema
- Evite kicks/bans imediatos — use um sistema de violações
- `OnPlayerUpdate` é chamado a cada sync do cliente (~30x/s) — mantenha leve
- Verifique o estado do jogador antes de checar HP/arma (estado 0, 7, 8 são inválidos)
