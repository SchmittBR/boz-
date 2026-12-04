# Changelog

Todas as mudanças relevantes deste projeto são registradas aqui.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [2.2.2] - 2026-12-04

### Alterado
- Os ícones do Full (3-3-3 e 5-5) e da Seguida (1-2-3 e 4-5) agora mostram os 5 dados em duas linhas, no mesmo padrão do General.
- Mais espaço entre o ícone e o nome da casa na Tabela.
- Cache do service worker atualizado para `bozo-v6`.

## [2.2.1] - 2026-12-03

### Corrigido
- Cinco dados iguais não contam mais como Quadrada. A Quadrada exige exatamente quatro iguais.

### Alterado
- A face 4 do dado agora tem pintas vermelhas, como nos dados tradicionais.
- Os ícones da Quadrada e do General mostram os dados em duas linhas.
- Ao tocar numa casa já marcada, no modo Vez ou na Tabela, o app pergunta antes se você quer editar ou voltar.
- Casas que valeriam 0 mostram "0" com "riscar" embaixo, sem empurrar o nome da casa.
- Cache do service worker atualizado para `bozo-v5`.

## [2.2.0] - 2026-12-03

### Adicionado
- Botão **Placar** no topo do modo Vez: classificação ao vivo com pontos, casas preenchidas, diferença para o líder e indicação de quem está na vez.
- Ícones de dados em cada casa, no modo Vez e na Tabela: a face do número nas casas de 1 a 6 e um grupo de dados nas casas de jogo.
- Aviso ao tentar marcar ponto para um jogador que não está na vez, com a opção de marcar para quem está na vez ou confirmar a marcação.

### Alterado
- No modo Vez, as casas já marcadas continuam visíveis e destacadas, com a pontuação e um ✓. Tocar nelas permite corrigir o valor.
- Cache do service worker atualizado para `bozo-v4`.

## [2.1.0] - 2026-12-03

### Adicionado
- Barra de navegação fixa na parte inferior, com as abas **Jogar**, **Histórico** e **Ajustes**.
- Indicador de partida em andamento na aba Jogar.
- Tela de **Histórico** com resumo (partidas, Generais e pontos), filtro por jogador e estatísticas individuais: vitórias, aproveitamento, média e melhor pontuação.
- Partidas do histórico agrupadas por dia (Hoje, Ontem, data).
- Compartilhamento de partidas antigas.
- Tela **Ajustes** com sub-telas: Regras da casa, Como jogar, Preferências e Backup e compartilhamento.
- Guia ilustrado **Como jogar**, com exemplos de dados para cada casa.
- Opção de tela inicial da partida (Vez ou Tabela) e opção de desligar a vibração.
- Botão para voltar às regras padrão.
- Opção de apagar todo o histórico, com confirmação.

### Alterado
- Opções de backup saíram do histórico e foram para **Ajustes → Backup e compartilhamento**.
- Regras da casa saíram do painel flutuante e ganharam tela própria, com botão de salvar que só ativa quando há mudança.
- Ações da partida (Desfazer, Vez/Tabela, Encerrar) ficam numa barra logo acima das abas.
- Cache do service worker atualizado para `bozo-v3`.

## [2.0.0] - 2026-12-03

### Adicionado
- Modo **Vez**: entrada dos 5 dados com cálculo automático de cada casa e destaque da melhor opção.
- Botão **De boca** para aplicar o bônus na entrada por dados.
- Barra de ações fixa na parte inferior: Desfazer, Vez/Tabela e Mais.
- Aviso com **Desfazer** por 5 segundos depois de cada marcação.
- Tabela completa e compacta com o celular deitado.
- **Desempate** configurável: menos casas riscadas, mais pontos nos jogos e desempate no dado.
- **Revanche**: nova partida com os mesmos jogadores, começando por quem venceu.
- **Recordes**: maior pontuação, mais Generais e maior sequência de vitórias.
- Compartilhamento do resultado pelo WhatsApp e cópia do texto.
- **Backup**: exportar e importar arquivo, copiar e colar texto, com mescla sem duplicar partidas.
- Opções de texto maior, alto contraste e tela sempre acesa.
- Vibração ao marcar, no Android e no iPhone com iOS 18+.
- Versão instalável e **offline** (PWA), com service worker, manifesto e ícones.

### Alterado
- O resultado da partida aparece no topo, acima da tabela.
- Casas de número sem dados mostram "0 · riscar" no modo Vez.

## [1.1.0] - 2026-12-03

### Adicionado
- Lista de jogadores salvos, com inclusão e exclusão.
- Escolha de quem joga cada partida.
- Ordenação dos jogadores com setas e sorteio da ordem.
- Explicação de cada casa, com exemplo, ao tocar no nome dela.

## [1.0.0] - 2026-12-03

### Adicionado
- Placar com as 10 casas do Bozó para até 8 jogadores.
- Passagem automática da vez e destaque do jogador atual.
- Jogadas de boca e General de boca vencendo na hora.
- Regras da casa configuráveis.
- Histórico de partidas e ranking de vitórias.

