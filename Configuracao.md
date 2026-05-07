# Configuração

O servidor é configurado pelo arquivo `config.json` na raiz de `gm-nexorix/`.

## Estrutura Completa

```json
{
    "name": "Nome do Servidor",
    "language": "Portuguese",
    "website": "nexorix.com",
    "network": {
        "bind": "0.0.0.0",
        "port": 7777,
        "allow_nick_change": true
    },
    "max_players": 50,
    "announce": false,
    "scripting_mode": "lua",
    "lua": {
        "main_scripts": ["main"]
    },
    "pawn": {
        "main_scripts": ["gm 1"],
        "legacy_plugins": ["sscanf"]
    },
    "logging": {
        "log_queries": false,
        "log_chat": true
    },
    "discord": {
        "enabled": "false",
        "token": "SEU_BOT_TOKEN",
        "prefix": "!",
        "channel_id": "SEU_CHANNEL_ID"
    }
}
```

## Campos Explicados

### Servidor

| Campo | Tipo | Descrição |
|---|---|---|
| `name` | string | Nome exibido no browser de servidores |
| `language` | string | Idioma do servidor |
| `website` | string | Site do servidor |
| `max_players` | int | Máximo de jogadores simultâneos |
| `announce` | bool | Anunciar no browser público |

### Rede

| Campo | Tipo | Descrição |
|---|---|---|
| `network.bind` | string | IP para escutar (`0.0.0.0` = todos) |
| `network.port` | int | Porta UDP (padrão: 7777) |
| `network.allow_nick_change` | bool | Permite mudar nick ao conectar |

### Scripting

| Campo | Valores | Descrição |
|---|---|---|
| `scripting_mode` | `"lua"`, `"pawn"`, `"both"` | Motor de scripts ativo |
| `lua.main_scripts` | array | Scripts Lua a carregar (sem extensão) |
| `pawn.main_scripts` | array | Scripts Pawn a carregar |
| `pawn.legacy_plugins` | array | Plugins a carregar |

> No modo `"both"`, o Pawn tem prioridade nos callbacks compartilhados.

### Logging

| Campo | Tipo | Descrição |
|---|---|---|
| `logging.log_queries` | bool | Loga queries SQL no console |
| `logging.log_chat` | bool | Loga mensagens de chat no log |

### Discord

| Campo | Tipo | Descrição |
|---|---|---|
| `discord.enabled` | `"true"/"false"` | Ativa/desativa o bot |
| `discord.token` | string | Token do bot (nunca aparece em logs) |
| `discord.prefix` | string | Prefixo dos comandos (ex: `"!"`) |
| `discord.channel_id` | string | ID do canal principal |

## Configurações de Jogo (avançado)

Estas configurações ficam dentro do objeto `game`:

```json
"game": {
    "gravity": 0.008,
    "weather": 10,
    "time": 12,
    "chat_radius": 200.0,
    "use_nametags": true,
    "use_entry_exit_markers": true
}
```

## Configurações de Rede (avançado)

```json
"network": {
    "bind": "0.0.0.0",
    "port": 7777,
    "player_timeout": 10000,
    "on_foot_sync_rate": 30,
    "in_vehicle_sync_rate": 30,
    "stream_radius": 200.0
}
```

## Segurança

- **Nunca commite** o `config.json` com token real no Git
- Use o `config.json` do repositório como template (token = `"SEU_BOT_TOKEN"`)
- O `.gitignore` **não** exclui o `config.json` — ele é necessário como template
- Mantenha o token apenas no servidor de produção
