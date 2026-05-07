# Hot Reload

Atualize scripts Lua **sem reiniciar o servidor** — jogadores continuam conectados.

## Comandos

```
/reload main.lua          → recarrega 1 arquivo
/reload systems/          → recarrega todos os .lua da pasta
/reload all               → recarrega todos os scripts rastreados
```

## Permissão

Por padrão, apenas o **playerid 0** (primeiro jogador) ou jogadores com `admin >= 1` podem usar `/reload`.

Para liberar para todos durante desenvolvimento:
```lua
-- Em hotreload.luac (edite o .lua original e recompile)
-- Remova a verificação de admin
```

## Feedback Visual

Durante o `/reload all`, uma **TextDraw** no centro inferior da tela mostra cada arquivo sendo recarregado:

```
[Reload]: core/hooks.luac
[Reload]: core/hotreload.luac
[Reload]: core/init.luac
[Reload]: systems/discord.lua
[Reload]: main.lua
[Reload] 5 scripts recarregados
```

## API Lua

```lua
-- Recarregar um arquivo
local ok, err = reloadScript("systems/meu_sistema.lua")
if not ok then nx_print("Erro: " .. err) end

-- Recarregar uma pasta
local count, errors = reloadFolder("systems/")

-- Recarregar tudo
local count, errors = reloadAll(playerid)

-- Recursivo (inclui subpastas)
local count, errors = reloadFolderRecursive("systems/")
```

## Ordem de Reload

O `/reload all` sempre recarrega na ordem correta:

```
1. core/hooks.luac      ← instala dispatchers limpos
2. core/hotreload.luac  ← registra /reload
3. core/init.luac       ← carrega NX namespace + sistemas
4. systems/*.lua        ← sistemas (discord, etc.)
5. main.lua             ← registra todos os hooks por último
```

## Rastreamento de Scripts

O sistema rastreia automaticamente todos os scripts carregados:

```lua
-- Ver scripts rastreados
for _, path in ipairs(NX._loadedScripts) do
    nx_print(path)
end
```

## Limitações

- **Variáveis locais** são reinicializadas no reload (ex: `db` volta a ser `nil`)
- O `main.lua` chama `init_db()` diretamente ao carregar para resolver isso
- **Timers ativos** continuam rodando após reload — cancele-os se necessário
- **TextDraws criadas** persistem — destrua antes de recriar

## Exemplo — Sistema que sobrevive ao reload

```lua
-- systems/meu_sistema.lua

-- Usa NX.jogador para dados que precisam persistir
NX.Hook("OnPlayerConnect", function(playerid)
    NX.jogador[playerid].pontos = NX.jogador[playerid].pontos or 0
end)

-- Dados do sistema ficam em NX (tabela global, persiste entre reloads)
NX.meu_sistema = NX.meu_sistema or {
    total_kills = 0,
}

NX.Hook("OnPlayerDeath", function(playerid, killerid, reason)
    if killerid ~= INVALID_PLAYER_ID then
        NX.meu_sistema.total_kills = NX.meu_sistema.total_kills + 1
    end
end)
```
