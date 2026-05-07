# Bot Discord

O Nexorix inclui um bot Discord **nativo** — compilado dentro do `Lua.dll`, sem dependências externas.

## Como funciona

```
Servidor Nexorix
    └── Lua.dll
        └── DiscordComponent (thread separada)
            ├── Gateway WebSocket → bot aparece ONLINE
            ├── REST API → envia mensagens/embeds
            └── Heartbeat automático → mantém conexão
```

## Configuração

Em `config.json`:

```json
"discord": {
    "enabled": "true",
    "token": "Bot SEU_TOKEN_AQUI",
    "prefix": "!",
    "channel_id": "ID_DO_CANAL"
}
```

> **Segurança:** O token nunca aparece em logs — é lido diretamente do arquivo.

## Criar um Bot Discord

1. Acesse [discord.com/developers](https://discord.com/developers/applications)
2. Crie uma Application → Bot
3. Copie o **Token**
4. Em **Privileged Gateway Intents**, ative:
   - `MESSAGE CONTENT INTENT`
   - `SERVER MEMBERS INTENT`
5. Convide o bot com permissões: `Send Messages`, `Read Message History`

## API Lua

### Enviar mensagem simples

```lua
discord_sendMessage(DISCORD_CHANNEL_ID, "Texto simples")
```

### Enviar embed

```lua
discord_sendEmbed(DISCORD_CHANNEL_ID, {
    title       = "Titulo do Embed",
    description = "Descricao aqui",
    color       = 0x44FF44,           -- verde (decimal)
    author      = "Nome do autor",
    thumbnail   = "https://url.com/imagem.png",
    fields      = {
        { name = "Campo 1", value = "Valor 1", inline = true  },
        { name = "Campo 2", value = "Valor 2", inline = true  },
        { name = "Campo 3", value = "Valor 3", inline = false },
    },
    footer      = "Nexorix Framework",
})
```

### Registrar comando

```lua
discord_registerCommand("players", function(user, args)
    -- user: "RickZin021" ou "RickZin021#0001"
    -- args: tabela com argumentos { args[1], args[2], ... }
    local msg = "Jogadores online: " .. nx_GetMaxPlayers()
    discord_sendMessage(DISCORD_CHANNEL_ID, msg)
end)
```

### Eventos

```lua
-- Bot ficou online
discord_onReady(function()
    discord_setStatus("Nexorix | 50 slots")
    discord_sendMessage(DISCORD_CHANNEL_ID, "Servidor online!")
end)

-- Mensagem recebida (todas)
discord_onMessage(function(user, message)
    nx_print("[Discord] " .. user .. ": " .. message)
end)
```

### Obter channel ID

```lua
local ch = discord_getChannelId()  -- retorna o channel_id do config
-- ou use a global:
DISCORD_CHANNEL_ID  -- disponível após o sistema discord.lua carregar
```

## Comandos Padrão

| Comando | Descrição |
|---|---|
| `!players` | Lista jogadores online com embed |
| `!status` | Status: jogadores, tick |
| `!perfil <nick>` | Perfil completo da conta |
| `!say <msg>` | Envia mensagem ao servidor |
| `!kick <nick>` | Kicka um jogador |
| `!help` | Lista de comandos |

## Eventos Automáticos

O sistema `systems/discord.lua` envia embeds automaticamente:

| Evento | Embed |
|---|---|
| Servidor iniciou | ✅ verde |
| Jogador entrou | 🟢 verde |
| Jogador saiu | 🔴 vermelho |
| Jogador morreu (por outro) | 💀 laranja |
| Jogador morreu (sozinho) | 💀 cinza |

## Cores para Embeds

```lua
-- Decimal (sem o 0x do alpha)
local COR = {
    VERDE    = 0x44FF44,   -- 4521028
    VERMELHO = 0xFF4444,   -- 16729156
    AZUL     = 0x4488FF,   -- 4491519
    AMARELO  = 0xFFFF44,   -- 16776964
    CINZA    = 0xAAAAAA,   -- 11184810
    LARANJA  = 0xFF8800,   -- 16746496
    ROXO     = 0x9B59B6,   -- 10181046
}
```

## Exemplo — Sistema de Log Completo

```lua
-- systems/discord_log.lua

local CH = function() return DISCORD_CHANNEL_ID end

-- Log de morte
NX.Hook("OnPlayerDeath", function(playerid, killerid, reason)
    if killerid ~= INVALID_PLAYER_ID then
        discord_sendEmbed(CH(), {
            description = "💀 **" .. nx_GetPlayerName(playerid) ..
                          "** foi morto por **" .. nx_GetPlayerName(killerid) .. "**",
            color = 0xFF8800,
        })
    end
end, NX.HOOK_PRIORITY.LOW)

-- Comando !ban via Discord
discord_registerCommand("ban", function(user, args)
    if #args == 0 then
        discord_sendMessage(CH(), "Uso: `!ban <nick> [motivo]`")
        return
    end
    local target = args[1]:lower()
    local motivo = #args > 1 and table.concat(args, " ", 2) or "sem motivo"
    for pid = 0, nx_GetMaxPlayers() - 1 do
        if nx_IsPlayerConnected(pid) and nx_GetPlayerName(pid):lower() == target then
            nx_BanPlayer(pid)
            discord_sendEmbed(CH(), {
                title  = "🔨 Jogador Banido",
                color  = 0xFF4444,
                fields = {
                    { name = "Jogador", value = args[1],  inline = true },
                    { name = "Motivo",  value = motivo,   inline = true },
                    { name = "Por",     value = user,     inline = true },
                },
            })
            return
        end
    end
    discord_sendMessage(CH(), "❌ Jogador **" .. args[1] .. "** nao encontrado.")
end)
```

## Reconexão Automática

O bot reconecta automaticamente se a conexão cair:

```
[Discord] Gateway disconnected. Reconnecting in 5s...
[Discord] Connecting to Gateway...
[Discord] Gateway connected.
[Discord] Bot online! (Gateway READY)
```
