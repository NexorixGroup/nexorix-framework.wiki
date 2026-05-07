# Início Rápido

## 1. Requisitos

- Windows ou Linux (x86)
- Nenhuma dependência extra — tudo está embutido

## 2. Configuração

Edite `config.json`:

```json
{
    "name": "Meu Servidor",
    "max_players": 50,
    "scripting_mode": "lua",
    "discord": {
        "enabled": "false",
        "token": "SEU_TOKEN",
        "prefix": "!",
        "channel_id": "SEU_CHANNEL_ID"
    }
}
```

## 3. Iniciar o servidor

**Windows:**
```
nx-server.exe
```

**Linux:**
```bash
chmod +x nx-server-linux
./nx-server-linux
```

## 4. Seu primeiro script

Edite `lua/main.lua`:

```lua
require("core/init")  -- carrega o framework

NX.Hook("OnGameModeInit", function()
    nx_SetGameModeText("Meu Servidor")
    nx_print("Servidor iniciado!")
end)

NX.Hook("OnPlayerConnect", function(playerid)
    local nome = nx_GetPlayerName(playerid)
    nx_SendClientMessageToAll(NX.COR.VERDE, "[+] " .. nome .. " entrou!")
end)

NX.Hook("OnPlayerCommand", function(playerid, cmdtext)
    if cmdtext == "/ola" then
        nx_SendClientMessage(playerid, NX.COR.AMARELO, "Ola, mundo!")
        return true
    end
end)
```

## 5. Criar um sistema modular

Crie `lua/systems/meu_sistema.lua` e ative-o no `main.lua`:

```lua
-- No main.lua, após require("core/init"):
require("systems/meu_sistema")
```

Veja [Sistema de Hooks](Sistema-de-Hooks) para mais detalhes.
