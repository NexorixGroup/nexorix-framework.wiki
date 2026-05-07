# Bytecode — Proteção do Core

O Nexorix compila os arquivos do `core/` para **bytecode Lua** (`.luac`) antes do deploy em produção.

## O que é bytecode?

Bytecode é a representação binária compilada de um script Lua. É:
- ✅ **Ilegível** como texto — não pode ser editado acidentalmente
- ✅ **Executado normalmente** pelo servidor Lua 5.4
- ✅ **Ligeiramente mais rápido** no carregamento (já compilado)
- ❌ **Não é criptografia forte** — pode ser descompilado com ferramentas especializadas

## Arquivos protegidos

```
lua/core/
├── hooks.luac        ← Sistema de hooks
├── hotreload.luac    ← Sistema de hot reload
└── init.luac         ← Framework core
```

Os arquivos `.lua` originais ficam **apenas no repositório do servidor** para desenvolvimento.

## Como compilar

```powershell
.\compile_core.ps1
```

O script usa o `luac.exe` compilado em `build/tools/` para gerar os `.luac`.

## Prioridade de carregamento

O servidor **prefere `.luac` sobre `.lua`** automaticamente:

```
require("core/init")
    → procura core/init.luac  ✅ encontrou → carrega
    → procura core/init.lua   (só se .luac não existir)
```

Isso significa que você pode ter ambos os arquivos — o `.luac` sempre tem prioridade.

## Workflow de desenvolvimento

```
1. Edite os .lua normalmente
2. Teste com os .lua (sem compilar)
3. Antes do deploy: .\compile_core.ps1
4. Copie os .luac para o servidor de produção
5. Remova os .lua do servidor de produção
```

## Recompilar após mudanças

Sempre que modificar `core/hooks.lua`, `core/hotreload.lua` ou `core/init.lua`:

```powershell
.\compile_core.ps1
```

Depois reinicie o servidor ou use `/reload all` (se o `.lua` ainda estiver presente para o reload funcionar).

## Verificar integridade

```powershell
# Verificar se os .luac existem e são recentes
Get-ChildItem "gm-nexorix/lua/core/*.luac" | Select-Object Name, LastWriteTime, @{N='KB';E={[math]::Round($_.Length/1KB,1)}}
```

Saída esperada:
```
Name             KB    LastWriteTime
hooks.luac       3.7   07/05/2026 10:00:00
hotreload.luac   8.0   07/05/2026 10:00:00
init.luac        2.7   07/05/2026 10:00:00
```
