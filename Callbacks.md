# Callbacks Disponíveis

O Nexorix expõe **11 callbacks** nativos via sistema de hooks.
Todos são registrados com `NX.Hook(nome, funcao, prioridade)`.

---

## OnGameModeInit

Chamado uma vez quando o servidor inicia e todos os scripts são carregados.

```lua
NX.Hook("OnGameModeInit", function()
    nx_SetGameModeText("Meu Servidor")
    nx_print("Servidor iniciado!")
end)
```

> **Atenção:** Não é chamado novamente após `/reload all`. Use inicialização direta no arquivo para dados que precisam ser reinicializados.

---

## OnGameModeExit

Chamado quando o servidor encerra.

```lua
NX.Hook("OnGameModeExit", function()
    -- Salvar dados, fechar banco, etc.
    if db then nx_db_close(db) end
    nx_print("Servidor encerrado.")
end)
```

---

## OnPlayerConnect

Chamado quando um jogador conecta ao servidor.

```lua
NX.Hook("OnPlayerConnect", function(playerid)
    local nome = nx_GetPlayerName(playerid)
    nx_SendClientMessageToAll(NX.COR.CINZA, "[+] " .. nome .. " entrou.")
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | ID do jogador (0 a MAX_PLAYERS-1) |

---

## OnPlayerDisconnect

Chamado quando um jogador desconecta.

```lua
NX.Hook("OnPlayerDisconnect", function(playerid, reason)
    local motivos = { [0]="timeout", [1]="saiu", [2]="kick/ban" }
    local nome = nx_GetPlayerName(playerid)
    nx_SendClientMessageToAll(NX.COR.CINZA, "[-] " .. nome .. " saiu (" .. (motivos[reason] or "?") .. ").")
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | ID do jogador |
| `reason` | int | 0=timeout, 1=quit, 2=kick/ban |

---

## OnPlayerSpawn

Chamado quando um jogador spawna (após selecionar classe ou `nx_SpawnPlayer`).

```lua
NX.Hook("OnPlayerSpawn", function(playerid)
    if not NX.logado(playerid) then
        -- Jogador não logado — coloca em posição de espera
        nx_SetPlayerPos(playerid, 0.0, 0.0, -100.0)
        nx_SetPlayerVirtualWorld(playerid, playerid + 1)
        return
    end
    -- Spawn normal
    nx_SetPlayerPos(playerid, 1958.3, 1343.1, 15.3)
    nx_SetPlayerVirtualWorld(playerid, 0)
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | ID do jogador |

---

## OnPlayerDeath

Chamado quando um jogador morre.

```lua
NX.Hook("OnPlayerDeath", function(playerid, killerid, reason)
    local nome = nx_GetPlayerName(playerid)
    if killerid ~= INVALID_PLAYER_ID then
        local nomeK = nx_GetPlayerName(killerid)
        nx_SendClientMessageToAll(NX.COR.BRANCO, nome .. " foi morto por " .. nomeK)
        nx_SetPlayerScore(killerid, nx_GetPlayerScore(killerid) + 1)
    else
        nx_SendClientMessageToAll(NX.COR.CINZA, nome .. " morreu.")
    end
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | Jogador que morreu |
| `killerid` | int | Quem matou (0xFFFF = ninguém) |
| `reason` | int | ID da arma usada |

---

## OnPlayerText

Chamado quando um jogador envia mensagem no chat.
**Retorno:** `false` bloqueia a mensagem, `nil`/`true` permite.

```lua
NX.Hook("OnPlayerText", function(playerid, text)
    -- Bloqueia chat antes do login
    if not NX.logado(playerid) then
        nx_SendClientMessage(playerid, NX.COR.VERMELHO, "[!] Faca login primeiro.")
        return false
    end
    -- nil = permite a mensagem
end, NX.HOOK_PRIORITY.HIGH)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | Quem enviou |
| `text` | string | Conteúdo da mensagem |

---

## OnPlayerCommand

Chamado quando um jogador digita um comando (começa com `/`).
**Retorno:** `true` = comando tratado (para a cadeia), `nil` = não tratou.

```lua
NX.Hook("OnPlayerCommand", function(playerid, cmdtext)
    if cmdtext == "/ajuda" then
        nx_SendClientMessage(playerid, NX.COR.AMARELO, "Comandos: /ping /pos /ms /carro")
        return true
    end

    -- Comando com argumento
    local skin = cmdtext:match("^/ms%s+(%d+)$")
    if skin then
        nx_SetPlayerSkin(playerid, tonumber(skin))
        return true
    end
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | Quem digitou |
| `cmdtext` | string | Texto completo (ex: "/ping") |

---

## OnPlayerUpdate

Chamado a cada sincronização do cliente (~30x por segundo).
**Retorno:** `false` rejeita o update, `true` aceita.

```lua
NX.Hook("OnPlayerUpdate", function(playerid)
    -- Verificações de anti-cheat aqui
    return true
end, NX.HOOK_PRIORITY.HIGHEST)
```

> ⚠️ **Cuidado:** É chamado muito frequentemente. Mantenha a lógica leve.

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | Jogador sendo atualizado |

---

## OnDialogResponse

Chamado quando um jogador responde a um dialog.

```lua
NX.Hook("OnDialogResponse", function(playerid, dialogid, response, listitem, inputtext)
    if dialogid == 1 then  -- DLG_LOGIN
        if response == DIALOG_RESPONSE_RIGHT then
            nx_KickPlayer(playerid)
            return
        end
        -- Processar inputtext (senha digitada)
    end
end)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `playerid` | int | Quem respondeu |
| `dialogid` | int | ID do dialog |
| `response` | int | 1=btn1 (esquerda), 0=btn2 (direita/fechar) |
| `listitem` | int | Item selecionado em listas (-1 se não for lista) |
| `inputtext` | string | Texto digitado (INPUT/PASSWORD) ou item selecionado |

**Constantes de resposta:**
```lua
DIALOG_RESPONSE_LEFT  = 1  -- botão principal (Confirmar, OK, etc.)
DIALOG_RESPONSE_RIGHT = 0  -- botão secundário (Cancelar, Fechar, etc.)
```

---

## OnTick

Chamado a cada tick do servidor (muito frequente — use com cuidado).

```lua
NX.Hook("OnTick", function(elapsed)
    -- elapsed: microsegundos desde o último tick
end, NX.HOOK_PRIORITY.LOWEST)
```

**Parâmetros:**
| Nome | Tipo | Descrição |
|---|---|---|
| `elapsed` | int | Microsegundos desde o último tick |

> Prefira `nx_SetTimer` para a maioria dos casos.

---

## Constantes Globais

```lua
INVALID_PLAYER_ID  = 0xFFFF  -- killerid quando não há killer
INVALID_VEHICLE_ID = 0xFFFF
NO_TEAM            = 255

DIALOG_STYLE_MSGBOX           = 0
DIALOG_STYLE_INPUT            = 1
DIALOG_STYLE_LIST             = 2
DIALOG_STYLE_PASSWORD         = 3
DIALOG_STYLE_TABLIST          = 4
DIALOG_STYLE_TABLIST_HEADERS  = 5

DIALOG_RESPONSE_LEFT   = 1
DIALOG_RESPONSE_RIGHT  = 0
```
