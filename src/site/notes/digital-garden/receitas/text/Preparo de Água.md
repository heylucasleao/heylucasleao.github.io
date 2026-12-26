---
{"dg-publish":true,"permalink":"/digital-garden/receitas/text/preparo-de-agua/","dg-note-properties":{}}
---

# Preparo de Água

Em [[digital-garden/receitas/text/Água\|Água]], falei de dureza, alcalinidade e do efeito que esses parâmetros podem ter na xícara. Aqui mostro como uso esses valores para escolher a proporção de duas águas minerais e ajustar a mistura para os meus cafés. Na calculadora, GH é a dureza total e KH representa a alcalinidade. Ambos são expressos em ppm equivalentes de CaCO₃, aproximadamente mg/L como CaCO₃.

## Dois jeitos de preparar a água

- **Remineralizar do zero.** Parta de água destilada, de osmose reversa ou deionizada e adicione os sais necessários para chegar à composição desejada.
- **Misturar duas águas minerais.** Use a composição de cada água como ponto de partida. Depois de calcular o que a mistura já fornece, complemente a dureza ou a alcalinidade, se necessário. Foi esse o caminho que escolhi para aproveitar as águas disponíveis na minha região.

Para preparar as soluções-mãe e dosar os sais, recomendo este [guia do Clube do Café](https://forum.clubedocafe.net/topic/10243-diy-%C3%A1gua-para-caf%C3%A9/#comment-239199).

## O perfil que busco

Para filtrados delicados e torras claras, prefiro uma dureza maior que a alcalinidade. Com pouco tampão, a acidez costuma aparecer mais nos meus preparos. Gosto da nitidez das notas florais e da sensação mais leve na boca. Para espresso, prefiro uma xícara mais equilibrada e com acidez menos evidente. Nesse caso, costumo usar uma alcalinidade mais alta e, em algumas receitas, cloreto de magnésio para ajustar a dureza.

As [receitas para filtrados](https://docs.google.com/spreadsheets/d/e/2PACX-1vSlvN6mj2sZ-r0pD1Ukcf725hb56GtaF_qkdKBfp4ev_9w_U2BpN99ZORk6YRjJYjwIuvfxhrswGagl/pubhtml) servem de ponto de partida. Você pode [baixar a calculadora](https://docs.google.com/spreadsheets/d/e/2PACX-1vSlvN6mj2sZ-r0pD1Ukcf725hb56GtaF_qkdKBfp4ev_9w_U2BpN99ZORk6YRjJYjwIuvfxhrswGagl/pub?output=xlsx) e adaptar a composição às águas da sua região.

## Como calcular a proporção da mistura

Chame de $p$ a fração do volume que vem da água A. A água B completa o volume com a fração $1-p$. Se $p=0{,}20$, por exemplo, a mistura leva 20% de A e 80% de B.

Antes de adicionar sais, o GH e o KH da mistura são médias ponderadas pelo volume. A planilha chama esses valores de **GH nativo** e **KH nativo**.

$$
GH_{\text{mistura}} = p\,GH_A + (1-p)\,GH_B
\qquad
KH_{\text{mistura}} = p\,KH_A + (1-p)\,KH_B
$$

### 1. Tamponamento da mistura

Na aba [Bright / Floral KH 11,6](https://docs.google.com/spreadsheets/d/1AveHodjrxSw8Yw6jS9rBhIhb_pCacikjmoGDFecPuvY/edit?gid=1617039962#gid=1617039962), a dose preferencial de solução-mãe tampão é $d=0{,}20$ mL por litro de água. Se $k$ é o aumento estimado de KH que 1 mL dessa solução produz em 1 L de água, a dose preferencial acrescenta $\Delta KH_{\text{tampão}} = d\,k$ ao KH. Esse delta é a contribuição da solução-mãe para a alcalinidade da mistura.

Substituindo esse valor na média ponderada e isolando $p$, chegamos à proporção calculada a partir do KH.

$$
p_{\text{ideal}} =
\frac{KH_{\text{alvo}} - \Delta KH_{\text{tampão}} - KH_B}{KH_A - KH_B}
$$

A proporção ideal de água A é o KH alvo menos as contribuições da solução-mãe e da água B, com esse resultado dividido pela diferença de alcalinidade entre A e B.

Quando as duas águas têm praticamente o mesmo KH, a calculadora parte de 20% de A e depois aplica o limite de dureza.

### 2. Limite de dureza

A fração de A precisa ficar entre 0 e 1. A calculadora também procura manter $GH_{\text{mistura}} \le GH_{\text{alvo}}$, porque o sal de Epsom pode aumentar a dureza da mistura. Se as águas têm durezas diferentes, a fração em que a mistura iguala o GH alvo é

$$
p_{\text{limite}} = \frac{GH_{\text{alvo}} - GH_B}{GH_A - GH_B}.
$$

Se A é mais dura que B, esse valor funciona como teto para $p$. Se A é mais mole, funciona como piso. A planilha limita esse valor ao intervalo de 0 a 1 e ajusta $p_{\text{ideal}}$ ao intervalo resultante. Se as duas águas têm a mesma dureza, a proporção não altera o GH. Se ambas já passam do GH alvo, o alvo fica fora do alcance desse par. O mesmo vale para o KH se até a água de menor alcalinidade já estiver acima do alvo.

### 3. Conversão em volume

Para um lote de $V$ litros, meça $1000\,V\,p$ mL da água A e $1000\,V\,(1-p)$ mL da água B. Com a proporção definida, a calculadora refaz as médias e dosa o tampão pela diferença real entre o KH alvo e o KH nativo. Assim, a dose efetiva pode mudar se a proporção tiver sido limitada pelo GH.

$$
\Delta GH = \max(0, GH_{\text{alvo}} - GH_{\text{mistura}})
\qquad
V_{\text{tampão}} =
\frac{V\,\max(0, KH_{\text{alvo}} - KH_{\text{mistura}})}{k}
$$

O primeiro resultado é a dureza que falta e que, nessa receita, é suprida pelo sal de Epsom. O segundo já é o volume de solução tampão em mL.

### Exemplo com 5 L do perfil Bright / Floral

Com Águas da Prata (A) e Poços de Caldas (B), a aba calcula 20,03% de A e 79,97% de B. Para 5 L, isso dá aproximadamente 1.001,5 mL de A e 3.998,5 mL de B.

A mistura começa com GH 8,64 e KH 11,2*. A solução de Epsom acrescenta cerca de 21,36 ppm de GH, chegando a GH 30. A dose de 1,00 mL de tampão para o lote acrescenta cerca de 0,33 ppm de KH, chegando a KH estimado de 11,6. A razão final GH:KH é 2,59:1. Ela compara a dureza e a alcalinidade da água pronta, enquanto 20,03% e 79,97% são as frações usadas para preparar a mistura.
