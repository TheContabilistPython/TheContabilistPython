<a href="https://www.outofyourleague.com.br"><img src="img/banner.png" alt="Out of Your League" width="100%"></a>

<h3 align="center">O Brasileirão em dados, atualizado a cada rodada</h3>

<p align="center">
  <a href="https://www.outofyourleague.com.br"><b>outofyourleague.com.br</b></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/ooyl_br">@ooyl_br</a>
  &nbsp;·&nbsp;
  em português, inglês e espanhol
</p>

Olá, sou o Eduardo, contador e economista formado pela UFSC, de Florianópolis. O **Out of Your
League** é o meu projeto de dados de futebol. Ele cobre as Séries A e B de 2026 partida a partida,
com um modelo que simula o resto da temporada e diz a chance de cada time ser campeão, se
classificar ou cair.

<table>
  <tr>
    <td width="50%"><a href="https://www.outofyourleague.com.br/serie-a/#simulador"><img src="img/simulador.png" alt="Simulador do resto da temporada da Série A"></a></td>
    <td width="50%"><a href="https://www.outofyourleague.com.br/serie-a/#partida/15235572/shotmap"><img src="img/shotmap.png" alt="Shotmap de Flamengo 0 x 3 Palmeiras"></a></td>
  </tr>
  <tr>
    <td align="center"><sub>Chances de título, G4, G6 e rebaixamento em 10 mil temporadas simuladas</sub></td>
    <td align="center"><sub>Shotmap de cada jogo: o tamanho do círculo é o xG da finalização</sub></td>
  </tr>
</table>

## O que tem no site

| Seção | O que mostra |
|---|---|
| **[Simulador](https://www.outofyourleague.com.br/serie-a/#simulador)** | Chance de título, Libertadores, acesso e rebaixamento de cada time. Dá para preencher os jogos que faltam com o seu palpite e simular rodada a rodada. |
| **[Partidas](https://www.outofyourleague.com.br/serie-a/#partidas)** | Placar, xG, escalações, shotmap e gols de cada jogo, e o palpite do modelo para as próximas rodadas. |
| **Times e jogadores** | Tabela com xG, artilharia, notas, escalação mais usada, estatísticas por 90 minutos e distância percorrida. |
| **Arbitragem e VAR** | Quanto o VAR mudou a favor e contra cada time, árbitros comparados lado a lado e previsão de cartões. |
| **[Scouting](https://www.outofyourleague.com.br/scouting/)** | Ranking por posição e função em percentis, jovens, comparação de jogadores e montagem de seleção. |
| **[Draft](https://www.outofyourleague.com.br/draft/)** | Monte um time com cartas dos jogadores, dentro de um orçamento, e jogue uma Copa simulada. |

## Como a previsão funciona

- **Gols como Poisson, com a correção de Dixon-Coles.** Dois Poisson independentes subestimam
  placares como 0-0 e 1-1, e a correção ajusta isso.
- **Força de ataque e defesa de cada time pelo xG e pelos gols** (75% xG), descontando a força
  dos adversários enfrentados.
- **Jogos recentes pesam mais:** o peso de uma partida cai pela metade a cada 90 dias.
- **10 mil temporadas sorteadas** a cada atualização. O placar de cada jogo que falta é sorteado,
  e a tabela final de cada temporada vira as chances.
- **Um segundo modelo como contraprova:** um rating no estilo Elo, com uma nota em casa e outra
  fora para cada time. No teste com as rodadas já disputadas, os dois erraram o mesmo tanto, e a
  média dos dois errou um pouco menos, por uma diferença pequena o bastante para ser acaso. O site
  mostra isso em vez de esconder.

## Como é feito

```text
SofaScore ─► coleta partida a partida ─► modelo e simulação ─► painel local para conferir
          ─► publicar.py gera os JSON ─► GitHub Pages (HTML, CSS e JavaScript, sem servidor)
```

| Página | Repositório |
|---|---|
| Início | [TheContabilistPython.github.io](https://github.com/TheContabilistPython/TheContabilistPython.github.io) |
| Série A | [serie-a](https://github.com/TheContabilistPython/serie-a) |
| Série B | [serie-b](https://github.com/TheContabilistPython/serie-b) |
| Scouting | [scouting](https://github.com/TheContabilistPython/scouting) |
| Draft | [draft](https://github.com/TheContabilistPython/draft) |

## O que vem agora

- **Premier League e La Liga 26/27**, já anunciadas na página inicial.
- **Fator casa por liga.** O mando de campo pesa mais no Brasileirão, com viagens de dimensão
  continental, do que na Premier League? A ideia é comparar um fator casa único com um por liga,
  pelo log-loss fora da amostra.

## Fora do futebol

Sou contador e economista. No trabalho, desenvolvo a plataforma interna de um escritório
contábil: conciliação bancária automática, robôs fiscais e um assistente de IA que consulta o
sistema contábil. Esse código é privado.

**Ferramentas:** Python · pandas · statsmodels · JavaScript · HTML/CSS · FastAPI · React · SQL

<!-- Quando tiver o LinkedIn, troque esta linha por:
[LinkedIn](https://www.linkedin.com/in/SEU-USUARIO) -->
