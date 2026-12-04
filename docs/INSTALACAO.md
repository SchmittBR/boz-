# Instalação

O Placar de Bozó é um app web instalável (PWA). Não passa pela App Store: ele é adicionado à tela de início direto pelo navegador.

**Endereço do app:** https://schmittbr.github.io/boz-/

## iPhone e iPad

1. Abra o endereço no **Safari**. Outros navegadores do iPhone podem não oferecer a instalação.
2. Toque no botão **Compartilhar**, o quadrado com a seta para cima.
3. Role e toque em **Adicionar à Tela de Início**.
4. Confirme o nome "Bozó" e toque em **Adicionar**.
5. Abra o app pelo novo ícone **uma vez com internet**, para ele guardar os arquivos no aparelho.

Pronto: a partir daí ele abre em tela cheia e funciona no modo avião.

> **Importante:** use sempre o ícone da tela de início. O histórico do app instalado é separado do histórico da página aberta no Safari.

## Android

1. Abra o endereço no **Chrome**.
2. Toque em **Instalar app**, no aviso que aparece, ou no menu ⋮ → **Adicionar à tela inicial**.
3. Abra uma vez com internet.

## Atualizações

Quando uma versão nova é publicada, o app baixa os arquivos novos na próxima vez que for aberto com internet. Se não aparecer na hora, feche o app por completo e abra de novo.

## Levar os dados para outro aparelho

1. No aparelho antigo, vá em **Ajustes → Backup e compartilhamento** e toque em **Exportar arquivo** ou **Copiar backup**.
2. No aparelho novo, abra a mesma tela e toque em **Importar arquivo** ou **Colar backup**.

A importação junta os dados: partidas repetidas não são duplicadas e jogadores novos são acrescentados à lista.

## Guardar no iCloud ou no Google Drive

Em **Ajustes → Backup e compartilhamento → Exportar arquivo**, o iPhone abre a tela de compartilhamento:

- **Salvar em Arquivos → iCloud Drive** guarda o backup no iCloud.
- **Drive** guarda no Google Drive, se o app estiver instalado.

## Compartilhar com outra pessoa

1. Exporte o arquivo e envie por **WhatsApp** ou **AirDrop**.
2. A outra pessoa abre o app dela e vai em **Ajustes → Backup e compartilhamento → Importar arquivo**.

As partidas se juntam às que ela já tem.

## Publicação no GitHub Pages

O repositório já está pronto para o GitHub Pages, sem build.

1. No GitHub, abra o repositório e vá em **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`. Toque em **Save**.
4. Em um ou dois minutos o app estará em `https://schmittbr.github.io/boz-/`.

O GitHub Pages gratuito exige que o repositório seja **público**. O repositório contém apenas o código do app; nenhum dado de jogadores é publicado (veja [Privacidade](PRIVACIDADE.md)).

## Solução de problemas

| Problema | O que fazer |
|---|---|
| Não aparece "Adicionar à Tela de Início" | Confirme que está no Safari, e não dentro de outro app como WhatsApp ou Instagram. Abra o link direto no Safari. |
| O app não abre sem internet | Abra uma vez com internet pelo ícone e espere carregar por completo. |
| O histórico sumiu | Os dados de sites do Safari podem ter sido apagados. Restaure pelo último backup. |
| A tela continua apagando | Ative em **Ajustes → Preferências → Manter a tela acesa**. Exige iOS 16.4 ou mais novo e o app instalado. |
