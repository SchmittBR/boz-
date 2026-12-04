# Privacidade

O Placar de Bozó foi feito para não coletar dados.

## Quais dados existem

- Nomes dos jogadores, digitados por quem usa o app.
- Pontuações e datas das partidas.
- Preferências de uso: texto maior, alto contraste, tela acesa e modo de visualização.

## Onde ficam

Tudo fica **somente no armazenamento local do navegador** (`localStorage`) do aparelho onde o app é usado.

- Não existe servidor, banco de dados, conta ou login.
- Não há analytics, cookies de rastreamento nem anúncios.
- Nada é enviado para o GitHub nem para terceiros. O repositório público contém apenas o código.

## Conexões de rede

O app faz apenas estas requisições:

| Destino | Motivo |
|---|---|
| `schmittbr.github.io` | Baixar os arquivos do próprio app |
| `fonts.googleapis.com`, `fonts.gstatic.com` | Baixar a fonte Rubik, só no primeiro acesso, depois fica em cache |

O Google pode registrar o endereço IP nas requisições da fonte, conforme a política dele. Para eliminar essa conexão, a fonte pode ser hospedada no próprio repositório.

## Compartilhamento

Os dados só saem do aparelho quando o usuário decide:

- **WhatsApp / Copiar resultado**: envia o placar da partida.
- **Exportar / Copiar backup**: gera um arquivo ou texto com jogadores e histórico. Guarde-o em local seguro.

## Apagar os dados

- Uma partida: **Histórico**, ícone de lixeira na partida.
- Todo o histórico: **Ajustes → Backup e compartilhamento → Apagar todo o histórico**.
- Um jogador: **Nova partida → Editar lista → ✕**.
- Tudo: remova o app da tela de início e apague os dados do site em **Ajustes do iPhone → Apps → Safari → Avançado → Dados dos Sites**.
