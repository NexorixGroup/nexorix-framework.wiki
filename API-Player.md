# API Lua — Player

## Informações

```lua
nx_GetPlayerName(playerid)          -- string
nx_GetPlayerIP(playerid)            -- string "x.x.x.x"
nx_GetPlayerPing(playerid)          -- int ms
nx_IsPlayerConnected(playerid)      -- bool
nx_IsPlayerNPC(playerid)            -- bool
nx_GetPlayerState(playerid)         -- int (ver NX.PLAYER_STATE)
nx_GetPlayerSkin(playerid)          -- int
nx_GetPlayerColor(playerid)         -- int 0xRRGGBBAA
nx_GetPlayerTeam(playerid)          -- int
nx_GetPlayerScore(playerid)         -- int
nx_GetPlayerInterior(playerid)      -- int
nx_GetPlayerVirtualWorld(playerid)  -- int
```

## Posição e Movimento

```lua
nx_SetPlayerPos(playerid, x, y, z)
nx_GetPlayerPos(playerid)           -- retorna x, y, z

nx_SetPlayerFacingAngle(playerid, angle)
nx_GetPlayerFacingAngle(playerid)   -- float

nx_SetPlayerVelocity(playerid, x, y, z)
nx_GetPlayerVelocity(playerid)      -- retorna x, y, z

nx_SetPlayerInterior(playerid, interior)
nx_SetPlayerVirtualWorld(playerid, vw)
```

## Vida e Armadura

```lua
nx_SetPlayerHealth(playerid, hp)    -- 0.0 a 100.0
nx_GetPlayerHealth(playerid)        -- float

nx_SetPlayerArmour(playerid, armour)
nx_GetPlayerArmour(playerid)        -- float
```

## Dinheiro e Score

```lua
nx_GivePlayerMoney(playerid, amount)   -- positivo ou negativo
nx_GetPlayerMoney(playerid)            -- int
nx_ResetPlayerMoney(playerid)

nx_SetPlayerScore(playerid, score)
nx_GetPlayerScore(playerid)            -- int
```

## Aparência

```lua
nx_SetPlayerSkin(playerid, skinid)     -- 0-311 (exceto 74)
nx_SetPlayerColor(playerid, color)     -- 0xRRGGBBAA
nx_SetPlayerTeam(playerid, teamid)     -- 0-254, 255=NO_TEAM
```

## Armas

```lua
nx_GivePlayerWeapon(playerid, weaponid, ammo)
nx_ResetPlayerWeapons(playerid)
nx_GetPlayerWeapon(playerid)           -- int weaponid atual
nx_GetPlayerAmmo(playerid)             -- int ammo atual
nx_SetPlayerArmedWeapon(playerid, weaponid)
```

## Animações e Ações

```lua
-- delta=4.1, loop=false, lockX=false, lockY=false, freeze=false, time=0, sync=1
nx_ApplyAnimation(playerid, animlib, animname, delta, loop, lockX, lockY, freeze, time, sync)
nx_ClearAnimations(playerid, sync)

nx_SetPlayerSpecialAction(playerid, action)  -- ver SpecialAction_*
nx_GetPlayerSpecialAction(playerid)

nx_SetPlayerFightingStyle(playerid, style)   -- 4=Normal, 5=Boxing, etc.
```

## Interface

```lua
-- GameText (texto grande na tela)
nx_GameTextForPlayer(playerid, "~r~Texto", 3000, 3)
nx_GameTextForAll("~g~Todos!", 3000, 3)

-- Chat bubble
nx_SetPlayerChatBubble(playerid, "texto", 0xFFFFFFFF, 100.0, 10000)

-- Mapa
nx_SetPlayerMapIcon(playerid, iconid, x, y, z, type, color, style)
nx_RemovePlayerMapIcon(playerid, iconid)

-- Câmera
nx_SetPlayerCameraPos(playerid, x, y, z)
nx_SetCameraBehindPlayer(playerid)
nx_SetPlayerCameraLookAt(playerid, x, y, z, cut)
```

## Tempo e Clima

```lua
nx_SetPlayerTime(playerid, hour, minute)   -- 0-23, 0-59
nx_TogglePlayerClock(playerid, true)
nx_SetPlayerWeather(playerid, weatherid)   -- 0-45
nx_SetPlayerGravity(playerid, 0.008)       -- padrão SA-MP
```

## Controle

```lua
nx_TogglePlayerControllable(playerid, false)  -- congela/descongela
nx_SetPlayerWantedLevel(playerid, level)       -- 0-6
nx_GetPlayerWantedLevel(playerid)

nx_SetPlayerDrunkLevel(playerid, level)
nx_GetPlayerDrunkLevel(playerid)

nx_ForceClassSelection(playerid)
nx_SpawnPlayer(playerid)
nx_KickPlayer(playerid)
nx_BanPlayer(playerid)
```

## Veículo

```lua
nx_PutPlayerInVehicle(playerid, vehicleid, seat)  -- seat: 0=motorista
nx_RemovePlayerFromVehicle(playerid)
nx_GetPlayerVehicleID(playerid)    -- -1 se não estiver em veículo
nx_IsPlayerInVehicle(playerid)     -- bool
nx_IsPlayerInAnyVehicle(playerid)  -- bool
```

## Teclas

```lua
local keys, updown, leftright = nx_GetPlayerKeys(playerid)

-- Verificar tecla específica:
if keys & NX.KEY.FIRE ~= 0 then
    -- jogador está atirando
end
```

## Áudio

```lua
nx_PlaySoundForPlayer(playerid, soundid, x, y, z)
nx_PlayAudioStreamForPlayer(playerid, "http://url.com/stream")
nx_StopAudioStreamForPlayer(playerid)
```

## Diálogos

```lua
nx_ShowPlayerDialog(playerid, dialogid, style, title, body, btn1, btn2)
nx_HidePlayerDialog(playerid)

-- Estilos:
-- DIALOG_STYLE_MSGBOX    = 0
-- DIALOG_STYLE_INPUT     = 1
-- DIALOG_STYLE_LIST      = 2
-- DIALOG_STYLE_PASSWORD  = 3
-- DIALOG_STYLE_TABLIST   = 4
```

## Estados do Jogador

```lua
NX.PLAYER_STATE.NONE        -- 0
NX.PLAYER_STATE.ONFOOT      -- 1
NX.PLAYER_STATE.DRIVER      -- 2
NX.PLAYER_STATE.PASSENGER   -- 3
NX.PLAYER_STATE.WASTED      -- 7
NX.PLAYER_STATE.SPAWNED     -- 8
NX.PLAYER_STATE.SPECTATING  -- 9
```
