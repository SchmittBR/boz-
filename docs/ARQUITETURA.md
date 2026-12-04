# Arquitetura

## Princípios

- **Sem dependências e sem build.** O app inteiro está em `index.html`. Qualquer servidor estático o publica como está.
- **Offline primeiro.** Depois do primeiro acesso, nenhuma funcionalidade depende de rede.
- **Dados no aparelho.** Não há servidor, conta nem coleta de dados.
- **Mobile primeiro.** Áreas de toque de 44px ou mais, ações na parte inferior da tela, suporte a área segura do iPhone (`env(safe-area-inset-*)`).

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | Interface, estilos e lógica |
| `sw.js` | Service worker: instala o cache e responde offline |
| `manifest.webmanifest` | Metadados de instalação: nome, cores, ícones, modo `standalone` |
| `icon-180.png`, `icon-512.png` | Ícones |
| `.nojekyll` | Desliga o processamento Jekyll do GitHub Pages |

## Organização do `index.html`

O documento está dividido em seções, cada uma com seu `<style>` logo antes do HTML correspondente:

1. **Tokens e base**: variáveis de cor (`--felt`, `--ivory`, `--red`…), tema claro e escuro via `light-dark()`, classes `big` e `hc` para texto maior e alto contraste, e os ícones SVG (`<symbol>`).
2. **Tela Jogar** (`#s-jogar`): nova partida, modo Vez (`#vTurn`), modo Tabela (`#vTab`) e resultado (`#win`).
3. **Tela Histórico** (`#s-historico`): resumo, filtro por jogador, ranking, recordes e partidas.
4. **Tela Ajustes** (`#s-ajustes`) e suas sub-telas: `#s-regras`, `#s-guia`, `#s-preferencias` e `#s-backup`.
5. **Barras fixas**: abas (`.tabs`), ações da partida (`#acts`), aviso (`#toast`) e painel flutuante (`#sh`).
6. **Script**: um único bloco no fim do `<body>`.

### Navegação

Cada tela é uma `<section class="screen">`. A função `go(rota)` mostra uma e esconde as outras, marca a aba ativa e grava a rota no endereço (`#historico`, `#backup`…). Assim, recarregar a página volta para a mesma tela.

| Rota | Tela | Aba |
|---|---|---|
| `#jogar` | Nova partida ou partida em andamento | Jogar |
| `#historico` | Histórico | Histórico |
| `#ajustes` | Menu de ajustes | Ajustes |
| `#regras` | Regras da casa | Ajustes |
| `#guia` | Como jogar | Ajustes |
| `#preferencias` | Preferências | Ajustes |
| `#backup` | Backup e compartilhamento | Ajustes |

### Principais funções

| Função | Responsabilidade |
|---|---|
| `scoreDice(k, dados, boca)` | Calcula o valor de uma casa para 5 dados |
| `setCell(p, k, v)` | Marca uma casa, registra no log de desfazer e passa a vez |
| `undo()` | Desfaz a última marcação |
| `standings()` | Ordena os jogadores e aplica o desempate |
| `save(revanche)` | Grava a partida no histórico e, se pedido, inicia a revanche |
| `go(rota)` | Troca de tela e sincroniza abas e barra de ações |
| `renderTurn()`, `renderTab()`, `renderWin()`, `renderHist()` | Desenham a partida e o histórico a partir do estado |
| `renderRules()`, `renderGuide()`, `renderPrefs()`, `renderBackup()` | Desenham as telas de Ajustes |
| `persist()` | Grava os dados permanentes |
| `doImport(texto)` | Valida e mescla um backup |

A interface é sempre redesenhada a partir do estado (`G`, `DATA`, `pref`). Todo texto vindo de dados do usuário passa por `esc()` antes de entrar no HTML.

## Modelo de dados

### Dados permanentes (`DATA`)

```json
{
  "players": ["Ana", "Beto"],
  "cfg": {
    "full": 20, "seg": 30, "quad": 40, "gen": 50,
    "boca": 5,
    "genWins": true,
    "tb": [{ "k": "riscos", "on": true }, { "k": "jogos", "on": true }],
    "dado": true
  },
  "history": [
    {
      "d": 1764806400000,
      "sc": [{ "n": "Ana", "v": 161, "g": 1, "x": 0 }],
      "win": ["Ana"],
      "boca": false,
      "why": "Desempate: menos casas riscadas"
    }
  ]
}
```

| Campo | Significado |
|---|---|
| `history[].d` | Data e hora em milissegundos; também serve de identificador na importação |
| `sc[].v` | Pontuação final |
| `sc[].g` | 1 se o jogador marcou General na partida |
| `sc[].x` | Número de casas riscadas |
| `win` | Vencedor, ou vencedores em caso de empate não resolvido |

### Partida em andamento (`G`)

```json
{
  "p": ["Ana", "Beto"],
  "s": [{ "a3": 9, "full": 20, "a1": "X" }, {}],
  "t": 1,
  "log": [{ "p": 0, "k": "a3", "prev": null, "t": 0, "wb": null, "tb": null }],
  "winBoca": null,
  "tbWin": null,
  "start": 1764806400000
}
```

Cada casa guarda um número, ou `"X"` quando riscada. Chaves das casas: `a1`…`a6`, `full`, `seg`, `quad`, `gen`.

## Armazenamento

| Chave do `localStorage` | Conteúdo |
|---|---|
| `bozo-dados` | `DATA` |
| `bozo-partida` | Partida em andamento, que sobrevive ao fechamento do app |
| `bozo-sel` | Jogadores e ordem escolhidos para a próxima partida |
| `bozo-prefs` | Tela inicial da partida, texto maior, alto contraste, tela acesa, vibração |

Todo acesso ao `localStorage` está protegido por `try/catch`. Se o armazenamento falhar, o app continua funcionando na memória.

## Funcionamento offline

O `sw.js` usa um cache versionado (`bozo-vN`):

- **Instalação**: guarda `index.html`, o manifesto e os ícones.
- **Arquivos do app**: *network-first*. Com internet, busca a versão nova e atualiza o cache; sem internet, responde do cache.
- **Fontes do Google**: *cache-first*, guardadas no primeiro uso.
- **Ativação**: apaga caches de versões antigas.

> Ao publicar uma versão nova, **aumente a constante `V` em `sw.js`** (por exemplo, `bozo-v2` → `bozo-v3`) para os aparelhos descartarem o cache anterior.

## Formato de backup

O arquivo exportado é JSON:

```json
{ "app": "bozo", "v": 2, "history": [], "players": [], "cfg": {} }
```

Na importação, partidas com o mesmo `d` são ignoradas, jogadores novos são acrescentados e as regras são substituídas pelas do arquivo.

## Compatibilidade

| Recurso | iOS / Safari | Android / Chrome |
|---|---|---|
| Instalação e offline | iOS 11.3+ | Sim |
| `light-dark()` (tema automático) | iOS 17.5+ | Chrome 123+ |
| Tela acesa (Wake Lock) | iOS 16.4+, app instalado | Chrome 84+ |
| Vibração | iOS 18+ (recurso alternativo) | Sim (`navigator.vibrate`) |
| Exportar arquivo | Folha de compartilhamento | Download |
