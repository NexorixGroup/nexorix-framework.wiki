# Nexorix Framework — Wiki

Bem-vindo à documentação oficial do **Nexorix Framework**, um framework completo para criação de modes usando 100% **Lua 5.4**, sem necessidade de Pawn.

---

## Navegação

| Página | Descrição |
|---|---|
| [Início Rápido](Inicio-Rapido) | Como configurar e rodar o servidor |
| [Estrutura do Projeto](Estrutura-do-Projeto) | Organização de pastas e arquivos |
| [Sistema de Hooks](Sistema-de-Hooks) | Como criar sistemas modulares |
| [API Lua — Player](API-Player) | Funções de jogador |
| [API Lua — Veículo](API-Veiculo) | Funções de veículo |
| [API Lua — Mundo](API-Mundo) | Objetos, pickups, textdraws, gangzones |
| [API Lua — Banco de Dados](API-Banco-de-Dados) | SQLite nativo |
| [API Lua — Timers](API-Timers) | Timers e callbacks |
| [Bot Discord](Bot-Discord) | Integração Discord nativa |
| [Hot Reload](Hot-Reload) | Atualização de scripts em tempo real |
| [Anti-Cheat](Anti-Cheat) | Sistema de proteção |
| [Bytecode — Proteção do Core](Bytecode) | Compilação para .luac |
| [Callbacks Disponíveis](Callbacks) | Lista de todos os callbacks |
| [Configuração](Configuracao) | config.json explicado |

---

## O que é o Nexorix Framework?

O Nexorix é um **servidor customizado** com um componente Lua embutido que expõe toda a API do servidor para scripts Lua. Isso significa:

- ✅ Crie modes completos **sem escrever Pawn**
- ✅ Sistema de **hooks modular** — múltiplos sistemas no mesmo callback
- ✅ **Bot Discord nativo** com Gateway WebSocket
- ✅ **Hot Reload** — atualize scripts sem reiniciar
- ✅ **SQLite** embutido com API simples
- ✅ Core protegido em **bytecode**
- ✅ Suporte a **Windows** (.dll) e **Linux** (.so)

---

## Versão

| Componente | Versão |
|---|---|
| Nexorix Framework | 1.0.0 |
| Servidor | Nexorix 1.5.8 |
| Lua | 5.4 |
| SQLite | 3.36 |
