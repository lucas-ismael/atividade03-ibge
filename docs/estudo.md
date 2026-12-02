# Roteiro de estudo · Atividade 03

## Ordem para entender o código

1. Abra `src/main.c` e acompanhe o `main`. O argumento escolhe uma questão. Sem número, o programa executa todas.
2. Leia `distanciaKm` em `municipios.c`. As coordenadas chegam em graus. A função converte para radianos antes de chamar seno e cosseno.
3. Leia `dezMaisProximos`. O par guarda o índice da cidade e sua distância. A inserção direta desloca os pares maiores uma posição para a direita até abrir espaço para o atual.
4. Em `cidadesNoRaio`, acompanhe o `&&`. A cidade só entra na interseção se respeitar os dois limites de 100 km.
5. Em `rotaRN`, desenhe uma fila e um vetor `anterior`. A busca marca a cidade ao colocá-la na fila. Assim cada uma entra uma única vez. Para encontrar a rota, siga os antecessores do destino até a origem e inverta a sequência.
6. Em `dijkstra`, a cada iteração é escolhida a cidade ainda não visitada com menor distância acumulada. A atualização testa se o caminho pelo vértice atual melhora o custo do vizinho. A matriz guarda pesos simétricos e o limite de 30 km seleciona as arestas que podem ser usadas.
7. Em `maisVizinhos`, acompanhe o laço com `j = i + 1`. O par gera uma única aresta, que aumenta o grau dos dois extremos. Um vetor guarda o máximo por UF e uma segunda passagem imprime todos os empatados.
8. Em `src/caixeiro_viajante.c`, acompanhe `caminho`, `visitado` e `melhorCaminho`. A busca escolhe uma próxima cidade, marca, chama a própria função e desmarca ao voltar. Ao completar 19 cidades, soma o trecho de volta até Acari.

## Como explicar a poda da questão 8

Primeiro, a escolha repetida do vizinho mais próximo produz um circuito inicial válido. O custo desse circuito vira o melhor custo conhecido. A busca recursiva tenta outras ordens.

Em um caminho parcial, cada cidade ainda não visitada precisa de duas arestas futuras. A última cidade do caminho e Acari precisam de uma cada. A busca soma os menores pesos que poderiam atender a esses graus e divide por dois, porque cada aresta aparece pelos dois extremos. Isso dá um limite inferior para o custo que falta. Se até esse limite ultrapassar o melhor circuito encontrado, aquele caminho parcial pode ser descartado.

## Perguntas para praticar

Tente responder em voz alta antes de abrir a resposta. Para conferir um resultado, execute a questão isoladamente, por exemplo `./build/atividade --offline 6`.

### Dados e distância geográfica

<details>
<summary>O que muda quando executamos o programa com <code>--offline</code>?</summary>

Nas questões 1 a 7, os dados vêm de `dados/municipios.csv`. No modo online, o programa usa a biblioteca do IBGE e pode reaproveitar consultas já salvas. Na questão 8, os dois modos usam as mesmas 19 coordenadas da tabela do enunciado.

</details>

<details>
<summary>Q1. Como <code>distanciaKm</code> chega aos 135,86 km entre Pau dos Ferros e Mossoró?</summary>

A função converte os ângulos de graus para radianos, porque `sin` e `cos` em C trabalham em radianos. Com Haversine, calcula o ângulo entre os pontos e o multiplica pelo raio terrestre de 6.371 km. O resultado mede o arco na superfície. Uma viagem de carro depende das estradas.

</details>

<details>
<summary>Q1. Por que existe um <code>if (h > 1.0)</code> antes da raiz quadrada?</summary>

Pela fórmula, `h` fica entre zero e um. Um arredondamento de ponto flutuante pode deixá-lo ligeiramente acima de um. Ajustá-lo para um evita calcular `sqrt(1.0 - h)` com argumento negativo.

</details>

### Ranking e filtros

<details>
<summary>Q2. Como o programa mantém a distância associada à cidade durante a ordenação?</summary>

Cada elemento de `MunicipioDistancia` guarda o índice do município e sua distância até Pau dos Ferros. A inserção direta desloca o par inteiro. A origem fica de fora, e o programa imprime os dez primeiros. Francisco Dantas ocupa o primeiro lugar, a 9,38 km.

</details>

<details>
<summary>Q2. Se duas cidades tiverem exatamente a mesma distância, qual aparece primeiro?</summary>

A que entrou primeiro no ranking. O `while` só desloca um elemento se a distância dele for estritamente maior (`>`). Duas distâncias que parecem iguais na tela ainda podem diferir antes do arredondamento para duas casas.

</details>

<details>
<summary>Q3. O que mudaria se trocássemos <code>&amp;&amp;</code> por <code>||</code> no filtro de 100 km?</summary>

Com `&&`, as duas distâncias precisam ser de até 100 km. Apodi entra porque está a 75,67 km de Mossoró e a 61,85 km de Pau dos Ferros. Com `||`, bastaria atender a um dos limites. O conjunto passaria da interseção para a união dos dois raios. O filtro original encontra oito municípios do RN.

</details>

### Busca de rotas

<details>
<summary>Q5. Quando uma distância na matriz representa uma ligação que a BFS pode percorrer?</summary>

Em `rotaRN`, o laço considera um município ainda não visitado quando o peso é de até 20 km. `preencherMatriz` grava a mesma distância em `[i][j]` e `[j][i]`, então a ligação vale nos dois sentidos. A matriz também guarda distâncias maiores, que a BFS ignora.

</details>

<details>
<summary>Q5. Por que marcar o município como visitado ao colocá-lo na fila?</summary>

Dois municípios da mesma camada podem alcançar o mesmo vizinho. Marcá-lo na entrada evita enfileirá-lo duas vezes e preserva o primeiro antecessor. Se a fila esvazia antes de alcançar Natal, a busca já examinou toda a parte do grafo alcançável a partir de Pau dos Ferros. Foi o que ocorreu com o limite de 20 km.

</details>

<details>
<summary>Q6. Por que usar Dijkstra se a BFS também encontra caminhos?</summary>

A fila da BFS explora por número de trechos. Dijkstra escolhe o município com menor distância acumulada, o que funciona aqui porque os pesos são não negativos. Por exemplo, um trecho direto de 28 km tem menos arestas que dois de 10 km, mas a segunda opção soma apenas 20 km.

</details>

<details>
<summary>Q6. Como o código consegue imprimir a rota e conferir o total de 391,06 km?</summary>

Quando passar pelo vértice atual melhora o custo de um vizinho, `dijkstra` atualiza o custo e guarda o atual em `anterior[vizinho]`. `mostrarCaminho` segue esses índices de João Pessoa até a origem e imprime na ordem inversa. São 18 trechos. Para conferir o total, use as distâncias antes do arredondamento da impressão.

</details>

<details>
<summary>Q6. Se nenhuma rota respeitasse os 30 km por trecho, como descobrir o menor limite necessário?</summary>

A segunda chamada de `dijkstra` permite todos os trechos e usa `fmax(custo[atual], trecho)` no lugar da soma. Assim, o custo de um caminho é seu trecho mais longo. Entre todos os caminhos, vence aquele cujo maior trecho é o menor possível. Na base do relatório, a primeira busca já encontrou rota.

</details>

### Vizinhos por estado

<details>
<summary>Q7. Por que <code>maisVizinhos</code> começa o segundo laço em <code>j = i + 1</code>?</summary>

Cada par entra uma única vez. Se a distância for de até 15 km, o código soma um ao grau de cada ponta. Isso evita comparar uma cidade consigo mesma ou contar novamente o par invertido. Para `n` municípios, são `n(n−1)/2` comparações, sem guardar uma matriz nacional.

</details>

<details>
<summary>Q7. Como aparecem vizinhos de outra UF e municípios empatados?</summary>

O código compara pares do Brasil inteiro. Quando as UFs diferem, também incrementa `deOutraUF` nas duas pontas. Depois calcula o grau máximo por UF e imprime todo município com grau igual a esse máximo. Luís Gomes tem oito vizinhos, três deles em outra UF.

</details>

### Circuito de Acari

<details>
<summary>Q8. Por que o circuito tem 19 trechos para visitar os outros 18 municípios?</summary>

Partindo de Acari, são 18 deslocamentos para chegar às outras 18 cidades e mais um para fechar o circuito. No caso-base, `buscarMelhorRota` soma `pesos[atual][0]`, a volta para Acari. O melhor circuito encontrado soma 993,81 km.

</details>

<details>
<summary>Q8. Escolher sempre a cidade mais próxima garante o circuito mínimo?</summary>

Essa escolha produz um primeiro circuito válido, que dá à busca um custo para tentar melhorar. A escolha mais barata agora pode deixar uma volta cara para o fim. Por isso `buscarMelhorRota` explora outras ordens e guarda o melhor circuito completo.

</details>

<details>
<summary>Q8. Por que a estimativa da poda divide a soma por dois?</summary>

Para fechar o circuito, cada cidade ainda não visitada precisa de duas ligações. Acari e a ponta atual precisam de uma cada, exceto no início, quando Acari precisa de duas. A função usa os menores pesos disponíveis para essas ligações e divide por dois porque cada aresta tem duas pontas. Se o custo já percorrido mais esse limite inferior supera o melhor circuito, esse ramo pode ser descartado.

</details>

<details>
<summary>Q8. O que aconteceria se retirássemos <code>visitado[cidade] = 0</code> depois da chamada recursiva?</summary>

Ao voltar de uma tentativa, a cidade continuaria marcada. A busca pularia ordens válidas em outros ramos e poderia perder o melhor circuito. Desmarcar desfaz apenas a escolha daquela chamada. A poda reduz o trabalho, mas no pior caso a busca ainda pode explorar um número fatorial de ordens.

</details>
