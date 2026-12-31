<img src="racemind.png" width="96" alt="RaceMind">

# RaceMind

Engenheiro, spotter, pit wall e dashboards para o iRacing, dentro do SimHub.

**[Descarregar a última versão](../../releases/latest)** | [English](#english)

![Pit wall](imagens/pit-wall.png)

## O que faz
- **Spotter que fala português:** quem está ao teu lado, quem ataca, bandeiras, saída das boxes e gasolina. Quatro vozes à escolha: Tucker, Diogo, Goncalo e Mafalda.
- **Estratégia:** em que volta parar, planos A, B e C, em que lugar sais das boxes e até onde chegam os pneus e a gasolina. O plano só muda quando compensa, e diz-te porquê.
- **Reparar ou arrancar?** Depois de um toque, mede se os danos te custam andamento. Nas boxes, diz se a reparação opcional ainda compensa.
- **Perguntas ao engenheiro:** com uma tecla, pergunta pela gasolina, pelos pneus, pela posição ou por quem vem atrás.
- **Professor:** trabalha uma curva de cada vez e diz-te se resultou. Aprende onde deves travar com as tuas melhores passagens e, quando dá para medir, com o mais rápido da sessão num carro igual. De origem fala só nos treinos; se quiseres, fala também em corrida.
- **Overlays:** 16 janelas para cima do jogo, com contagem para a travagem, e outras 10 para a stream, com chat do Twitch.
- **Pit wall:** classificação, mapa, pneus, diferenças, estratégia e iRating estimado, numa página para outro ecrã ou tablet. O mapa mostra onde se ganham lugares e quanto custa passar em cada zona.
- **Relatório da corrida:** para onde foi o tempo contra o vencedor ou o rival que escolheres, e de onde vêm os teus incidentes.
- **Dashboards do volante** por tipo de carro, e um grande com o mapa ao vivo.
- **Stream Deck e luzes:** teclas para as boxes, para o engenheiro e para o carro. As luzes do volante e as lâmpadas Govee acompanham as bandeiras.
- **Volume** separado para o spotter e para o professor, também com botões do volante ou no Stream Deck.

## Overlays
Escolhes o que aparece, onde e quando: treino, qualificação ou corrida. Arrumas tudo no plugin, com o rato.

**Por cima do jogo**

![Overlays no jogo](imagens/overlays-jogo.png)

**Para a stream**, com um só endereço no OBS

![Overlays na stream](imagens/overlays-stream.png)

O iRacing tem de estar em janela sem margens. O chat do Twitch lê-se sem conta, e o PC só se liga ao Twitch enquanto o chat ou os alertas estiverem ligados.

## Dashboards
Escolhe um, ou deixa que ele mude com o carro que estás a conduzir.

| GT3 e GT4 | LMP2 e LMP3 |
|---|---|
| ![GT](imagens/gt.png) | ![LMP](imagens/lmp.png) |
| **GTP e hipercarros** | **Fórmulas** |
| ![GTP](imagens/gtp.png) | ![Fórmulas](imagens/formula.png) |
| **NASCAR e ovais** | **Turismos** |
| ![Ovais](imagens/oval.png) | ![Turismos](imagens/turismo.png) |

**XL, para ecrãs grandes, com o mapa ao vivo**

![XL](imagens/xl.png)

Na lista do SimHub, os nossos começam todos por **RaceMind**. Nos ecrãs USB, o SimHub 9.13.9 ou mais novo escolhe o tamanho certo. Num monitor, escolhes tu.

## Tudo numa página, dentro do SimHub
![Plugin](imagens/plugin.png)

As imagens são de demonstração, com nomes inventados.

## Instalar
1. Em [Releases](../../releases/latest), descarrega o `MuroDasBoxes.dll`.
2. Fecha o SimHub, copia o ficheiro para a pasta do SimHub e abre-o outra vez. Diz que sim ao plugin.
3. Na primeira vez espera uns minutos: o plugin vai buscar o resto sozinho.

As versões novas aparecem na página do plugin, com um botão para atualizar.

## Bom saber
- Só lê a telemetria. Nunca conduz nem mexe no volante, e só faz pedidos às boxes quando carregas numa tecla.
- O que aprende contigo fica no teu PC. Só sai se escolheres uma pasta partilhada com os teus amigos.
- O desgaste e a temperatura dos pneus são calculados, porque o iRacing só os mostra nas boxes. A conta melhora com as tuas sessões gravadas. O iRating também é uma estimativa.
- Os outros pilotos aparecem pelo número do carro. Podes ligar os nomes na página Início.
- É um projeto novo, ainda em testes. Se algo falhar, conta-nos em [Issues](../../issues).

---

## English
Race engineer, spotter, pit wall and dashboards for iRacing, inside SimHub.

- **Spotter:** cars alongside, attacks, flags, pit exit and fuel, spoken in English (Jack) or Portuguese (four voices).
- **Strategy:** which lap to stop, plans A, B and C, where you rejoin, how far tyres and fuel will go. The plan only changes when it pays off, and tells you why.
- **Repair or go:** after contact, measures whether damage is costing you pace, and in the pits tells you if optional repairs are still worth it.
- **Ask your engineer:** one key for fuel, tyres, position or the car behind.
- **Coach:** one corner at a time, and it tells you if it worked. Learns where to brake from your best passes and, when it can be measured, from the fastest driver in the same car. Practice only by default; you can turn it on for races. In English it is text only for now.
- **Overlays:** 16 windows on top of the game, with a braking countdown, and 10 more for streaming, with Twitch chat. Run iRacing in borderless window mode.
- **Pit wall:** standings, map, tyres, gaps, strategy and estimated iRating, on another screen or a tablet. The map shows where cars overtake and what it costs.
- **Race report:** where your time went against the winner or a rival, and where your incidents come from.
- **Wheel dashboards** for each type of car, plus a large one with a live map.
- **Stream Deck and lights:** keys for the pits, the engineer and the car. Wheel lights and Govee lamps follow the flags.
- **Volume** for the spotter and the coach separately, also with wheel buttons or on the Stream Deck.

### Install
1. Under [Releases](../../releases/latest), download `MuroDasBoxes.dll`.
2. Close SimHub, copy the file into the SimHub folder and open SimHub again. Say yes to the plugin.
3. The first time, wait a few minutes: the plugin fetches the rest by itself.

New versions show up in the plugin page, with an update button.

It only reads telemetry. It never drives or touches your wheel, and it only sends pit requests when you press a key. What it learns stays on your PC unless you choose a shared folder. Tyre wear, tyre temperature and iRating are estimates. Other drivers show as car numbers; you can turn names on. The screenshots are demos with made-up names. This is a new project, still being tested: report problems in [Issues](../../issues).

---

RaceMind é um projeto independente, sem ligação ao iRacing nem ao SimHub. / RaceMind is independent and not affiliated with iRacing or SimHub.

O motor é o Python (licença PSF) com o pyirsdk e o PyYAML (licença MIT). As licenças vão dentro do programa.
