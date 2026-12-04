<p align="center">
  <img src="icon-512.png" alt="Ícone do Placar de Bozó" width="112">
</p>

<h1 align="center">Placar de Bozó</h1>

<p align="center">
  Marcador de pontos para o jogo de dados <b>Bozó</b> (também chamado de <b>General</b>), feito para o celular,<br>
  com histórico de partidas, recordes e funcionamento <b>100% offline</b>.
</p>

<p align="center">
  <a href="https://schmittbr.github.io/boz-/"><b>Abrir o app</b></a> ·
  <a href="docs/INSTALACAO.md">Instalar no iPhone</a> ·
  <a href="docs/REGRAS.md">Regras do jogo</a> ·
  <a href="CHANGELOG.md">Novidades</a>
</p>

---

## Visão geral

O Placar de Bozó substitui o papel e a caneta na mesa de jogo. Ele é um **PWA** (Progressive Web App): abre no navegador, pode ser adicionado à tela de início do iPhone ou Android e, depois do primeiro acesso, funciona sem internet. Não tem cadastro, servidor nem anúncios. Todos os dados ficam no próprio aparelho.

## Funcionalidades

**Partida**
- Jogadores salvos: escolha quem joga em cada partida (de 1 a 8 jogadores).
- Ordem das jogadas ajustável, com setas, ou sorteada.
- **Modo Vez**: tela do jogador da vez. Você toca nos 5 dados que caíram e o app calcula quanto vale cada casa livre e destaca a melhor opção. As casas já marcadas ficam destacadas com a pontuação e podem ser corrigidas.
- **Placar** ao vivo no topo do modo Vez, com a classificação e a diferença para o líder.
- Ícones de dados em cada casa, para reconhecer de relance.
- Aviso ao marcar ponto para quem não está na vez.
- **Modo Tabela**: a planilha completa de todos os jogadores, para conferir ou corrigir qualquer casa.
- Com o celular deitado, a tabela aparece completa e compacta.
- "Desfazer" na barra inferior e num aviso de 5 segundos depois de cada jogada.
- Explicação de cada casa, com exemplo, ao tocar no nome dela.
- Jogadas "de boca" com bônus. O General de boca pode encerrar a partida na hora.

**Resultado**
- Critérios de desempate configuráveis (veja [Regras](docs/REGRAS.md#desempate)).
- **Revanche**: nova partida com os mesmos jogadores. Quem venceu começa.
- Resultado compartilhável pelo WhatsApp ou copiado.

**Navegação**
- Barra inferior fixa com três abas: **Jogar**, **Histórico** e **Ajustes**.
- Durante a partida, a aba Jogar vira **Partida** e ganha um indicador de jogo em andamento.

**Histórico**
- Tela própria, com o total de partidas, Generais e pontos.
- Filtro por jogador, com vitórias, aproveitamento, média e melhor pontuação.
- Ranking de vitórias, recordes (maior pontuação, mais Generais e maior sequência de vitórias) e partidas agrupadas por dia.
- Compartilhamento de qualquer partida antiga pelo WhatsApp ou copiada.

**Ajustes**
- **Regras da casa**: pontos das casas de jogo, bônus de boca e ordem do desempate.
- **Como jogar**: guia ilustrado das 10 casas, da jogada de boca e do desempate.
- **Preferências**: tela inicial da partida, tela acesa, vibração, texto maior e alto contraste.
- **Backup e compartilhamento**: exportar para iCloud Drive, Google Drive, WhatsApp ou AirDrop, copiar, importar, colar e apagar o histórico.

**Conforto**
- Texto maior e alto contraste.
- Tela sempre acesa durante a partida, onde o aparelho permitir.
- Vibração ao marcar, com suporte limitado no iPhone (veja [Limitações](#limitações-conhecidas)).
- Tema claro e escuro automáticos.

## Como usar

1. Abra **https://schmittbr.github.io/boz-/** no Safari.
2. Toque em **Compartilhar** e depois em **Adicionar à Tela de Início**.
3. Abra o app pelo ícone. Daqui em diante ele funciona sem internet.

O passo a passo completo, com Android e atualização, está em [docs/INSTALACAO.md](docs/INSTALACAO.md).

## Documentação

| Documento | Conteúdo |
|---|---|
| [Regras do jogo](docs/REGRAS.md) | Casas, pontuação, jogadas de boca e desempate |
| [Instalação](docs/INSTALACAO.md) | iPhone, Android, GitHub Pages e atualização |
| [Arquitetura](docs/ARQUITETURA.md) | Estrutura do código, dados, armazenamento e funcionamento offline |
| [Privacidade](docs/PRIVACIDADE.md) | Quais dados existem e onde ficam |
| [Contribuição](CONTRIBUTING.md) | Como rodar localmente, padrões e publicação |
| [Changelog](CHANGELOG.md) | Histórico de versões |

## Telas

```
Jogar ──────── Nova partida → Partida (Vez | Tabela) → Resultado
Histórico ──── Resumo · Filtro por jogador · Ranking · Recordes · Partidas
Ajustes ────── Regras da casa
               Como jogar
               Preferências
               Backup e compartilhamento
```

## Estrutura do repositório

```
.
├── index.html             # O app inteiro: HTML, CSS e JavaScript, sem dependências
├── sw.js                  # Service worker: cache para funcionar offline
├── manifest.webmanifest   # Nome, cores e ícones para instalação
├── icon-180.png           # Ícone da tela de início do iPhone
├── icon-512.png           # Ícone para Android e para a tela de abertura
├── .nojekyll              # Faz o GitHub Pages servir os arquivos sem processar
├── docs/                  # Documentação
└── .github/               # Modelos de issue
```

## Tecnologia

- HTML, CSS e JavaScript puros, num único arquivo, sem frameworks e sem etapa de build.
- `localStorage` para dados e preferências.
- Service Worker com estratégia *network-first* para o app e *cache-first* para as fontes.
- Fonte [Rubik](https://fonts.google.com/specimen/Rubik), via Google Fonts, guardada em cache para uso offline.

## Limitações conhecidas

- **Dados por aparelho**: jogadores e histórico ficam no navegador do aparelho e não sincronizam entre celulares. Use **Ajustes → Backup** para transferir.
- **Limpeza do Safari**: apagar os dados de sites do Safari apaga o histórico. Faça backup de vez em quando.
- **Vibração no iPhone**: o iOS não oferece vibração para páginas web. O app usa um recurso alternativo que funciona a partir do iOS 18.
- **Tela acesa**: depende do suporte do aparelho (iOS 16.4 ou mais novo, com o app instalado na tela de início).

## Licença

Ainda não há licença definida. Sem um arquivo `LICENSE`, todos os direitos ficam reservados ao autor.
