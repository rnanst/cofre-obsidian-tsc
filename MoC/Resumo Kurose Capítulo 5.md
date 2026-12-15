---
tags:
  - geradoPorIA
  - computação/redes
criação: 2026-11-12
obsidianUIMode: preview
---
>[!ia] Texto gerado pelo DeepSeek

## 5.1 Introdução

Esta seção contextualiza o estudo do **plano de controle** da camada de rede, retomando as Figuras 4.2 e 4.3 do capítulo anterior. Nelas, vimos que a **tabela de repasse** (no repasse baseado em destino) e a **tabela de fluxo** (no repasse generalizado) são os principais elementos que ligam os planos de dados e de controle da camada de rede. Essas tabelas especificam o comportamento de repasse local de um roteador. No caso do repasse generalizado, as ações podem incluir, além do repasse para a porta de saída, o descarte do pacote, a replicação e/ou a reescrita de campos de cabeçalho das camadas 2, 3 ou 4.

O capítulo estuda como essas tabelas são calculadas, mantidas e instaladas. Há duas abordagens possíveis para o plano de controle:

- **Controle por roteador**: um algoritmo de roteamento é executado em todos os roteadores, sem exceção; tanto a função de repasse quanto a de roteamento estão contidas em cada roteador. Cada roteador possui um **componente de roteamento** que se comunica com seus equivalentes em outros roteadores para calcular os valores de sua tabela de repasse. Essa abordagem é usada na Internet há décadas, e os protocolos **OSPF** e **BGP** se baseiam nela.

- **Controle logicamente centralizado**: um **controlador logicamente centralizado** calcula e distribui as tabelas de repasse a serem usadas por todos os roteadores. A abstração **"combinação mais ação"** generalizada permite ao roteador realizar o repasse IP tradicional e um amplo conjunto de outras funções (compartilhamento de carga, firewall e **NAT** — tradução de endereços de rede), antes implementadas em **middleboxes** separadas.

O controlador interage com um **agente de controle (CA)** em cada roteador, usando um protocolo bem definido para configurar e gerenciar a tabela de fluxo. Em geral, o CA tem funcionalidade mínima: comunicar-se com o controlador e seguir seus comandos. Diferentemente dos algoritmos de roteamento do controle por roteador, os CAs não interagem diretamente uns com os outros e não participam ativamente do cálculo da tabela de repasse — uma diferença crítica entre as duas abordagens.

**Figura 5.1 — Controle por roteador:** os componentes individuais do algoritmo de roteamento interagem no plano de controle. A figura mostra vários roteadores; em cada um, um componente de algoritmo de roteamento (no plano de controle) troca informações com os demais e alimenta uma tabela de repasse (no plano de dados).

```mermaid
flowchart TB
	subgraph PC["Plano de controle"]
		A1[Algoritmo de roteamento] <--> A2[Algoritmo de roteamento]
		A2 <--> A3[Algoritmo de roteamento]
		A1 <--> A3
		A3 <--> A4[Algoritmo de roteamento]
	end
	subgraph PD["Plano de dados"]
		T1[Tabela de repasse]
		T4[Tabela de repasse] 
		T2[Tabela de repasse]
		T3[Tabela de repasse]
	end
	
	A1 --> T1
	A2 --> T2
	A3 --> T3
	A4 --> T4
```

**Figura 5.2 — Controle logicamente centralizado:** um controlador distinto, geralmente remoto, interage com os agentes de controle (CAs) locais. O controlador central (no plano de controle) envia comandos aos CAs presentes em cada roteador; cada CA, por sua vez, configura a tabela de repasse local (no plano de dados). Os CAs não trocam informações entre si.

```mermaid
flowchart TB
    C[Controlador de roteamento centralizado logicamente]
    subgraph PC["Plano de controle"]
        C
    end
    subgraph PD["Plano de dados"]
        R1[Roteador com CA + tabela de repasse]
        R2[Roteador com CA + tabela de repasse]
        R3[Roteador com CA + tabela de repasse]
        R4[Roteador com CA + tabela de repasse]
    end
    C <--> R1
    C <--> R2
    C <--> R3
    C <--> R4
```

Por **controle "logicamente centralizado"**, entende-se o serviço de controle de roteamento acessado como se fosse um único ponto de serviço central, ainda que provavelmente seja implementado por múltiplos servidores para tolerância a falhas e escalabilidade de desempenho. As **SDNs** (redes definidas por software) adotam essa ideia, abordagem cada vez mais usada em produção. Exemplos: a Google usa SDN para controlar os roteadores da rede de longa distância interna **B4**, que interconecta seus datacenters; a **SWAN** (Microsoft Research) usa um controlador logicamente centralizado para gerenciar roteamento e repasse entre uma rede de longa distância e uma rede de datacenters; grandes ISPs, como o **ActiveCore** da Comcast e o **Access 4.0** da Deutsche Telekom, integram SDNs ativamente às suas redes; e o controle SDN também é fundamental para as redes celulares 4G/5G. A AT&T observa que a SDN "não é uma visão, uma meta ou uma promessa. É uma realidade", prevendo que 75% de suas funções de rede serão totalmente virtualizadas e controladas por software. China Telecom e China Unicom usam SDNs dentro e entre seus datacenters.

**Resumo da seção:** o plano de controle decide *como* os pacotes são roteados fim a fim, enquanto o plano de dados executa o repasse. Há duas grandes abordagens — controle por roteador (distribuído, com algoritmos rodando em cada roteador, como em OSPF e BGP) e controle logicamente centralizado (um controlador calcula e distribui as tabelas, como nas SDNs) — e a escolha entre elas afeta diretamente a flexibilidade, a escalabilidade e a gestão da rede.

## 5.2 Algoritmos de Roteamento

Esta seção estuda os **algoritmos de roteamento**, cujo objetivo é determinar bons caminhos (rotas) entre remetentes e destinatários através da rede de roteadores. Em geral, um "bom" caminho é o de menor custo, mas preocupações do mundo real — como **políticas** (por exemplo, "o roteador x, de propriedade da organização Y, não deverá repassar pacotes originários da rede da organização Z") — também entram em jogo. Independentemente de o plano de controle adotar controle por roteador ou controle logicamente centralizado, deve sempre existir uma sequência definida de roteadores que um pacote atravessará entre origem e destino; por isso, os algoritmos de roteamento são um dos dez conceitos de rede fundamentais.

Um **grafo** $G = (N, E)$ é usado para formular problemas de roteamento: $N$ é o conjunto de nós e $E$ é a coleção de arestas, cada uma um par de nós. No contexto do roteamento da camada de rede, os nós representam **roteadores** (pontos onde são tomadas decisões de repasse) e as arestas representam os **enlaces físicos** entre eles. No BGP, os nós representam redes e as arestas representam a direção da conectividade (o **emparelhamento**) entre duas redes.

Cada aresta tem um **custo**, que pode refletir o tamanho físico do enlace (um enlace transoceânico pode custar mais que um terrestre curto), a velocidade do enlace ou o custo monetário associado. Para qualquer aresta $(x, y)$ em $E$, $c(x, y)$ é o custo da aresta entre os nós $x$ e $y$; se $(x, y)$ não pertence a $E$, $c(x, y) = \infty$. Consideram-se apenas **grafos não direcionados** (a aresta $(x, y)$ é a mesma que $(y, x)$ e $c(x, y) = c(y, x)$), embora os algoritmos possam ser estendidos para enlaces direcionados. Dizemos que $y$ é um **vizinho** de $x$ se $(x, y)$ pertence a $E$.

Um **caminho** em $G = (N, E)$ é uma sequência de nós $(x_1, x_2, ..., x_p)$ tal que cada par $(x_1, x_2), (x_2, x_3), ..., (x_{p-1}, x_p)$ é uma aresta em $E$. O **custo de um caminho** é a soma dos custos das arestas ao longo dele: $c(x_1, x_2) + c(x_2, x_3) + ... + c(x_{p-1}, x_p)$. Dados dois nós $x$ e $y$, geralmente há muitos caminhos entre eles, cada um com um custo; um ou mais desses é um **caminho de menor custo**. Na Figura 5.3, o caminho de menor custo entre $u$ e $w$ é $(u, x, y, w)$, com custo 3. Se todas as arestas tiverem o mesmo custo, o caminho de menor custo também é o **caminho mais curto** (menor número de enlaces).

**Figura 5.3 — Modelo abstrato de grafo de uma rede de computadores:** nós $u, v, w, x, y, z$ (roteadores) ligados por arestas com custos: $u$–$v$ = 2, $u$–$x$ = 1, $u$–$w$ = 5, $v$–$w$ = 3, $v$–$x$ = 2, $w$–$x$ = 3, $w$–$y$ = 1, $w$–$z$ = 5, $x$–$y$ = 1, $y$–$z$ = 2.

```mermaid
graph LR
    u((u)) ---|2| v((v))
    u ---|1| x((x))
    u ---|5| w((w))
    v ---|3| w
    v ---|2| x
    w ---|3| x
    w ---|1| y((y))
    w ---|5| z((z))
    x ---|1| y
    y ---|2| z
```

Uma maneira de classificar algoritmos de roteamento é como **centralizados** ou **descentralizados**:

- **Algoritmo de roteamento centralizado**: calcula o caminho de menor custo usando conhecimento completo e global da rede (conectividade entre todos os nós e todos os custos de enlaces), exigindo obter essas informações antes do cálculo. Pode rodar em um local (um controlador logicamente centralizado) ou replicado no componente de roteamento de cada roteador; a característica distintiva é a **informação global**. Algoritmos com informação global de estado são chamados **algoritmos de estado de enlace (LS)**.
- **Algoritmo de roteamento descentralizado**: o cálculo é iterativo e distribuído pelos roteadores; nenhum nó tem informação completa. Cada nó começa sabendo apenas os custos dos enlaces diretamente ligados a ele e, por meio de um processo iterativo de cálculo e troca de informações com vizinhos, calcula gradualmente o caminho de menor custo. O **algoritmo de vetor de distâncias (DV)** mantém um vetor de estimativas de custos (distâncias) de um nó até todos os outros; é mais natural para planos de controle em que roteadores interagem diretamente entre si.

Outras classificações: **estáticos** (rotas mudam muito devagar, muitas vezes por intervenção humana, como edição manual de custos) versus **dinâmicos** (rotas mudam conforme cargas de tráfego ou topologia; rodam periodicamente ou em reação a mudanças — mais sensíveis, mas suscetíveis a laços de roteamento e oscilação de rotas); e **sensíveis à carga** (custos variam dinamicamente com o congestionamento; antigos algoritmos da ARPAnet eram assim, mas trouxeram dificuldades) versus **insensíveis à carga** (os algoritmos usados hoje na Internet — RIP, OSPF e BGP — não refletem explicitamente o congestionamento atual no custo do enlace).

## 5.2.1 O algoritmo de roteamento de estado de enlace (LS)

Em um algoritmo de estado de enlace, a topologia da rede e todos os custos de enlace são conhecidos (disponíveis como dados). Na prática, cada nó transmite **pacotes de estado de enlace** a todos os outros nós, contendo as identidades e os custos dos enlaces ligados a ele — frequentemente via um algoritmo de **transmissão por difusão (flooding) de estado de enlace**, como no OSPF. O resultado é que todos os nós têm uma visão idêntica e completa da rede e podem rodar o algoritmo, calculando o mesmo conjunto de caminhos de menor custo.

O algoritmo apresentado é o **algoritmo de Dijkstra** (aparentado ao algoritmo de Prim), que calcula o caminho de menor custo entre um nó de origem $u$ e todos os outros nós. É iterativo: após a $k$-ésima iteração, conhece os caminhos de menor custo para $k$ destinos, e esses $k$ caminhos têm os $k$ menores custos. Notação:

- $D(v)$: custo do caminho de menor custo entre a origem e o destino $v$ até essa iteração.
- $p(v)$: nó anterior (vizinho de $v$) ao longo do caminho de menor custo corrente desde a origem até $v$.
- $N'$: subconjunto de nós; $v$ pertence a $N'$ se o caminho de menor custo entre a origem e $v$ for inequivocamente conhecido.

O algoritmo consiste em um passo de inicialização seguido por um loop executado uma vez por nó da rede. Ao final, terá calculado os caminhos mais curtos da origem $u$ até todos os outros nós.

### Algoritmo de estado de enlace para o nó de origem u

```
1  Inicialização:
2     N' = {u}
3     para todos os nós v
4        se v for um vizinho de u
5           então D(v) = c(u,v)
6           senão D(v) = ∞
7
8  Loop
9     encontre w não em N' tal que D(w) é um mínimo
10    adicione w a N'
11    atualize D(v) para cada vizinho v de w e não em N':
12       D(v) = min(D(v), D(w) + c(w,v))
13    /* o novo custo para v é o velho custo para v ou o custo do
14       menor caminho conhecido para w mais o custo de w para v */
15 até N' = N
```

**Exemplo (rede da Figura 5.3):** no estágio de inicialização, os caminhos mais conhecidos de $u$ até $v$, $x$ e $w$ são 2, 1 e 5; até $y$ e $z$ são infinito (não diretamente conectados). Na primeira iteração, $x$ tem o menor custo (1) e é adicionado a $N'$; atualiza-se $D(v)$ e $D(w)$ — o custo até $w$ via $x$ passa de 5 para 4, e o predecessor de $w$ passa a ser $x$; o custo até $y$ via $x$ passa a 2. Na segunda iteração, $v$ e $y$ têm custo 2 (empate decidido arbitrariamente em favor de $y$), e $y$ é adicionado. O processo continua até todos os nós entrarem em $N'$.

**Tabela 5.1 — Execução do algoritmo de estado de enlace na rede da Figura 5.3**

| Passo | $N'$ | $D(v), p(v)$ | $D(w), p(w)$ | $D(x), p(x)$ | $D(y), p(y)$ | $D(z), p(z)$ |
|---|---|---|---|---|---|---|
| 0 | u | 2, u | 5, u | 1, u | ∞ | ∞ |
| 1 | ux | 2, u | 4, x | — | 2, x | ∞ |
| 2 | uxy | 2, u | 3, y | — | — | 4, y |
| 3 | uxyv | — | 3, y | — | — | 4, y |
| 4 | uxyvw | — | — | — | — | 4, y |
| 5 | uxyvwz | — | — | — | — | — |

Quando o algoritmo termina, tem-se, para cada nó, seu predecessor ao longo do caminho de menor custo a partir da origem; com os predecessores, constrói-se o caminho inteiro até cada destino e, a partir dessas informações, a **tabela de repasse** do nó (armazenando, para cada destino, o nó do salto seguinte).

**Figura 5.4 — Caminhos de menor custo resultantes e tabela de repasse para o nó u:**

| Destino | Enlace |
|---|---|
| v | (u, v) |
| w | (u, x) |
| x | (u, x) |
| y | (u, x) |
| z | (u, x) |

```mermaid
graph LR
    u((u)) ---|2| v((v))
    u ---|1| x((x))
    x ---|1| y((y))
    y ---|1| w((w))
    y ---|2| z((z))
```

**Complexidade:** no pior caso, o número total de nós pesquisados em todas as iterações é $n(n + 1)/2$, ou seja, complexidade $O(n^2)$. Uma implementação mais sofisticada, usando uma estrutura de dados conhecida como pilha (heap), pode encontrar o mínimo da linha 9 em tempo logarítmico, reduzindo a complexidade.

**Patologia — oscilações:** a Figura 5.5 mostra uma topologia em que os custos dos enlaces são iguais à carga transportada (refletindo, por exemplo, o atraso). O nó $z$ origina uma unidade de tráfego destinada a $w$; $x$ também origina uma unidade destinada a $w$; e $y$ injeta uma quantidade de tráfego igual a $e$, também destinada a $w$. Os custos não são simétricos — $c(u,v) = c(v,u)$ apenas se a carga em ambas as direções for a mesma.

**Figura 5.5 — Oscilações com roteamento sensível ao congestionamento:** (a) roteamento inicial, com $z$ enviando por $w$ (custo 1) e $x$ enviando por $y$ (custo 0) e $y$ por $x$ (custo 0), com tráfego $e$ em $y$; (b) $x$ e $y$ detectam melhor caminho até $w$ em sentido horário (custos $2+e$ em $z$–$w$ e $1+e$ em $x$–$w$); (c) $x$, $y$ e $z$ detectam melhor caminho em sentido anti-horário; (d) $x$, $y$ e $z$ voltam a detectar o sentido horário. O tráfego oscila entre as duas rotas a cada execução do algoritmo.

```mermaid
graph LR
    z((z)) ---|"1 (ida) / 0 (volta)"| w((w))
    w ---|"1+e (ida) / 0 (volta)"| x((x))
    z ---|"0 (ida) / 0 (volta)"| y((y))
    y ---|"0 (ida) / e (volta)"| x
    z -.->|"tráfego 1"| w
    x -.->|"tráfego 1"| w
    y -.->|"tráfego e"| w
```

Quando o algoritmo LS roda novamente, $y$ determina, com base nos custos de (a), que o caminho em sentido horário até $w$ custa 1, enquanto o anti-horário (em uso) custa $1+e$; assim, o menor caminho de $y$ até $w$ passa a ser o horário. De modo semelhante, $x$ também muda para o horário, resultando em (b). Na próxima execução, $x$, $y$ e $z$ detectam caminho de custo zero até $w$ no sentido anti-horário e todos dirigem seu tráfego para lá (c); na execução seguinte, voltam ao horário (d).

Para evitar essas oscilações (que podem ocorrer com qualquer algoritmo que use métrica baseada em congestionamento ou atraso): (1) tornar obrigatório que os custos não dependam do tráfego — solução inaceitável, pois um dos objetivos do roteamento é evitar enlaces congestionados; (2) assegurar que nem todos os roteadores rodem o algoritmo LS ao mesmo tempo. Pesquisadores descobriram que roteadores da Internet podem se **autossincronizar** (Floyd Synchronization): mesmo que inicialmente rodem com o mesmo período em momentos diferentes, a instância de execução pode acabar sincronizada. Um modo de evitar isso é cada roteador variar aleatoriamente o instante em que envia um anúncio de enlace.

## 5.2.2 O algoritmo de roteamento de vetor de distâncias (DV)

Enquanto o LS usa informação global, o DV é **iterativo, assíncrono e distribuído**. É distribuído porque cada nó recebe informação de um ou mais vizinhos diretamente ligados, realiza cálculos e distribui os resultados aos vizinhos; é iterativo porque o processo continua até que nenhuma informação seja trocada (é um algoritmo finito — não há sinal de que o cálculo deve parar, ele apenas para); e é assíncrono porque não requer que todos os nós rodem simultaneamente.

A base é a **equação de Bellman-Ford**: se $d_x(y)$ é o custo do caminho de menor custo do nó $x$ ao nó $y$, então

$$d_x(y) = \min_{v} \{c(x, v) + d_v(y)\}, \quad (5.1)$$

sendo o mínimo calculado para todos os vizinhos de $x$. A intuição: se após transitar de $x$ para $v$ tomarmos o caminho de menor custo de $v$ a $y$, o custo será $c(x, v) + d_v(y)$; como devemos começar por algum vizinho $v$, o caminho de menor custo de $x$ a $y$ é o mínimo desse conjunto.

**Verificação (Figura 5.3):** a origem $u$ tem vizinhos $v$, $x$ e $w$, com $d_v(z) = 5$, $d_x(z) = 3$, $d_w(z) = 3$; com $c(u, v) = 2$, $c(u, x) = 1$ e $c(u, w) = 5$, temos $d_u(z) = \min\{2 + 5, 1 + 3, 5 + 3\} = 4$ — exatamente o resultado do algoritmo de Dijkstra para a mesma rede.

A equação tem importância prática: sua solução fornece os registros da tabela de repasse do nó $x$. Se $v^*$ é qualquer vizinho que representa o mínimo na Equação 5.1, então, para enviar um pacote a $y$ pelo caminho de menor custo, $x$ deve primeiro repassá-lo a $v^*$; a tabela de repasse de $x$ especifica $v^*$ como o **roteador do próximo salto** para o destino final $y$. A equação também sugere a forma da comunicação vizinho para vizinho no algoritmo DV.

**Ideia básica:** cada nó $x$ começa com $D_x(y)$, uma estimativa do custo do caminho de menor custo entre ele e o nó $y$, para todos os $y$ em $N$. O **vetor de distâncias** do nó $x$ é $D_x = [D_x(y): y \in N]$. Cada nó $x$ mantém os seguintes dados de roteamento:

- Para cada vizinho $v$, o custo $c(x, v)$ de $x$ até o vizinho diretamente ligado $v$;
- O vetor de distâncias do nó $x$, $D_x = [D_x(y): y \in N]$;
- Os vetores de distâncias de seus vizinhos, $D_v = [D_v(y): y \in N]$ para cada vizinho $v$ de $x$.

Cada nó envia, a intervalos regulares, uma cópia do seu vetor de distâncias a cada um de seus vizinhos. Quando $x$ recebe um novo vetor de qualquer vizinho $w$, armazena-o e usa a equação de Bellman-Ford para atualizar seu próprio vetor:

$$D_x(y) = \min_{v} \{c(x, v) + D_v(y)\} \quad \text{para cada nó } y \text{ em } N.$$

Se o vetor de $x$ mudou, $x$ envia o vetor atualizado a cada um de seus vizinhos, que podem atualizar seus próprios vetores. Contanto que todos os nós continuem a trocar seus vetores de forma assíncrona, cada estimativa $D_x(y)$ convergirá para $d_x(y)$, o custo do caminho de menor custo de $x$ a $y$.

### Algoritmo de vetor de distâncias (DV)

```
Para cada nó, x:
1  Inicialização:
2     para todos os destinos y em N:
3        D_x(y) = c(x, y)  /* se y não é um vizinho então c(x, y) = ∞ */
4     para cada vizinho w
5        D_w(y) = ? para todos os destinos y em N
6     para cada vizinho w
7        envia vetor de distâncias D_x = [D_x(y): y ∈ N] para w
8
9  loop
10    espere (até que ocorra uma mudança no custo do enlace ao vizinho
11    w ou até a recepção de um vetor de distâncias do vizinho w)
12
13    para cada y em N:
14       D_x(y) = min_v {c(x, v) + D_v(y)}
15
16    se D_x(y) mudou para algum destino y
17       envia vetor de distâncias D_x = [D_x(y): y em N] para todos os vizinhos
18
19 para sempre
```

No algoritmo DV, um nó $x$ atualiza sua estimativa quando percebe uma mudança de custo em um enlace diretamente ligado a ele ou recebe uma atualização de um vizinho. Para atualizar sua tabela de repasse para um destino $y$, o que $x$ precisa saber não é a distância do caminho mais curto até $y$, mas qual nó vizinho $v^*(y)$ é o roteador do próximo salto ao longo do caminho mais curto até $y$. Como esperado, $v^*(y)$ é o vizinho $v$ que representa o mínimo na linha 14 (se houver vários, qualquer um dos minimizadores). Assim, nas linhas 13–14, para cada destino $y$, o nó $x$ também determina $v^*(y)$ e atualiza sua tabela de repasse.

O DV é descentralizado e não usa informação global: a única informação que um nó terá são os custos dos enlaces até os vizinhos diretamente ligados e as informações recebidas desses vizinhos. Algoritmos semelhantes ao DV são usados em muitos protocolos na prática, entre eles o RIP e o BGP da Internet, o ISO IDRP, o IPX da Novell e o ARPAnet original.

**Exemplo (Figura 5.6, rede de três nós):** a operação é ilustrada de modo síncrono (todos recebem vetores simultaneamente, calculam e informam se mudaram), mas o algoritmo também opera corretamente em modo assíncrono. A coluna mais à esquerda mostra as três tabelas de roteamento iniciais; cada tabela inclui o próprio vetor de distâncias e os vetores de cada vizinho. Por exemplo, a primeira linha da tabela inicial do nó $x$ é $D_x = [D_x(x), D_x(y), D_x(z)] = [0, 2, 7]$; a segunda e a terceira linhas são os vetores recebidos mais recentemente de $y$ e $z$ — na inicialização, infinito, pois $x$ ainda não recebeu nada.

Após a inicialização, cada nó envia seu vetor aos dois vizinhos. Após receber as atualizações, cada nó recalcula seu próprio vetor. Por exemplo, o nó $x$ calcula:

$$D_x(x) = 0$$
$$D_x(y) = \min\{c(x,y) + D_y(y), c(x,z) + D_z(z)\} = \min\{2 + 0, 7 + 1\} = 2$$
$$D_x(z) = \min\{c(x,y) + D_y(z), c(x,z) + D_z(z)\} = \min\{2 + 1, 7 + 0\} = 3$$

A estimativa de $x$ para o menor custo até $z$, $D_x(z)$, mudou de 7 para 3. Para o nó $x$, o vizinho $y$ alcança o mínimo na linha 14; assim, nesse estágio, $v^*(y) = y$ e $v^*(z) = y$. Depois de recalcular, os nós reenviam seus vetores (se houver mudança): apenas $x$ e $z$ enviam atualizações — o vetor de $y$ não mudou. Após recebê-las, os nós recalculam e atualizam suas tabelas. O processo continua até que nenhuma mensagem de atualização seja enviada; nesse ponto, o algoritmo entra em estado de inatividade (todos esperando nas linhas 10–11) até que o custo de um enlace mude.

**Figura 5.6 — Algoritmo de vetor de distâncias (DV):** três tabelas (para $x$, $y$ e $z$) evoluem em colunas sucessivas, com setas indicando as trocas de vetores entre os nós. Cada tabela contém o vetor do próprio nó e os vetores recebidos dos vizinhos; os valores convergem para os custos de menor caminho.

```mermaid
flowchart LR
    subgraph I["Inicialização"]
        X0["x: Dx=[0,2,7]; Dy=∞; Dz=∞"]
        Y0["y: Dy=[2,0,1]; Dx=∞; Dz=∞"]
        Z0["z: Dz=[7,1,0]; Dx=∞; Dy=∞"]
    end
    subgraph A["Após 1ª troca"]
        X1["x: Dx=[0,2,3]; Dy=[2,0,1]; Dz=[7,1,0]"]
        Y1["y: Dy=[2,0,1]; Dx=[0,2,7]; Dz=[7,1,0]"]
        Z1["z: Dz=[3,1,0]; Dx=[0,2,7]; Dy=[2,0,1]"]
    end
    subgraph B["Após 2ª troca"]
        X2["x: Dx=[0,2,3]"]
        Y2["y: Dy=[2,0,1]"]
        Z2["z: Dz=[3,1,0]"]
    end
    X0 --> A
    Y0 --> A
    Z0 --> A
    A --> B
```

### Algoritmo de vetor de distâncias: mudanças no custo do enlace e falha no enlace

Quando um nó detecta uma mudança no custo do enlace até um vizinho, atualiza seu vetor de distâncias e, se houver modificação no custo do caminho de menor custo, informa aos vizinhos seu novo vetor.

**Redução de custo — Figura 5.7(a):** o custo do enlace de $y$ a $x$ muda de 4 para 1. Destacam-se apenas os registros nas tabelas de $y$ e $z$ até o destino $x$. No tempo $t_0$, $y$ detecta a mudança, atualiza seu vetor e informa os vizinhos. No tempo $t_1$, $z$ recebe a atualização, calcula novo menor custo para $x$ (de 5 para 2) e envia seu novo vetor aos vizinhos. No tempo $t_2$, $y$ recebe a atualização de $z$; os menores custos de $y$ não mudaram, então $y$ não envia mensagem a $z$, e o algoritmo entra em estado de inatividade. Apenas duas iterações são necessárias: a boa notícia sobre a redução se propaga rapidamente.

**Aumento de custo — Figura 5.7(b):** suponha que o custo do enlace entre $x$ e $y$ aumente de 4 para 60. Antes da mudança, $D_y(x) = 4$, $D_z(z) = 1$, $D_z(y) = 1$ e $D_z(x) = 5$. No tempo $t_0$, $y$ detecta a mudança e calcula seu novo caminho de custo mínimo até $x$:

$$D_y(x) = \min\{c(y, x) + D_x(x), c(y, z) + D_z(x)\} = \min\{60 + 0, 1 + 5\} = 6$$

Com a visão global, vemos que esse novo custo via $z$ está errado; mas as únicas informações que $y$ tem é que seu custo direto até $x$ é 60 e que $z$ disse a $y$ que pode chegar a $x$ com custo 5. Para chegar a $x$, $y$ teria de fazer a rota através de $z$, com a expectativa de que $z$ chegue a $x$ com custo 5. A partir de $t_1$, há um **loop de roteamento** — para chegar a $x$, $y$ faz a rota através de $z$, que, por sua vez, faz a rota através de $y$. Um loop de roteamento é como um buraco negro: um pacote destinado a $x$ que chega a $y$ ou a $z$ a partir de $t_1$ ricocheteia entre esses dois nós para sempre (ou até que as tabelas de repasse mudem).

Tão logo $y$ calcule o novo custo mínimo até $x$, informa a $z$ esse novo vetor no tempo $t_1$. Algum tempo depois, $z$ recebe o novo vetor de $y$ (que indica custo mínimo de $y$ até $x$ igual a 6); $z$ sabe que chega a $y$ com custo 1 e calcula novo menor custo até $x$: $D_z(x) = \min\{50 + 0, 1 + 6\} = 7$. Como o custo mínimo de $z$ até $x$ aumentou, $z$ informa a $y$ seu novo vetor em $t_2$. De modo semelhante, após receber o novo vetor de $z$, $y$ determina $D_y(x) = 8$ e envia a $z$ seu vetor; então $z$ determina $D_z(x) = 9$ e envia a $y$ seu vetor, e assim por diante. O loop persiste por 44 iterações (trocas de mensagens entre $y$ e $z$) até que $z$ consiga enfim calcular que o custo de seu caminho via $y$ é maior do que 50; nesse ponto, $z$ determina que seu caminho de menor custo até $x$ é via sua conexão direta com $x$, e então $y$ faz a rota até $x$ via $z$. As más notícias sobre o aumento do custo viajaram devagar! Se $c(y, x)$ tivesse mudado de 4 para 10.000 e $c(z, x)$ fosse 9.999, o problema seria ainda mais evidente: por isso ele é às vezes denominado **problema de contagem ao infinito**.

**Figura 5.7 — Mudanças no custo do enlace:** (a) custo de $y$–$x$ reduz de 4 para 1, com propagação rápida em duas iterações; (b) custo de $y$–$x$ aumenta de 4 para 60, gerando loop de roteamento e contagem ao infinito entre $y$ e $z$ até a convergência.

```mermaid
graph LR
    subgraph A["(a) Redução: c(y,x) 4 → 1"]
        x1((x)) ---|1| y1((y))
        y1 ---|1| z1((z))
        z1 ---|50| x1
    end
    subgraph B["(b) Aumento: c(y,x) 4 → 60"]
        x2((x)) ---|60| y2((y))
        y2 ---|1| z2((z))
        z2 ---|50| x2
    end
```

### Algoritmo de vetor de distâncias: adição de reversão envenenada

O cenário específico de contagem ao infinito descrito pode ser evitado com a **reversão envenenada (poisoned reverse)**. A ideia é simples: se a rota de $z$ para chegar a $x$ passa por $y$, então $z$ deve anunciar a $y$ que sua distância a $x$ é infinita, isto é, $z$ anuncia $D_z(x) = \infty$ (mesmo sabendo que, na verdade, $D_z(x) = 5$). $z$ continua contando essa mentirinha inocente a $y$ enquanto a rota de $z$ a $x$ passar por $y$. Enquanto $y$ acreditar que $z$ não tem nenhum caminho até $x$, $y$ jamais tentará a rota até $x$ por $z$ (contanto que a rota de $z$ a $x$ continue passando por $y$).

No problema específico da Figura 5.5(b): como resultado da reversão envenenada, a tabela de distâncias de $y$ indica $D_y(x) = \infty$. Quando o custo do enlace $(x, y)$ muda de 4 para 60 no tempo $t_0$, $y$ atualiza sua tabela e continua estabelecendo rotas diretamente para $x$, embora com custo mais alto do que 60, e informa a $z$ seu novo custo até $x$: $D_y(x) = 60$. Após receber a atualização em $t_1$, $z$ imediatamente desloca sua rota para $x$ para o enlace direto $(z, x)$, com custo 50. Como é um novo menor custo até $x$ e o caminho não passa mais por $y$, $z$ agora informa a $y$ que $D_z(x) = 50$ em $t_2$. Após receber a atualização, $y$ atualiza sua tabela com $D_y(x) = 51$; e, como $z$ está agora no caminho de menor custo de $y$ até $x$, $y$ envenena o caminho inverso de $z$ a $x$, informando a $z$, no tempo $t_3$, que $D_y(x) = \infty$ (mesmo sabendo que, na verdade, $D_y(x) = 51$).

A reversão envenenada **não resolve o problema geral** da contagem até o infinito: loops que envolvem três ou mais nós (e não apenas dois nós imediatamente vizinhos) não serão detectados pela técnica.

### Uma comparação entre os algoritmos de roteamento de estado de enlace (LS) e de vetor de distâncias (DV)

Os algoritmos DV e LS adotam abordagens complementares. No DV, cada nó fala somente com os vizinhos diretamente conectados, mas informa a eles as estimativas de menor custo entre ele mesmo e todos os outros nós da rede (todos os que ele sabe que existem). O LS exige informações globais: quando implementado em todos os roteadores, cada nó precisa se comunicar com todos os outros nós (por difusão), mas informa somente os custos dos enlaces diretamente ligados a ele. Lembre-se de que $N$ é o conjunto de nós (roteadores) e $E$ é o conjunto de arestas (enlaces).

| Atributo | Estado de enlace (LS) | Vetor de distâncias (DV) |
|---|---|---|
| **Complexidade da mensagem** | Requer que cada nó saiba o custo de cada enlace da rede: envia $O(\|N\| \|E\|)$ mensagens; sempre que o custo de um enlace muda, o novo custo deve ser enviado a todos os nós. | Requer troca de mensagens entre vizinhos diretamente conectados a cada iteração; o tempo de convergência pode depender de muitos fatores. Quando o custo do enlace muda, propaga os resultados do custo modificado apenas se o novo custo resultar em mudança no caminho de menor custo para um dos nós ligado ao enlace. |
| **Velocidade de convergência** | Implementação $O(\|N\|^2)$ que requer $O(\|N\| \|E\|)$ mensagens. | Pode convergir lentamente e ter loops de roteamento enquanto converge; também tem o problema da contagem até o infinito. |
| **Robustez** | Um roteador poderia transmitir um custo incorreto para um de seus enlaces diretos (mas não para outros), ou corromper/descartar pacotes de uma difusão de estado de enlace. Mas um nó LS calcula apenas suas próprias tabelas de roteamento; os outros nós fazem cálculos semelhantes para si próprios — os cálculos de rota são, de certa forma, isolados, fornecendo um grau de robustez. | Um nó pode anunciar incorretamente caminhos de menor custo para qualquer destino, ou para todos os destinos. Em 1997, um roteador que funcionava mal em um pequeno ISP forneceu aos roteadores nacionais de backbone tabelas de roteamento errôneas; isso fez outros roteadores inundarem de tráfego o roteador problemático, e grandes porções da Internet ficaram desconectadas durante muitas horas. A cada iteração, um cálculo de nó em DV é passado adiante ao vizinho e, em seguida, indiretamente ao vizinho do vizinho na iteração seguinte; um cálculo incorreto pode ser difundido pela rede inteira. |

No final, nenhum algoritmo ganha do outro; ambos são usados na Internet.

## 5.3 Roteamento intra-AS na Internet: OSPF

Ao estudar algoritmos de roteamento, consideramos a rede apenas como uma coleção de roteadores interconectados, todos rodando o mesmo algoritmo para calcular caminhos pela rede inteira. Na prática, esse modelo e sua visão de um conjunto homogêneo de roteadores é simplista por duas razões importantes:

- **Escala**: à medida que aumenta o número de roteadores, a sobrecarga relativa à comunicação, ao cálculo e ao armazenamento de informações de roteamento torna-se proibitiva. A Internet pública de hoje consiste em centenas de milhões de roteadores; armazenar informações de roteamento para destinos possíveis em cada um deles exigiria quantidades enormes de memória, e o custo fixo para transmitir atualizações de estado de enlace e custos de enlaces entre todos os roteadores seria enorme. Um algoritmo DV que fizesse iterações entre esse número tão grande de roteadores decerto jamais convergiria. Algo deve ser feito para reduzir a complexidade do cálculo de rotas em redes tão grandes.
- **Autonomia administrativa**: a Internet é uma rede de ISPs, cada um composto por sua própria rede de roteadores. Em geral, o ISP quer operar sua rede como bem entende (executar os algoritmos de roteamento que quiser dentro dela) ou ocultar do mundo exterior aspectos da organização interna da sua rede. Em um mundo ideal, a organização deveria poder operar e administrar sua rede como quisesse, ao mesmo tempo que ainda seria capaz de conectá-la a outras redes externas.

Esses problemas podem ser resolvidos agrupando roteadores em **sistemas autônomos (ASs)**, cada AS consistindo em um grupo de roteadores sob o mesmo controle administrativo. Muitas vezes, os roteadores de um ISP e os enlaces que os interconectam constituem um único AS; alguns ISPs, no entanto, dividem sua rede em vários ASs — em especial, alguns ISPs de nível 1 utilizam um AS para toda a sua rede, outros a subdividem em dezenas de ASs. Um sistema autônomo é identificado por seu **número de sistema autônomo (ASN)**, globalmente exclusivo (RFC 1930); números de ASs, como endereços IP, são designados por entidades regionais ICANN de registro. Todos os roteadores dentro do mesmo AS rodam o mesmo algoritmo de roteamento e dispõem das informações sobre cada um dos outros. O algoritmo de roteamento que roda dentro de um AS é denominado **protocolo de roteamento intrassistema autônomo**.

### Open Shortest Path First (OSPF)

O **OSPF** e seu primo, o **IS-IS**, muito parecido com ele, são amplamente utilizados para roteamento intra-AS na Internet. O "Open" do OSPF significa que as especificações do protocolo de roteamento estão abertas ao público (ao contrário do protocolo EIGRP da Cisco, por exemplo, que só foi aberto recentemente, após cerca de 20 anos como protocolo proprietário). A versão mais recente do OSPF, versão 2, está definida no RFC 2328, um documento público.

O OSPF é um **protocolo de estado de enlace** que usa inundação de informação de estado de enlace e um algoritmo de caminho de menor custo de Dijkstra. Com o OSPF, um roteador constrói um mapa topológico completo (um grafo) de todo o sistema autônomo e então roda localmente o algoritmo do caminho mais curto de Dijkstra para determinar uma árvore de caminho mais curto para todas as **sub-redes**, sendo ele próprio o nó raiz. Os custos de enlaces individuais são configurados pelo administrador da rede: ele pode estabelecer todos os custos em 1, conseguindo roteamento com o mínimo de saltos, ou designar aos enlaces pesos inversamente proporcionais à capacidade do enlace, de modo a desencorajar o tráfego a usar enlaces de largura de banda baixa. O OSPF não impõe uma política para o modo como são determinados os pesos dos enlaces (essa tarefa é do administrador); em vez disso, oferece os mecanismos (protocolo) para determinar o caminho de roteamento de menor custo para um dado conjunto de pesos.

Com OSPF, um roteador transmite por difusão informações de roteamento a todos os outros roteadores no sistema autônomo, não apenas a seus vizinhos. Um roteador transmite informações de estado de enlace por difusão sempre que houver uma mudança no estado de um enlace (mudança de custo ou de estado para cima/para baixo) e também periodicamente (pelo menos a cada 30 minutos), mesmo que não tenha havido mudança — o RFC 2328 observa que "essa atualização periódica de anúncios de enlace adiciona robustez ao algoritmo de estado de enlace". Anúncios OSPF são contidos em mensagens OSPF carregadas diretamente por IP, com um código de protocolo de camada superior 89 para OSPF. Assim, o próprio protocolo OSPF tem de executar funcionalidades como transferência confiável de mensagem e transmissão de estado de enlace por difusão. O protocolo OSPF também verifica se os enlaces estão operacionais (via uma mensagem **HELLO** enviada a um vizinho ligado ao enlace) e permite que um roteador OSPF obtenha o banco de dados de um roteador vizinho referente ao estado do enlace no âmbito da rede.

Alguns dos avanços incorporados ao OSPF são:

- **Segurança**: trocas entre roteadores OSPF (atualizações do estado de enlace) podem ser autenticadas, garantindo que apenas roteadores de confiança consigam participar do protocolo dentro de um AS, evitando que intrusos mal-intencionados (ou estudantes de rede testando, por brincadeira, seu conhecimento recém-adquirido) injetem informações incorretas em tabelas de roteamento. Como padrão, pacotes OSPF entre roteadores não são autenticados e poderiam ser forjados. Dois tipos de autenticação podem ser configurados — simples e MD5. Com autenticação simples, a mesma senha é configurada em cada roteador e incluída em texto aberto (não criptografado) no pacote OSPF; logicamente, não é segura. A autenticação MD5 é baseada em chaves secretas compartilhadas configuradas em todos os roteadores: para cada pacote OSPF enviado, o roteador calcula o hash MD5 do conteúdo do pacote adicionado com a chave secreta e inclui no pacote o valor de hash resultante; o roteador receptor, usando a chave secreta pré-configurada, calcula um hash MD5 do pacote e o compara com o valor transportado, verificando sua autenticidade. Números de sequência também são utilizados com autenticação MD5 para proteção contra ataques por reenvio.
- **Caminhos múltiplos com o mesmo custo**: quando vários caminhos até o destino têm o mesmo custo, o OSPF permite que sejam usados diversos caminhos (não é preciso escolher um único para carregar todo o tráfego quando existem vários de igual custo).
- **Suporte integrado para roteamento individual e em grupo (unicast e multicast)**: o **MOSPF** (Multicast OSPF, RFC 1584) fornece extensões simples ao OSPF para prover roteamento em grupo; usa o banco de dados de enlaces existente no OSPF e acrescenta um novo tipo de anúncio de estado de enlace ao mecanismo OSPF de transmissão de estado de enlace por difusão.
- **Suporte para hierarquia dentro de um AS individual**: um sistema autônomo OSPF pode ser configurado hierarquicamente em **áreas**. Cada área roda seu próprio algoritmo de roteamento de estado de enlace OSPF, e cada roteador em uma área transmite seu estado de enlace, por difusão, a todos os outros roteadores daquela área. Dentro de cada área, um ou mais **roteadores de borda de área** são responsáveis pelo roteamento de pacotes fora da área. Por fim, exatamente uma área OSPF no AS é configurada para ser a **área de backbone**; seu papel primordial é rotear tráfego entre as outras áreas do AS. O backbone sempre contém todos os roteadores de borda de área que estão dentro do AS e pode conter também roteadores que não são de borda. O roteamento interárea dentro do AS requer que o pacote seja roteado primeiro até um roteador de borda de área (roteamento intra-área), em seguida roteado por meio do backbone até o roteador de borda de área que está na área de destino e, então, roteado até seu destino final.

O OSPF é um protocolo bastante complexo, e aqui o tratamento teve de ser breve; Huitema (1998), Moy (1998) e RFC 2328 oferecem detalhes adicionais.

### Princípios na prática: configurando os pesos de enlaces no OSPF

A discussão sobre roteamento de estado de enlace pressupôs que os pesos dos enlaces são fixos, que um algoritmo como o OSPF é executado e que o tráfego flui de acordo com as tabelas calculadas. Em termos de causa e efeito, os pesos dos enlaces são dados (vêm primeiro) e resultam, por meio do algoritmo de Dijkstra, nos caminhos de roteamento que minimizam o custo total. Por esse ponto de vista, os pesos refletem o custo de se utilizar um enlace (se forem inversamente proporcionais à capacidade, o uso de enlaces de alta capacidade teria peso menor e seria mais atraente) e o Dijkstra serve para minimizar o custo total.

Na prática, a relação de causa e efeito pode ser invertida, com os operadores da rede configurando os pesos de enlaces para obter caminhos de roteamento que cumprem determinadas metas de **engenharia de tráfego** (Fortz, 2000; Fortz, 2002). Por exemplo, suponha que um operador possua uma estimativa de fluxo de tráfego de entrada em cada ponto de ingresso e destinado a cada ponto de egresso. O operador poderia querer instalar um roteamento específico dos fluxos de ingresso para egresso que minimizasse a utilização máxima nos enlaces da rede como um todo. Mas, com um algoritmo como o OSPF, os principais "botões" do operador para fazer a sintonia fina do roteamento de fluxos pela rede são os pesos de enlaces. Assim, para cumprir o objetivo de minimizar a utilização de enlaces máxima, o operador precisa encontrar um conjunto de pesos de enlaces que atenda aos seus critérios. É uma inversão da relação de causa e efeito: o roteamento desejado dos fluxos é conhecido, e precisa-se determinar os pesos de enlaces OSPF tais que o algoritmo de roteamento OSPF resulte no roteamento desejado dos fluxos.

## 5.4 Roteamento entre os ISPs: BGP

O OSPF é um exemplo de protocolo de roteamento intra-AS: quando um pacote é roteado entre uma origem e um destino no mesmo AS, a rota é totalmente determinada pelo protocolo de roteamento intra-AS. Contudo, para rotear um pacote entre múltiplos ASs (por exemplo, de um smartphone em Timbuktu até um servidor em um datacenter no Vale do Silício), precisamos de um **protocolo de roteamento intersistema autônomo**. Como um protocolo inter-AS envolve a coordenação entre múltiplos ASs, os ASs que se comunicam entre si devem executar o mesmo protocolo inter-AS. Na Internet, todos os ASs executam o mesmo protocolo de roteamento inter-AS, chamado **Protocolo de Roteador de Borda (BGP)** (RFC 4271; Stewart, 1999).

O BGP é talvez o mais importante de todos os protocolos da Internet (o único concorrente à altura seria o protocolo IP), pois é o protocolo que une os milhares de ISPs do mundo. É um protocolo descentralizado e assíncrono, no estilo do roteamento de vetor de distâncias. É complexo e difícil, mas para entender a Internet em suas entranhas é preciso se familiarizar com seus fundamentos e sua operação.

### 5.4.1 O papel do BGP

Para entender as responsabilidades do BGP, considere um AS e um roteador arbitrário em tal AS. Todos os roteadores possuem uma **tabela de repasse**, que tem papel central no processo de repassar os pacotes que chegam para os enlaces de saída do roteador. Para destinos no mesmo AS, as linhas na tabela de repasse do roteador são determinadas pelo protocolo de roteamento intra-AS do AS. Mas e quanto a destinos externos ao AS? É exatamente aí que entra o BGP.

No BGP, os pacotes não são roteados para um endereço de destino específico, mas para **prefixos "ciderizados"**, com cada prefixo representando uma sub-rede ou conjunto de sub-redes. No mundo do BGP, um destino poderia ter a forma 138.16.68/22, que, para este exemplo, inclui 1.024 endereços IP. Assim, a tabela de repasse do roteador terá linhas com a forma (x, I), em que x é um prefixo (como 138.16.68/22) e I é um número de interface para uma das interfaces do roteador.

Enquanto protocolo de roteamento inter-AS, o BGP provê a cada roteador um meio de:

1. **Obter informações de alcançabilidade do prefixo de ASs vizinhos.** O BGP permite, sobretudo, que cada sub-rede anuncie sua existência ao restante da Internet. Uma sub-rede grita "Eu existo e estou aqui", e o BGP garante que todos os ASs da Internet saibam de sua existência e como chegar até ela. Não fosse o BGP, cada sub-rede ficaria isolada — sozinha e desconhecida pelo restante da Internet.
2. **Determinar as "melhores" rotas até os prefixos.** O roteador pode ser informado de duas ou mais rotas diferentes até um prefixo específico. Para determinar a melhor rota, o roteador executa localmente um procedimento de **seleção de rota BGP** (usando as informações de alcançabilidade do prefixo obtidas de ASs vizinhos). A melhor rota será determinada com base em uma política e nas informações de alcançabilidade.

### 5.4.2 Anúncio de informações de rota BGP

Considere a rede da Figura 5.8, com três sistemas autônomos: AS1, AS2 e AS3. Como mostrado, AS3 inclui uma sub-rede com prefixo x. Para cada AS, cada roteador é um **roteador de borda (gateway router)** ou então um **roteador interno**. Um roteador de borda é um roteador na borda de um AS que se conecta diretamente a um ou mais roteadores em outros ASs. Um roteador interno se conecta apenas a hospedeiros e roteadores dentro do seu próprio AS. No AS1, por exemplo, o roteador 1c é um roteador de borda, enquanto os roteadores 1a, 1b e 1d são roteadores internos.

**Figura 5.8 — Rede com três sistemas autônomos; AS3 inclui uma sub-rede com prefixo x:** AS1 (roteadores 1a, 1b, 1c, 1d), AS2 (2a, 2b, 2c, 2d) e AS3 (3a, 3b, 3c, 3d, com a sub-rede x ligada a 3d). Os enlaces entre ASs ligam 1c–2a e 2c–3a.

```mermaid
graph LR
    subgraph AS1
        1a((1a)) --- 1b((1b))
        1b --- 1c((1c))
        1c --- 1d((1d))
        1d --- 1a
    end
    subgraph AS2
        2a((2a)) --- 2b((2b))
        2b --- 2c((2c))
        2c --- 2d((2d))
        2d --- 2a
    end
    subgraph AS3
        3a((3a)) --- 3b((3b))
        3b --- 3c((3c))
        3c --- 3d((3d))
        3d --- 3a
        3d --- X((prefixo x))
    end
    1c --- 2a
    2c --- 3a
```

Consideremos a tarefa de anunciar as informações de alcançabilidade do prefixo x para todos os roteadores da Figura 5.8. Em alto nível, é simples: primeiro, AS3 envia uma mensagem de BGP para AS2, informando que x existe e está no AS3 (denotada "AS3 x"); a seguir, AS2 envia uma mensagem BGP para AS1, informando que x existe e que pode ser alcançado passando primeiro por AS2 e então indo para AS3 (denotada "AS2 AS3 x"). Dessa maneira, cada um dos sistemas autônomos, além de descobrir a existência de x, é também informado sobre um caminho composto por sistemas autônomos que leva a x.

Essa discussão comunica a ideia geral, mas não é exata no sentido de que sistemas autônomos não mandam de fato mensagens uns para os outros; quem faz isso são os roteadores. No BGP, pares de roteadores trocam informações de roteamento através de **conexões TCP semipermanentes** usando a porta 179. Cada uma dessas conexões TCP, junto com todas as mensagens BGP enviadas através dela, é chamada de **conexão BGP**. Uma conexão BGP que abrange dois ASs é chamada de **conexão BGP externa (eBGP)**, enquanto uma sessão BGP entre roteadores no mesmo AS é chamada de **conexão BGP interna (iBGP)**.

**Figura 5.9 — Conexões eBGP e iBGP:** em geral, há uma conexão eBGP para cada enlace que liga diretamente os roteadores de borda em diferentes ASs — na figura, entre 1c e 2a e entre 2c e 3a (traços longos). Também há conexões iBGP entre os roteadores em cada um dos ASs (traços curtos), em uma configuração comum de uma conexão para cada par de roteadores interno a um AS, criando uma malha de conexões TCP dentro de cada AS. Observe que as conexões iBGP nem sempre correspondem a enlaces físicos.

```mermaid
graph LR
    subgraph AS1
        1a((1a)) -.- 1b((1b))
        1b -.- 1c((1c))
        1c -.- 1d((1d))
        1d -.- 1a
        1a -.- 1c
        1b -.- 1d
    end
    subgraph AS2
        2a((2a)) -.- 2b((2b))
        2b -.- 2c((2c))
        2c -.- 2d((2d))
        2d -.- 2a
        2a -.- 2c
        2b -.- 2d
    end
    subgraph AS3
        3a((3a)) -.- 3b((3b))
        3b -.- 3c((3c))
        3c -.- 3d((3d))
        3d -.- 3a
        3a -.- 3c
        3b -.- 3d
    end
    1c === 2a
    2c === 3a
```

Para propagar as informações de alcançabilidade, são usadas sessões iBGP e eBGP. Considere mais uma vez o anúncio das informações de alcançabilidade referentes ao prefixo x para todos os roteadores em AS1 e AS2. O roteador de borda 3a envia uma mensagem eBGP "AS3 x" para o roteador de borda 2c. Em seguida, o roteador de borda 2c envia a mensagem iBGP "AS3 x" para todos os outros roteadores em AS2, incluindo o roteador de borda 2a. O roteador de borda 2a envia então a mensagem eBGP "AS2 AS3 x" para o roteador de borda 1c. Por fim, o roteador de borda 1c usa o iBGP para enviar a mensagem "AS2 AS3 x" para todos os roteadores em AS1. Após esse processo estar completo, cada roteador em AS1 e AS2 está ciente da existência de x e de um caminho AS que leva a x.

Obviamente, em uma rede real, pode haver muitos caminhos diferentes até um determinado destino a partir de um roteador qualquer, cada um através de uma sequência diferente de ASs. Considere a rede da Figura 5.10, que é a rede original da Figura 5.8 com um enlace físico adicional do roteador 1d ao 3d. Nesse caso, há dois caminhos de AS1 a x: o caminho "AS2 AS3 x" através do roteador 1c e o novo caminho "AS3 x" através do roteador 1d.

**Figura 5.10 — Rede ampliada com enlace de parceria (peering) entre AS1 e AS3:** além dos enlaces originais, há um enlace direto 1d–3d. O atributo NEXT-HOP da rota "AS2 AS3 x" é o endereço IP da interface esquerda do roteador 2a; o da rota "AS3 x" é o endereço IP da interface da extremidade esquerda do roteador 3d.

```mermaid
graph LR
    subgraph AS1
        1a((1a)) --- 1b((1b))
        1b --- 1c((1c))
        1c --- 1d((1d))
        1d --- 1a
    end
    subgraph AS2
        2a((2a)) --- 2b((2b))
        2b --- 2c((2c))
        2c --- 2d((2d))
        2d --- 2a
    end
    subgraph AS3
        3a((3a)) --- 3b((3b))
        3b --- 3c((3c))
        3c --- 3d((3d))
        3d --- 3a
        3d --- X((prefixo x))
    end
    1c --- 2a
    2c --- 3a
    1d --- 3d
```

### 5.4.3 Determinando as melhores rotas

Como acabamos de aprender, pode haver muitos caminhos entre um determinado roteador e uma sub-rede de destino. Na Internet, os roteadores muitas vezes recebem informações de alcançabilidade sobre dezenas de caminhos possíveis diferentes. Como o roteador escolhe entre esses caminhos (e configura sua tabela de repasse para tanto)?

Quando anuncia um prefixo através de uma conexão BGP, o roteador inclui com o prefixo diversos **atributos BGP**. No jargão do BGP, um prefixo somado aos seus atributos é chamado de **rota**. Dois dos atributos mais importantes são **AS-PATH** e **NEXT-HOP**. O atributo AS-PATH contém a lista dos ASs pelos quais o anúncio passou. Para gerar o valor AS-PATH, quando um prefixo passa para um AS, este adiciona o seu ASN à lista existente no AS-PATH. Por exemplo, na Figura 5.10, há duas rotas entre AS1 e a sub-rede x: uma que usa o AS-PATH "AS2 AS3" e outra que usa o AS-PATH "AS3". Roteadores BGP usam o atributo AS-PATH para detectar e evitar laços de anúncios; mais especificamente, se um roteador perceber que seu AS está contido na lista de caminhos, rejeitará o anúncio.

Fornecendo o enlace crítico entre os protocolos de roteamento inter-AS e intra-AS, o atributo NEXT-HOP possui uma utilidade sutil mas importante: é o endereço IP da interface do roteador que inicia o AS-PATH. Na Figura 5.10, o NEXT-HOP para a rota "AS2 AS3 x" de AS1 a x que passa por AS2 é o endereço IP da interface esquerda no roteador 2a; o NEXT-HOP da rota "AS3 x" de AS1 a x que não passa por AS2 é o endereço IP da interface da extremidade esquerda do roteador 3d. Em suma, nesse miniexemplo, cada roteador em AS1 é informado de duas rotas BGP até o prefixo x:

- Endereço IP da interface da extremidade esquerda para o roteador 2a; AS2 AS3; x;
- Endereço IP da interface da extremidade esquerda do roteador 3d; AS3; x.

Aqui, cada rota BGP é escrita na forma de uma lista com três componentes: NEXT-HOP; AS-PATH; prefixo de destino. Na prática, uma rota BGP inclui atributos adicionais, ignorados por enquanto. Observe que o atributo NEXT-HOP é um endereço IP de um roteador que não pertence a AS1; contudo, a sub-rede que contém esse endereço IP está ligada diretamente a AS1.

#### Roteamento da batata quente

Começaremos com um dos algoritmos de roteamento mais simples, o **roteamento da batata quente**. Considere o roteador 1b na rede da Figura 5.10. Como descrito, esse roteador descobrirá duas rotas BGP possíveis até o prefixo x. No roteamento da batata quente, a rota escolhida (entre todas as rotas possíveis) é aquela com o menor custo até o próximo roteador NEXT-HOP a partir daquela rota. Nesse exemplo, o roteador 1b consulta suas informações de roteamento intra-AS para descobrir o caminho de menor custo intra-AS até o roteador NEXT-HOP 2a e o caminho de menor custo intra-AS até o roteador NEXT-HOP 3d, e então seleciona a rota com o menor desses caminhos de menor custo. Por exemplo, suponha que o custo é definido como o número de enlaces atravessados. Nesse caso, o menor custo do roteador 1b ao roteador 2a é 2, e o menor custo do roteador 1b ao roteador 3d é 3; logo, o roteador 2a seria selecionado. Assim, o roteador 1b consultaria sua tabela de repasse (configurada pelo seu algoritmo intra-AS) e descobriria a interface I que está no caminho de menor custo até o roteador 2a; a seguir, adiciona (x, I) à sua tabela de repasse.

A Figura 5.11 resume os passos para se adicionar um prefixo fora do AS à tabela de repasse do roteador para roteamento da batata quente. É importante observar que, ao adicionar um prefixo fora do AS a uma tabela de repasse, utilizam-se ambos os protocolos de roteamento inter-AS (BGP) e intra-AS (por exemplo, OSPF).

**Figura 5.11 — Etapas da adição de um destino fora do AS à tabela de repasse de um roteador:** (1) aprende por um protocolo inter-AS que a sub-rede x pode ser alcançada via vários roteadores de borda; (2) usa informações de roteamento do protocolo intra-AS para determinar custos de caminhos de menor custo para cada um dos roteadores de borda; (3) roteamento da batata quente: escolhe o roteador de borda que tenha o menor custo; (4) determina, pela tabela de repasse, a interface I que leva ao roteador de borda de menor custo; adiciona (x, I) à tabela de repasse.

```mermaid
flowchart LR
    A["Aprende por um protocolo inter-AS que a sub-rede x pode ser alcançada via vários roteadores de borda"] --> B["Usa informações de roteamento do protocolo intra-AS para determinar custos de caminhos de menor custo para cada um dos roteadores de borda"]
    B --> C["Roteamento da batata quente: escolhe o roteador de borda que tenha o menor custo"]
    C --> D["Determina, pela tabela de repasse, a interface I que leva ao roteador de borda de menor custo. Adiciona (x, I) à tabela de repasse"]
```

A ideia por trás do roteamento da batata quente é que o roteador 1b tire os pacotes do seu AS o mais rápido possível (mais especificamente, com o menor custo possível) sem se preocupar com o custo das porções remanescentes do caminho fora do seu AS até o destino. No nome "roteamento da batata quente", o pacote é análogo à batata quente que queima suas mãos: como está queimando, você quer passá-la para outra pessoa (outro AS) o quanto antes. O roteamento da batata quente é, assim, um algoritmo **egoísta**, pois tenta reduzir o custo no seu próprio AS enquanto ignora os outros componentes dos custos de fim a fim fora do seu AS. Observe que, com o roteamento da batata quente, dois roteadores no mesmo AS podem escolher dois caminhos AS diferentes até o mesmo prefixo: o roteador 1b enviaria pacotes através de AS2 para alcançar x, enquanto o roteador 1d contornaria AS2 e enviaria pacotes diretamente a AS3 para alcançar x.

#### Algoritmo de seleção de rota

Na prática, o BGP usa um algoritmo mais complicado do que o roteamento de batata quente, mas que ainda o incorpora. Para um determinado prefixo de destino, os dados usados pelo algoritmo de seleção de rota do BGP são o conjunto de todas as rotas que o roteador descobriu e aceitou. Se houver apenas uma rota, obviamente o BGP a seleciona. Se houver duas ou mais para o mesmo prefixo, então o BGP invoca sequencialmente as seguintes regras de eliminação, até sobrar apenas uma:

1. A rota recebe, como um de seus atributos, um valor de **preferência local** (além dos atributos AS-PATH e NEXT-HOP). A preferência local de uma rota pode ter sido estabelecida pelo roteador ou ter sido descoberta por outro roteador no mesmo AS. O valor do atributo preferência local é uma decisão política que fica absolutamente a cargo do administrador de rede do AS. São selecionadas as rotas que têm os valores de preferência local mais altos.
2. No caso das outras rotas remanescentes (todas com o mesmo valor de preferência local), é selecionada a que tenha o **AS-PATH mais curto**. Se essa fosse a única regra de seleção, então o BGP estaria usando um algoritmo DV para determinação de caminho no qual a métrica da distância utiliza o número de saltos de AS em vez do número de saltos de roteadores.
3. Entre as rotas remanescentes (todas com o mesmo valor de preferência local e com o mesmo comprimento de AS-PATH), utiliza-se o **roteamento da batata quente**, ou seja, é selecionada a que tenha o roteador NEXT-HOP mais próximo.
4. Se ainda restar mais de uma rota, o roteador usa **identificadores BGP** para selecionar a rota (Stewart, 1999).

Por exemplo, consideremos novamente o roteador 1b na Figura 5.10. Há exatamente duas rotas BGP até o prefixo x, uma que passa por AS2 e outra que evita AS2. Se usássemos apenas o roteamento da batata quente, o BGP rotearia pacotes através de AS2 até o prefixo x. Mas no algoritmo de seleção de rota acima, a regra 2 é aplicada antes da regra 3, fazendo o BGP selecionar a rota que contorna AS2, pois esta tem um AS-PATH menor. Assim, com o algoritmo de seleção de rota acima, o BGP deixa de ser um algoritmo egoísta, pois primeiro busca as rotas com caminhos AS curtos (e, logo, provavelmente reduz o atraso fim a fim).

O BGP é um padrão na prática para roteamento inter-AS na Internet. Para ver o conteúdo de várias tabelas de roteamento BGP (grandes!) extraídas de roteadores pertencentes a ISPs de nível 1, consulte http://www.routeviews.org. Tabelas de roteamento BGP em geral contêm mais de meio milhão de rotas (prefixo e atributos correspondentes). Estatísticas sobre tamanho e características de tabelas de roteamento BGP são apresentadas em Huston (2019b).

### 5.4.4 IP-Anycast

Além de ser o protocolo de roteamento inter-AS da Internet, o BGP é muito usado para implementar o serviço de **IP-anycast** (RFC 1546, RFC 7094), usado comumente no DNS. Para entender o motivo por trás do IP-anycast, considere que, em muitas aplicações, estamos interessados em (1) replicar o mesmo conteúdo em diversos servidores, em muitos locais geograficamente dispersos, e (2) fazer com que cada usuário acesse o conteúdo do servidor mais próximo. Por exemplo, uma **rede de distribuição de conteúdo (CDN)** pode replicar vídeos e outros objetos em servidores espalhados por diversos países. Da mesma forma, o sistema DNS pode replicar registros DNS em servidores DNS em todo o mundo. Quando um usuário quer acessar esse conteúdo replicado, deseja-se que ele seja guiado para o servidor com o conteúdo replicado "mais próximo". O algoritmo de seleção de rota do BGP oferece um mecanismo fácil e natural para isso.

Para que a discussão seja concreta, vamos descrever como uma CDN utilizaria IP-anycast. Durante o estágio de configuração do IP-anycast, a companhia de CDN associa o mesmo endereço IP a cada um dos seus servidores. Quando um roteador BGP recebe múltiplos anúncios de rotas para esse endereço IP, trata esses anúncios como diferentes caminhos disponíveis para a mesma localização física (quando, na verdade, os anúncios são para diferentes caminhos para diferentes localizações físicas). Ao configurar sua tabela de roteamento, cada roteador usará localmente o algoritmo de seleção de rota do BGP para selecionar a "melhor" (por exemplo, a mais próxima, como determinado pelos contadores de salto de AS) rota para o endereço IP. Por exemplo, se uma rota BGP (correspondente a uma localização) está a apenas um salto de AS do roteador e todas as demais rotas BGP (correspondentes às outras localizações) estão a dois ou mais saltos de AS, então o roteador BGP escolherá rotear pacotes para a localidade que está a um salto de distância. Depois dessa fase inicial de anúncio do endereço, a CDN pode fazer o seu trabalho principal, que é distribuir conteúdo. Quando um cliente solicita um vídeo, a CDN retorna ao cliente o endereço IP comum usado pelos servidores geograficamente dispersos, não importa onde o cliente esteja localizado. Quando o cliente envia uma requisição para esse endereço IP, os roteadores da Internet encaminham o pacote de solicitação para o servidor "mais próximo", conforme definido pelo algoritmo de seleção de rota do BGP.

**Figura 5.12 — Uso de IP-anycast para levar usuários ao servidor CDN mais próximo:** quatro ASs (AS1, AS2, AS3, AS4) interconectados. O Servidor de CDN A (ligado a AS3) e o Servidor de CDN B (ligado a AS1) anunciam o mesmo endereço IP 212.21.21.21. O roteador 1b, em AS1, recebe anúncios BGP para 212.21.21.21 de AS1 e de AS3 e repassa para o Servidor B, pois está mais próximo.

```mermaid
graph LR
    subgraph AS1
        1a((1a)) --- 1c((1c))
        1c --- 1d((1d))
        1d --- 1a
        1b((1b)) --- 1d
    end
    subgraph AS3
        3a((3a)) --- 3b((3b))
        3b --- 3c((3c))
        3c --- 3a
    end
    subgraph AS4
        4a((4a)) --- 4b((4b))
        4b --- 4c((4c))
        4c --- 4a
    end
    subgraph AS2
        2a((2a)) --- 2b((2b))
        2b --- 2c((2c))
        2c --- 2a
    end
    A["Servidor de CDN A"] --- 3b
    B["Servidor de CDN B"] --- 1d
    3a --- 4a
    4c --- 2a
    1c --- 3a
    1b --- 2a
    A -.->|"Anúncio 212.21.21.21"| 3b
    B -.->|"Anúncio 212.21.21.21"| 1d
```

Embora o exemplo de CDN acima ilustre bem como o IP-anycast pode ser utilizado, na prática as CDNs geralmente escolhem não usá-lo, pois as mudanças no roteamento BGP podem fazer diferentes pacotes da mesma conexão TCP chegarem em instâncias diferentes no servidor Web. Mas o IP-anycast é bastante utilizado por sistemas DNS para direcionar consultas de DNS para o servidor DNS raiz mais próximo. Atualmente há 13 endereços IP para servidores DNS raiz, mas há múltiplos servidores DNS raiz correspondentes a cada um desses endereços, com alguns desses endereços tendo mais de 100 servidores DNS raiz espalhados pelos quatro cantos do mundo. Quando uma consulta de DNS é enviada a um desses 13 endereços IP, o IP-anycast é utilizado para rotear a consulta para os servidores DNS raiz mais próximos responsáveis pelo endereço. Li (2018) apresenta medições recentes que ilustram o uso, o desempenho e os desafios do IP-anycast.

### 5.4.5 Política de roteamento

Quando um roteador seleciona uma rota até um destino, a **política de roteamento AS** pode superar todas as outras considerações, como o caminho AS mais curto ou o roteamento da batata quente. Na verdade, no algoritmo de seleção de rota, primeiro as rotas são selecionadas de acordo com o atributo de preferência local, cujo valor é fixado pela política do AS local.

Vamos ilustrar alguns dos conceitos básicos da política de roteamento BGP com um exemplo simples. A Figura 5.13 mostra seis sistemas autônomos interconectados: A, B, C, W, X e Y. É importante notar que A, B, C, W, X e Y são ASs, e não roteadores. Vamos admitir que os sistemas autônomos W, X e Y são **ISPs de acesso**, e que A, B e C são **redes provedoras de backbone**. Vamos supor também que A, B e C enviam tráfego diretamente uns para os outros e fornecem informação completa sobre o BGP a suas redes clientes. Todo o tráfego que entrar em uma rede de ISP de acesso deve ser destinado a essa rede, e todo o tráfego que sair da rede de ISP de acesso deve ter sido originado naquela rede. W e Y são claramente ISPs de acesso. X é um ISP de acesso **multi-homed**, visto que está ligado ao resto da rede por meio de dois provedores diferentes (um cenário que está se tornando cada vez mais comum na prática). Todavia, tal como W e Y, o próprio X deve ser a origem/destino de todo o tráfego que entra/sai de X. Porém, como esse comportamento da rede será executado e imposto? Como X será impedido de repassar tráfego entre B e C? Isso pode ser conseguido facilmente controlando o modo como as rotas BGP são anunciadas. Em particular, X funcionará como uma rede de ISP de acesso se anunciar (a seus vizinhos B e C) que não há nenhum caminho para quaisquer outros destinos a não ser ele mesmo. Isto é, mesmo que X conheça um caminho, digamos, XCY, que chegue até a rede Y, ele não anunciará esse caminho a B. Como B não fica sabendo que X tem um caminho para Y, B nunca repassaria tráfego destinado a Y (ou a C) por meio de X. Esse exemplo simples ilustra como uma política seletiva de anúncio de rota pode ser usada para implementar relacionamentos de roteamento cliente/provedor.

**Figura 5.13 — Um cenário BGP simples:** ASs W, X e Y (redes de clientes, em cinza-claro) e A, B e C (redes de provedores, em cinza-escuro). W liga-se a A; X liga-se a B e a C; Y liga-se a C; A, B e C são interconectados entre si.

```mermaid
graph LR
    W((W)) --- A((A))
    A --- B((B))
    A --- C((C))
    B --- C
    B --- X((X))
    C --- X
    C --- Y((Y))
```

Em seguida, vamos focalizar uma rede provedora, digamos, o AS B. Suponha que B ficasse sabendo (por A) que A tem um caminho AW para W. Assim, B pode instalar a rota AW em sua base de informações de roteamento. É claro que B também quer anunciar o caminho BAW a seu cliente, X, de modo que X saiba que pode rotear para W via B. Porém, B deveria anunciar o caminho BAW a C? Se o fizer, então C poderia rotear tráfego para W via BAW. Se A, B e C forem todos provedores de backbone, então B poderia sentir-se no direito de achar que não deveria ter de suportar a carga (e o custo!) de transportar o tráfego em trânsito entre A e C. B poderia achar que é de A e C o trabalho (e o custo!) de garantir que C possa rotear de/para clientes de A por meio de uma conexão direta entre A e C. Hoje, não existe nenhum padrão oficial que determine como ISPs de backbone devem rotear entre si. Todavia, os ISPs comerciais adotam uma regra prática que diz que qualquer tráfego que esteja fluindo por uma rede de backbone de um ISP deve ter ou uma origem ou um destino (ou ambos) em uma rede que seja cliente daquele ISP; caso contrário, o tráfego estaria pegando uma carona gratuita na rede do ISP. Acordos individuais de **parceria (peering)** (para reger questões como as levantadas) costumam ser negociados entre pares de ISPs e, em geral, são confidenciais; Huston (1999a; 2012) provê uma discussão interessante sobre acordos de parceria. Se quiser uma descrição detalhada sobre como a política de roteamento reflete os relacionamentos comerciais entre ISPs, veja Gao (2001) e Dimitropoulos (2007). Para ver uma abordagem recente sobre políticas de roteamento BGP, de um ponto de vista do ISP, consulte Caesar (2005b).

Com isso, conclui-se a breve introdução ao BGP. Entender esse protocolo é importante, porque ele desempenha um papel central na Internet. Consulte as referências Stewart (1999), Huston (2019a), Labovitz (1997), Halabi (2000), Huitema (1998), Gao (2001), Feamster (2004), Caesar (2005b) e Li (2007) para aprender mais sobre BGP.

### Princípios na prática: por que há diferentes protocolos de roteamento inter-AS e intra-AS?

Agora que já examinamos os detalhes de protocolos de roteamento inter-AS e intra-AS específicos utilizados pela Internet, vamos concluir considerando a questão talvez mais fundamental que, antes de tudo, poderíamos levantar sobre esses protocolos: por que são usados diferentes protocolos de roteamento inter-AS e intra-AS?

A resposta expõe o âmago da diferença entre os objetivos do roteamento dentro de um AS e entre ASs:

- **Política**: entre ASs, as questões políticas dominam. Pode até ser importante que o tráfego que se origina em determinado AS não possa passar por outro AS específico. De maneira semelhante, determinado AS pode muito bem querer controlar o tráfego em trânsito que ele carrega entre outros ASs. O BGP carrega atributos de caminho e oferece distribuição controlada de informação de roteamento, de modo que as decisões de roteamento baseadas em políticas possam ser tomadas. Dentro de um AS, tudo está nominalmente no mesmo controle administrativo; assim, as questões de políticas de roteamento desempenham um papel bem menos importante na escolha de rotas no AS.
- **Escalabilidade**: a escalabilidade de um algoritmo de roteamento e de suas estruturas de dados para manipular o roteamento para/entre grandes números de redes é uma questão fundamental para o roteamento inter-AS. Dentro de um AS, a escalabilidade é uma preocupação menor. Isso porque, se um único ISP ficar muito grande, é sempre possível dividi-lo em dois ASs e realizar roteamento inter-AS entre esses dois novos ASs (lembre-se de que o OSPF permite que essa hierarquia seja construída dividindo um AS em áreas).
- **Desempenho**: dado que o roteamento inter-AS é bastante orientado pelas políticas, a qualidade (por exemplo, o desempenho) das rotas usadas é muitas vezes uma preocupação secundária (uma rota mais longa ou de custo mais alto que satisfaça a certos critérios políticos pode muito bem prevalecer sobre uma que é mais curta, mas que não satisfaz a esses critérios). Na verdade, entre ASs não há nem mesmo a ideia de custo associado às rotas (exceto a contagem de saltos do AS). Dentro de um AS individual, contudo, essas preocupações com as políticas têm menos importância, permitindo que o roteamento se concentre mais no nível de desempenho atingido em uma rota.

### 5.4.6 Juntando o quebra-cabeça: obtendo presença na Internet

Embora não seja exatamente sobre BGP, esta subseção reúne muitos dos protocolos e conceitos vistos até aqui, incluindo endereçamento IP, DNS e BGP.

Suponha que você tenha acabado de criar uma pequena rede com diversos servidores, incluindo um servidor Web público (que descreve os produtos e serviços da sua empresa), um de correio (do qual seus funcionários obtêm suas mensagens) e um de DNS. Claro, você gostaria que o mundo inteiro pudesse navegar em seu site para descobrir seus incríveis produtos e serviços. Além do mais, gostaria que seus funcionários pudessem enviar e receber correio eletrônico para clientes em potencial no mundo inteiro.

Para atender a esses objetivos, primeiro você precisa obter conectividade com a Internet, o que é feito contratando e conectando-se a um ISP local. Sua empresa terá um roteador de borda, que estará conectado a um roteador no seu ISP local. Essa conexão poderia ser uma DSL pela infraestrutura telefônica, uma linha privada com o roteador do ISP, ou uma das muitas outras soluções de acesso descritas no Capítulo 1. Seu ISP local também lhe oferecerá uma faixa de endereços IP, por exemplo, uma faixa de endereços /24 consistindo em 256 endereços. Ao obter sua conectividade física e sua faixa de endereços IP, você designará um dos seus endereços IP (na sua faixa) para o seu servidor Web, um para o seu servidor de correio, um para o seu servidor DNS, um para o seu roteador de borda e outros endereços IP para outros servidores e dispositivos na rede da sua empresa.

Além de contratar um ISP, você também precisará contratar um registrador da Internet para obter um nome de domínio para a sua empresa, conforme descrito no Capítulo 2. Por exemplo, se a sua empresa tiver o nome Xanadu Inc., você decerto tentará obter o nome de domínio xanadu.com. Sua empresa também deverá obter presença no sistema DNS. Especificamente, como as pessoas de fora desejarão entrar em contato com seu servidor DNS para obter os endereços IP dos seus servidores, você também precisará oferecer ao seu registrador o endereço IP do seu servidor DNS. Seu registrador, então, colocará um registro para o seu servidor DNS (nome de domínio e endereço IP correspondente) nos servidores do domínio .com de nível superior. Concluída essa etapa, qualquer usuário que saiba seu nome de domínio (por exemplo, xanadu.com) poderá obter o endereço IP do seu servidor DNS por meio do sistema DNS.

Para que as pessoas consigam descobrir os endereços IP do seu servidor Web, você terá de incluir nele registros que mapeiem o nome de hospedeiro do servidor (por exemplo, www.xanadu.com) ao endereço IP. Você desejará ter registros semelhantes para outros servidores publicamente disponíveis em sua empresa, incluindo o de correio. Dessa forma, se Alice quiser navegar pelo seu servidor Web, o sistema DNS entrará em contato com seu servidor DNS, achará o endereço IP do seu servidor Web e o dará a Alice. Assim, ela poderá estabelecer uma conexão TCP diretamente com o seu servidor Web.

Todavia, ainda resta uma etapa necessária e decisiva para permitir que outros do mundo inteiro acessem seu servidor Web. Considere o que acontece quando Alice, que conhece o endereço IP do seu servidor Web, envia um datagrama IP (por exemplo, um segmento TCP SYN) a esse endereço IP. Esse datagrama será direcionado pela Internet, visitando uma série de roteadores em muitos ASs diferentes, para, enfim, alcançar seu servidor Web. Quando qualquer um dos roteadores recebe o datagrama, ele procura um registro em sua tabela de repasse para determinar em qual porta de saída deverá encaminhá-lo. Portanto, cada roteador precisa saber a respeito do prefixo /24 da sua empresa (ou de algum registro agregado). Como um roteador pode saber o prefixo da sua empresa? Isso é feito por meio do BGP! Especificamente, quando sua empresa contrata um ISP local e recebe um prefixo (uma faixa de endereços), seu ISP local usará o BGP para anunciar esse prefixo aos ISPs aos quais se conecta. Tais ISPs, por sua vez, usarão o BGP para propagar o anúncio. Por fim, todos os roteadores da Internet saberão a respeito do seu prefixo (ou sobre algum agregado que o inclua) e, desse modo, poderão repassar datagramas destinados a seus servidores Web e de correio de forma apropriada.

Obrigado pelo aviso. O erro mais provável está nos diagramas que usam rótulos com barras verticais `|` dentro de nós (por exemplo, `ABS["Dispositivo | Enlace | Hospedeiro | Fluxo | Pacote"]`) ou em subgrafos aninhados com muitos nós — o parser do Mermaid no Obsidian pode interpretar `|` como delimitador de rótulo de aresta e quebrar. Seguem as versões corrigidas, sem `|` nos rótulos e com a estrutura simplificada para garantir compatibilidade.

**Figura 5.15 — Componentes de um controlador SDN (versão corrigida):**

```mermaid
flowchart TB
    subgraph APP["Aplicações de controle de rede"]
        ROT["Roteamento"]
        CAC["Controle de acesso"]
        BAL["Balanceador de carga"]
    end
    NB["API Northbound"]
    subgraph CTRL["Controlador SDN"]
        IF["Interface e abstrações: Grafo de rede, RESTful API, Intenção"]
        EST["Gerenciamento de estado: Estatística, Tabelas de fluxo, Info. de estado de enlace, Info. do hospedeiro, Info. do comutador"]
        COM["Comunicação: OpenFlow, SNMP"]
    end
    SB["API Southbound"]
    SW["Comutadores controlados por SDN"]
    APP --- NB --- CTRL
    CTRL --- SB --- SW
```

**Figura 5.16 — Cenário de controlador SDN (versão corrigida):**

```mermaid
flowchart TB
    APP["Roteamento de estado de enlace de Dijkstra"]
    subgraph CTRL["Controlador SDN"]
        IF["Interface: Grafo de rede, RESTful API, Intenção"]
        EST["Gerenciamento de estado: Info. de estado de enlace, do hospedeiro, do comutador, Estatística, Tabelas de fluxo"]
        COM["Comunicação: OpenFlow, SNMP"]
    end
    S1((s1))
    S2((s2))
    S3((s3))
    S4((s4))
    S1 -->|"1 port-status"| COM
    COM -->|"2"| EST
    EST -->|"3 notificação"| APP
    APP -->|"4 consulta estado"| EST
    APP -->|"5"| EST
    EST -->|"6 OpenFlow"| COM
    COM -->|"6"| S1
    COM -->|"6"| S2
    COM -->|"6"| S4
    S1 --- S2
    S1 --- S3
    S3 --- S4
    S4 --- S2
    S1 --- S4
```

**Figura 5.17 — Controlador OpenDaylight (versão corrigida):**

```mermaid
flowchart TB
    subgraph APP["Orquestrações e aplicações de rede"]
        ENG["Engenharia de tráfego"]
        FW["Firewall"]
        LB["Balanceamento de carga"]
    end
    NB["APIs REST / RESTCONF / NETCONF (Northbound)"]
    subgraph ODL["Controlador OpenDaylight"]
        MEL["Serviços melhorados: AAA, Descoberta de dispositivos"]
        FBN["Funções Básicas de Rede: Processamento de topologia, Ger. de comutador, Ger. de estado, Ger. de regras de repasse, Rastreador de hospedeiros"]
        SAL["Camada de abstração de serviço (SAL): armazenamento de dados operacionais e de configuração, mensagens"]
    end
    SB["Plugins de protocolos e APIs southbound"]
    PRO["OpenFlow, NETCONF, SNMP, OVSDB"]
    APP --- NB --- ODL
    ODL --- SB --- PRO
```

**Figura 5.18 — Arquitetura do controlador ONOS (versão corrigida):**

```mermaid
flowchart TB
    APP["Aplicações de controle de rede"]
    NB["Abstrações e protocolos northbound: API REST, Intenção"]
    subgraph CORE["Núcleo distribuído ONOS"]
        H["Hospedeiros"]
        P["Caminhos"]
        RF["Regras de fluxo"]
        T["Topologia"]
        D["Dispositivos"]
        E["Enlaces"]
        S["Estatística"]
    end
    SB["Abstrações e protocolos southbound: Dispositivo, Enlace, Hospedeiro, Fluxo, Pacote"]
    PRO["OpenFlow, Netconf, OVSDB"]
    SW["Comutadores da rede"]
    APP --- NB --- CORE --- SB --- PRO --- SW
```

Se ainda houver erro, ele provavelmente virá de algum recurso específico do renderizador do Obsidian (por exemplo, subgrafos com títulos entre colchetes ou rótulos de aresta entre aspas). Nesse caso, a alternativa mais segura é usar apenas `graph LR`/`graph TB` com nós e arestas simples, sem `subgraph`, como no exemplo abaixo para a Figura 5.15:

```mermaid
graph TB
    ROT[Roteamento] --- NB[API Northbound]
    CAC[Controle de acesso] --- NB
    BAL[Balanceador de carga] --- NB
    NB --- IF[Interface e abstrações do controlador]
    IF --- EST[Gerenciamento de estado]
    EST --- COM[Comunicação OpenFlow e SNMP]
    COM --- SB[API Southbound]
    SB --- SW[Comutadores controlados por SDN]
```