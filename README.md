# Gate.io alavancagem: quantos X cada produto oferece, o que muda entre ETF 3L/3S, perpétuos e margem, e por que o ETF não serve para segurar posição

O Gate.io não tem um limite único de alavancagem. Tem três produtos com regras separadas: tokens ETF alavancados 3L e 3S, com 3x embutido; contratos perpétuos, onde o BTC aparece com até 100x e uma dúzia de outros ativos com 20x ou 50x nos anúncios da exchange; e negociação com margem, anunciada com até 3x nos comunicados de 2021. A escolha entre eles depende de duas coisas: por quanto tempo você pretende ficar posicionado e se aceita acompanhar margem, taxa de financiamento e liquidação.

Abaixo está o que cada produto faz, os números que a própria Gate publicou e as datas desses números, porque limite de alavancagem muda com o tempo e um dado de dois anos atrás não deve ser tratado como regra atual.

> **Para decidir rápido:** operação de curto prazo com direção definida pede contrato perpétuo; exposição de 3x por poucos dias sem gerenciar margem pede token ETF; emprestar moeda para vender descoberto ou ganhar juros como credor pede o mercado de margem. Nenhum dos três é indicado para quem não aceita perder o valor depositado.
> 👉 [criar conta na Gate e ver os produtos alavancados](https://bit.ly/GateVIP)

## As três rotas de alavancagem lado a lado

| Produto | Alavancagem máxima (data do anúncio) | Precisa depositar margem? | Como se paga | Para quem faz sentido | Entrada |
| --- | --- | --- | --- | --- | --- |
| ETF alavancado 3L / 3S | 3x embutido (listagem ALCH3L/ALCH3S, 29/04/2025) | Não | Taxa de administração diária; sem financiamento cobrado à parte | Exposição de curto prazo, mercado com tendência | [abrir conta](https://bit.ly/GateVIP) |
| Contrato perpétuo (margem em USDT ou em BTC) | 100x em BTC, 50x em ALPACA, 20x/50x em outros ativos (22/08/2024) | Sim | Taxas de negociação + taxa de financiamento periódica | Quem quer escolher o múltiplo e controlar a posição | [abrir conta](https://bit.ly/GateVIP) |
| Negociação com margem | 3x em ALICE/USDT e ALCX/USDT (25/03/2021) | Sim, com juros ao credor | Juros do empréstimo (3,65%–365% a.a. nos anúncios de 2021) | Quem quer vender descoberto ou emprestar moeda | [abrir conta](https://bit.ly/GateVIP) |

A tabela serve como mapa. Os detalhes que realmente decidem estão nas seções seguintes.

## ETF alavancado 3L e 3S: alavancagem sem margem

O ALCH3L (3x longo em ALCH) e o ALCH3S (3x vendido em ALCH) foram listados em 29 de abril de 2025, com valor líquido inicial de **1 USDT** por token e negociação aberta a partir das 08:00 UTC nos pares ALCH3L/USDT e ALCH3S/USDT.

Comprar ALCH3L dispensa depósito de margem. O token já carrega três vezes a variação do ativo e o rebalanceamento é automático: o produto ajusta a posição diariamente conforme o resultado, aumentando quando há lucro e reduzindo quando há prejuízo, para tentar manter o múltiplo de 3x. Você compra e vende como qualquer outro par na exchange.

A cobrança também é diferente. O ETF é gerido e protegido por hedge no mercado de perpétuos, e a plataforma desconta uma taxa de administração diária para cobrir a taxa de financiamento e as taxas de negociação geradas nesse mercado. Não existe cobrança de financiamento separada para quem compra o token, conforme o comunicado de 16 de novembro de 2020 que descreve a estrutura do produto.

## Rebalanceamento e desgaste: por que o ETF rende em tendência e sofre em mercado lateral

As regras publicadas em 16 de novembro de 2020 trazem os números de rebalanceamento daquele momento: quando a alavancagem em tempo real passa de 3x, um rebalanceamento irregular é acionado e a leva de volta a 2,3x. Além disso, todos os dias às 0:00 UTC+8 há um rebalanceamento programado se a alavancagem estiver abaixo de 1,8x ou acima de 3x, ou se o preço do ativo-base se mover de forma abrupta (mais de 1% no índice de contratos), também com ajuste para 2,3x. O anúncio de 2025 não repete esses valores, então trate-os como referência histórica do mecanismo, não como parâmetro atual confirmado.

O efeito prático desse ajuste aparece na aritmética. Imagine um ativo que cai 10% num dia e sobe 10% no dia seguinte. O ativo volta a 0,99 do preço inicial, uma perda de 1%. Um token 3x cai 30% no primeiro dia, e no segundo sobe 30% apenas sobre a base já reduzida: 0,70 × 1,30 = 0,91, ou seja, 9% de perda. O ETF saiu do mesmo movimento com nove vezes o prejuízo do ativo. Repetir esse ciclo algumas vezes destrói o valor do token mesmo com o preço do ativo de volta ao ponto de partida.

A própria Gate escreve que o ETF performa melhor em mercado de um lado só, porque usa lucro para aumentar posição e reduz posição nas perdas, e que **não é adequado para posição de longo prazo**, com desempenho ruim em mercado lateral por causa do rebalanceamento e do custo de manutenção. Se sua tese é de semanas ou meses, o ETF trabalha contra você.

## Contratos perpétuos: 50x no ALPACA, 100x no BTC

O ALPACA/USDT foi listado em 22 de agosto de 2024 com suporte a até **50x** de alavancagem, taxa de financiamento liquidada a cada 4 horas e teto de ±2% nessa taxa. O mesmo comunicado informa BTC com até 100x e ETH, EOS, LTC, BCH, BSV e outros ativos com alavancagem alta de 20x ou 50x. Limites são definidos contrato por contrato e mudam, então confira a especificação do par antes de abrir posição.

Existem dois tipos de conta, separadas pelo tipo de margem:

- **Margem em USDT:** você transfere USDT para a conta de perpétuos em USDT e o lucro ou prejuízo é liquidado em USDT. Como a garantia e a liquidação usam stablecoin, a variação do BTC não contamina o resultado. O anúncio de 2024 descreve esse mercado como mais adequado a iniciantes.
- **Margem em BTC:** você transfere BTC para a conta de perpétuos em BTC e o resultado também é liquidado em BTC, o que soma a volatilidade do BTC ao resultado da operação.

Para liquidação, a Gate usa índices compostos de várias exchanges como referência de marcação, o que reduz liquidações desnecessárias causadas por distorções de preço em um book com pouca liquidez. O fundo de seguro da exchange acumulava mais de **1000 BTC** em agosto de 2024 para cobrir perdas em liquidações. O mesmo comunicado menciona uma conta de demonstração para treinar sem risco antes de usar dinheiro real, e essa é a forma mais barata de entender o comportamento de uma posição com 50x.

## Margem: 3x para vender descoberto e juros definidos entre usuários

A negociação com margem é o produto mais antigo dos três e o de limite mais baixo nos anúncios disponíveis. ALICE/USDT e ALCX/USDT aparecem com até **3x**. Com margem você pode emprestar ALICE para vender descoberto ou emprestar USDT para comprar, e o comunicado de 25 de março de 2021 deixa claro que o mercado de empréstimos é peer-to-peer: todas as operações acontecem entre usuários, e a Gate não participa emprestando ou tomando emprestado.

Isso muda a lógica de custo. Quem opera paga juros a quem empresta, e a faixa anunciada em 2021 para ALICE foi de 3,65% a 365% ao ano, dependendo da demanda. Quem tem a moeda parada pode colocá-la para empréstimo e receber esses juros. Em 6 de janeiro de 2025 a lista de ativos emprestáveis foi ampliada com TAOCAT, BIO, SWARMS, ALCH e ELIZASOL, incluindo pares de margem isolada como TAOCAT/USDT.

A distinção entre margem isolada e cruzada importa mais aqui do que em qualquer outro produto. Na isolada, a garantia e a liquidez ficam restritas àquela posição, e a perda máxima é o saldo alocado. Na cruzada, o saldo total da conta serve de garantia para todas as posições, o que segura uma operação ruim por mais tempo e ao mesmo tempo permite que ela consuma o restante da conta.

## Onde as perdas costumam aparecer

Com 100x, uma oscilação de 1% contra a posição já consome a margem. Com 50x, 2%. Isso não é detalhe teórico: é a distância entre o preço de entrada e o preço de liquidação, e ela diminui conforme você aumenta o múltiplo.

A taxa de financiamento é cobrada em intervalos fixos e se acumula enquanto a posição existe. No ALPACA/USDT o intervalo é de 4 horas, com teto de ±2%, e posições mantidas por dias podem custar mais do que a expectativa de ganho inicial. O mesmo vale para os juros do empréstimo na margem, que correm por hora ou por dia conforme o contrato de empréstimo aceito.

No ETF, a perda vem do rebalanceamento em mercado lateral, não de liquidação, porque não há margem a ser chamada. O token pode simplesmente derreter enquanto o ativo-base fica no mesmo lugar.

Vale conferir também se a conta está em modo isolado ou cruzado antes de abrir posição. É essa configuração, e não apenas o múltiplo escolhido, que define o tamanho real do risco.

👉 [abrir conta na Gate e conferir os contratos perpétuos com margem em USDT](https://bit.ly/GateVIP)

## Perguntas frequentes

**Qual é a alavancagem máxima no Gate.io?**
Depende do produto. Em contrato perpétuo, o anúncio de 22 de agosto de 2024 informa até 100x em BTC e 50x em ALPACA/USDT, com uma dúzia de outros ativos em 20x ou 50x. Nos tokens ETF alavancados, o múltiplo embutido é 3x. Na negociação com margem, os anúncios de 2021 mostram 3x para ALICE/USDT e ALCX/USDT. Cada contrato tem sua própria especificação, e ela deve ser consultada antes da operação.

**Preciso depositar margem para comprar um token ETF alavancado?**
Não. O token já carrega a alavancagem e o rebalanceamento é automático. Você compra e vende o par, e o custo aparece como taxa de administração diária, sem financiamento cobrado separadamente.

**Posso deixar um ETF 3L na carteira por meses?**
A orientação publicada pela própria Gate é que o produto não é adequado para posição de longo prazo, por causa do rebalanceamento e do custo de manutenção. Em mercado lateral, o token pode perder valor mesmo com o ativo-base voltando ao preço de partida.

**Por que o ETF rende bem em tendência e mal em lateralização?**
Porque o rebalanceamento transforma lucro em posição maior e prejuízo em posição menor. Numa tendência consistente isso acelera o ganho; num vaivém, cada ajuste trava a perda e reduz a base de recuperação.

**A negociação com margem é a mesma coisa que contrato perpétuo?**
Não. No perpétuo você opera um contrato com múltiplo escolhido e taxa de financiamento. Na margem você toma emprestado um ativo ou stablecoin de outro usuário, paga juros e opera à vista com essa garantia. Os limites também diferem: 3x nos pares de margem citados, contra 20x a 100x nos perpétuos.

👉 [criar conta para acessar o mercado de margem e empréstimos](https://bit.ly/GateVIP)

## Como escolher em dois minutos

Se você tem uma leitura de direção para as próximas horas ou dias e quer definir o múltiplo, o contrato perpétuo com margem em USDT é o caminho com mais controle: você escolhe a alavancagem, vê o preço de liquidação e pode reduzir a posição a qualquer momento. Comece com 5x ou 10x e uma distância confortável até a liquidação, não com o máximo que o par permite.

Se quer exposição de 3x sem acompanhar margem nem risco de chamada, e sua tese dura poucos dias, o ETF 3L ou 3S resolve. Aceite que o vaivém do preço corrói o token e que ele não foi desenhado para ficar parado na carteira.

Se o objetivo é vender uma moeda que você não tem, ou ganhar juros emprestando a que você já tem, o mercado de margem é o único dos três que faz isso, com 3x de limite e juros acertados entre as partes.

Antes de confirmar qualquer ordem, confira três coisas na página do contrato: o limite de alavancagem daquele par específico, o intervalo da taxa de financiamento e se a conta está em modo isolado ou cruzado.

👉 [começar pela conta na Gate e escolher o produto depois](https://bit.ly/GateVIP)
