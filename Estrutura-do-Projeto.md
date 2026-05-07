# Estrutura do Projeto

## Visão Geral

```
gm-nexorix/
├── lua/                    ← Scripts Lua (o mode em si)
│   ├── main.lua            ← Entry point
│   ├── core/               ← Framework (bytecode protegido)
│   │   ├── hooks.luac
│   │   ├── hotreload.luac
│   │   └── init.luac
│   └── systems/            ← Sistemas modulares
│       └── discord.lua
│
├── mods/                   ← Componentes compilados
│   ├── Lua.dll / Lua.so    ← Componente Lua (inclui Discord)
│   ├── Vehicles.dll/.so
│   ├── Dialogs.dll/.so
│   └── ... (23 componentes)
│
├── scripts/                ← Scripts Pawn
│   ├── gm.amx              ← Gamemode Pawn compilado
│   └── gm.pwn              ← Fonte Pawn (mínimo)
│
├── sdk/                    ← Ferramentas de desenvolvimento
│   ├── pawncc.exe          ← Compilador Pawn
│   ├── include/            ← Headers Pawn (nexorix.inc, etc.)
│   └── pawno.exe           ← IDE Pawn
│
├── ext/                    ← Plugins externos
│   ├── sscanf.dll/.so      ← Parser de strings
│   ├── streamer.dll/.so    ← Streamer de objetos
│   └── sampvoice.dll/.so   ← Voz
│
├── data/                   ← Dados em runtime (não commitado)
│   └── contas/             ← Arquivos .ini de jogadores (legado)
│
├── models/                 ← Modelos customizados (.dff, .txd, .col)
│
├── nx-server.exe           ← Servidor Windows
├── nx-server-linux         ← Servidor Linux
├── config.json             ← Configuração
├── bans.json               ← Lista de bans (gerado em runtime)
└── README.md               ← Documentação
```

## Arquivo `main.lua`

O entry point do mode. Deve:
1. Chamar `require("core/init")` para carregar o framework
2. Registrar hooks com `NX.Hook`
3. Inicializar sistemas necessários

```lua
require("core/init")

-- Hooks do mode
NX.Hook("OnGameModeInit", function()
    init_db()
    nx_SetGameModeText("Meu Servidor")
end)

-- Sistemas adicionais
require("systems/meu_sistema")
```

## Pasta `core/`

Contém o framework Nexorix em bytecode. **Não edite diretamente** — edite os `.lua` originais no repositório do servidor e recompile.

| Arquivo | Função |
|---|---|
| `hooks.luac` | Sistema de hooks (NX.Hook, NX._dispatch) |
| `hotreload.luac` | Hot reload (/reload), TextDraw de status |
| `init.luac` | Namespace NX, cores, constantes, carregamento de sistemas |

## Pasta `systems/`

Sistemas modulares do mode. Cada arquivo é independente e usa `NX.Hook` para se integrar.

**Convenção de nomenclatura:**
```
systems/auth.lua       ← autenticação
systems/admin.lua      ← administração
systems/veiculo.lua    ← sistema de veículos
systems/casa.lua       ← sistema de casas
systems/fracao.lua     ← facções/gangues
systems/economia.lua   ← economia
systems/chat.lua       ← chat (local, global, PM)
systems/discord.lua    ← bot Discord (incluído)
```

## Pasta `mods/`

Componentes compilados do servidor. Cada `.dll` (Windows) ou `.so` (Linux) é um módulo independente:

| Componente | Função |
|---|---|
| `Lua.dll` | Motor Lua + Discord embutido |
| `Vehicles.dll` | Sistema de veículos |
| `Dialogs.dll` | Sistema de diálogos |
| `Pawn.dll` | Suporte a scripts Pawn |
| `LegacyNetwork.dll` | Compatibilidade de Rede |
| `Databases.dll` | SQLite nativo |
| `Objects.dll` | Objetos do mundo |
| `Pickups.dll` | Pickups |
| `TextDraws.dll` | TextDraws |
| `TextLabels.dll` | 3D Text Labels |
| `GangZones.dll` | Gang Zones |
| `Checkpoints.dll` | Checkpoints |
| `Classes.dll` | Classes de spawn |
| `Menus.dll` | Menus |
| `NPCs.dll` | NPCs |
| `Actors.dll` | Atores |
| `CustomModels.dll` | Modelos customizados |
| `Timers.dll` | Timers do servidor |
| `Variables.dll` | Variáveis do servidor |
| `Recordings.dll` | Gravações NPC |
| `Console.dll` | Console RCON |

## Namespace NX

A tabela global `NX` é o coração do framework:

```lua
NX.VERSION           -- "1.0.0"
NX.INVALID_PLAYER_ID -- 0xFFFF
NX.MAX_PLAYERS       -- 1000

NX.jogador[pid]      -- dados do jogador
NX.COR.*             -- constantes de cor
NX.PLAYER_STATE.*    -- estados do jogador
NX.WEAPON.*          -- IDs de armas
NX.KEY.*             -- teclas

NX.Hook(cb, fn, pri) -- registrar hook
NX.UnHook(id)        -- remover hook
NX._dispatch(cb,...) -- dispatcher interno
NX._resetHooks()     -- limpar hooks (hot reload)
NX.HookList(cb)      -- debug de hooks

NX.logado(pid)       -- bool
NX.is_admin(pid, n)  -- bool
NX.msg(pid, cor, txt)
NX.msg_all(cor, txt)
NX.init_jogador(pid)
NX.limpar_jogador(pid)
```
