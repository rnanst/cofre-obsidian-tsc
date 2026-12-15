---
tags:
  - geradoPorIA
  - computação/redes
criação: 2026-11-12
obsidianUIMode: preview
---
>[!ia] Texto gerado pelo ChatGPT

## 4.1 Visão Geral da Camada de Rede

A **camada de rede** é responsável pela comunicação entre hospedeiros (dispositivos finais) em redes de computadores. Ela recebe segmentos da camada de transporte, encapsula cada um deles em um **datagrama** (pacote da camada de rede) e os encaminha pela rede até o destino.

A Figura 4.1 apresenta uma rede com dois hospedeiros, H1 e H2, conectados por diversos roteadores. O processo de comunicação funciona da seguinte maneira:
1. O hospedeiro de origem (H1) recebe os segmentos da camada de transporte.
2. Sua camada de rede encapsula cada segmento em um datagrama.
3. Os datagramas são encaminhados aos roteadores, que os transferem entre seus enlaces.
4. Ao chegar ao roteador próximo de H2, os datagramas são encaminhados ao hospedeiro de destino.
5. A camada de rede de H2 extrai os segmentos e os entrega à camada de transporte.

**Roteadores** são dispositivos responsáveis por encaminhar datagramas entre diferentes enlaces de rede. Diferentemente dos hospedeiros, eles não precisam executar as camadas de transporte e aplicação: sua função principal está na camada de rede.

A camada de rede possui duas partes fundamentais: o **plano de dados**, responsável pelo encaminhamento local dos pacotes, e o **plano de controle**, responsável por determinar os caminhos que eles devem percorrer.

### 4.1.1 Repasse e roteamento: os planos de dados e de controle

A camada de rede desempenha duas funções fundamentais: **repasse** e **roteamento**. Embora estejam relacionadas, elas representam operações diferentes.
- **Repasse (forwarding):** é a operação local realizada por um roteador para transferir um pacote de um enlace de entrada para o enlace de saída apropriado. É executado em uma escala de tempo muito curta, geralmente de nanossegundos, e costuma ser implementado em hardware. Pertence ao plano de dados.
- **Roteamento (routing):** é o processo de determinar os caminhos que os pacotes percorrerão entre a origem e o destino. É realizado por **algoritmos de roteamento**, geralmente em escalas de tempo maiores, como segundos. Pertence ao plano de controle.

Uma analogia ajuda a compreender a diferença: imagine uma viagem de carro entre dois estados. O roteamento corresponde ao planejamento da viagem, quando o motorista escolhe o caminho em um mapa. Já o repasse corresponde à decisão tomada em cada cruzamento, indicando qual estrada seguir naquele ponto.

#### Tabela de repasse

Todo roteador possui uma **tabela de repasse**, que associa valores encontrados no cabeçalho dos pacotes às interfaces de saída do roteador.

Quando um pacote chega, o roteador examina determinado campo de seu cabeçalho, utiliza esse valor para consultar a tabela e identifica a interface pela qual deverá encaminhá-lo.

Exemplo simplificado apresentado na Figura 4.2:

|Valor no cabeçalho|Interface de saída|
|---|---|
|0100|3|
|0110|2|
|0111|2|
|1001|1|

Se um pacote chegar com o valor `0110` no campo utilizado para a consulta, o roteador identificará a interface 2 como destino.

O conteúdo da tabela é determinado pelo plano de controle. Portanto, o roteamento define as informações que serão utilizadas pelo repasse.

#### Plano de controle: a abordagem tradicional

Na abordagem tradicional, cada roteador possui seu próprio componente de roteamento. Esses componentes comunicam-se entre si por meio de mensagens que seguem **protocolos de roteamento**, compartilhando informações necessárias para calcular os caminhos da rede.

Os algoritmos de roteamento utilizam essas informações para determinar os valores das tabelas de repasse dos roteadores.

Assim, nessa abordagem, as funções de repasse e roteamento estão implementadas nos próprios roteadores, embora sejam responsáveis por tarefas diferentes.

#### Plano de controle: a abordagem SDN

Uma alternativa à abordagem tradicional é a utilização de um controlador remoto para gerenciar o plano de controle.

Essa arquitetura é conhecida como **SDN (Software-Defined Networking)**, ou redes definidas por software.

Nela, o controlador remoto calcula e distribui as tabelas de repasse aos roteadores. Os roteadores ficam responsáveis principalmente pelo repasse dos pacotes, enquanto a lógica de controle é executada separadamente, no controlador.

A comunicação entre os roteadores e o controlador ocorre por meio de mensagens que transportam tabelas de repasse e outras informações de roteamento.

A principal característica da SDN é, portanto, a **separação entre o plano de dados e o plano de controle**. Essa separação permite que a lógica de controle seja implementada e modificada por software, inclusive utilizando soluções de código aberto.

#### Comparação das abordagens

|Característica|Abordagem tradicional|Abordagem SDN|
|---|---|---|
|Plano de controle|Distribuído entre os roteadores|Separado dos roteadores|
|Cálculo das tabelas|Realizado pelos componentes de roteamento dos roteadores|Realizado pelo controlador remoto|
|Repasse|Realizado nos roteadores|Realizado nos roteadores|
|Comunicação|Entre componentes de roteamento dos roteadores|Entre controlador e roteadores|

#### Representação das arquiteturas

**Abordagem tradicional:**

```mermaid
flowchart TB
    subgraph R1["Roteador 1"]
        C1["Componente de roteamento"]
        D1["Plano de dados"]
        C1 --> D1
    end

    subgraph R2["Roteador 2"]
        C2["Componente de roteamento"]
        D2["Plano de dados"]
        C2 --> D2
    end

    subgraph R3["Roteador 3"]
        C3["Componente de roteamento"]
        D3["Plano de dados"]
        C3 --> D3
    end

    C1 <-->|Informações de roteamento| C2
    C2 <-->|Informações de roteamento| C3
```

**Abordagem SDN:**

```mermaid
flowchart TB
    C["Controlador remoto"]

    C -->|Distribui tabelas| R1["Roteador 1"]
    C -->|Distribui tabelas| R2["Roteador 2"]
    C -->|Distribui tabelas| R3["Roteador 3"]

    R1 --> D1["Plano de dados"]
    R2 --> D2["Plano de dados"]
    R3 --> D3["Plano de dados"]
```

### 4.1.2 Modelo de serviço de rede

O **modelo de serviço de rede** define as características da comunicação de dados entre os hospedeiros de origem e destino. Ele determina quais garantias a camada de rede oferece durante o transporte dos pacotes.

Entre os serviços que uma camada de rede poderia oferecer, destacam-se:
- **Entrega garantida:** assegura que um pacote enviado chegará ao hospedeiro destinatário.
- **Entrega garantida com atraso limitado:** garante a entrega dentro de um intervalo de tempo especificado. Por exemplo, um pacote deve chegar em até 100 ms.
- **Entrega de pacotes na ordem:** garante que os pacotes serão recebidos na mesma sequência em que foram enviados.
- **Largura de banda mínima garantida:** assegura uma taxa mínima de transmissão entre os hospedeiros, desde que a origem respeite a taxa especificada.
- **Segurança:** permite criptografar os datagramas na origem e descriptografá-los no destino, garantindo a confidencialidade dos dados.

#### Serviço de melhor esforço

A Internet utiliza um modelo de serviço denominado **serviço de melhor esforço (best effort)**.

Nesse modelo, a camada de rede não oferece garantias de entrega, ordenação, atraso máximo ou largura de banda mínima. Isso significa que:
- Um pacote pode não chegar ao destino.
- Os pacotes podem chegar fora da ordem em que foram enviados.
- Não existe garantia de um tempo máximo para a entrega.
- Não existe garantia de uma largura de banda mínima.

Apesar da ausência dessas garantias, o serviço de melhor esforço demonstrou ser suficiente para suportar uma grande variedade de aplicações da Internet.

Isso é possível, em parte, porque outras tecnologias e protocolos podem compensar essas limitações. Por exemplo, o **DASH (Dynamic Adaptive Streaming over HTTP)** adapta a qualidade do vídeo transmitido conforme as condições disponíveis de largura de banda.

Outras arquiteturas de rede, como a **ATM**, oferecem garantias adicionais, incluindo atraso limitado e largura de banda mínima. Também foram propostas extensões para a arquitetura da Internet, como a IntServ, que busca oferecer garantias de atraso e comunicação sem congestionamento.

### Uma Visão Geral do Capítulo 4

O capítulo 4 aprofunda o estudo do plano de dados da camada de rede, abordando diferentes aspectos do funcionamento dos roteadores e do encaminhamento de pacotes.

Os assuntos são organizados da seguinte maneira:
- **Seção 4.2 – O que há dentro de um roteador?** Apresenta a arquitetura interna dos roteadores, incluindo portas de entrada e saída, elementos de comutação, processamento e filas de pacotes.
- **Seção 4.3 – O protocolo da Internet (IP): IPv4, endereçamento, IPv6 e mais.** Estuda o encaminhamento tradicional baseado no endereço IP de destino, além dos protocolos IPv4 e IPv6.
- **Seção 4.4 – Repasse generalizado.** Apresenta formas de encaminhamento que consideram diferentes campos do cabeçalho dos pacotes, permitindo também bloqueá-los, duplicá-los ou modificar informações.
- **Seção 4.5 – Middleboxes.** Apresenta dispositivos de rede que executam funções adicionais além do encaminhamento de pacotes.

#### Terminologia importante

É importante distinguir alguns termos utilizados no estudo de redes:
- **Comutação:** termo frequentemente utilizado como sinônimo de repasse, referindo-se à transferência de pacotes entre interfaces.
- **Comutador de pacotes:** dispositivo que transfere pacotes de uma interface de entrada para uma interface de saída com base em informações do cabeçalho.
- **Switch:** comutador que toma decisões de encaminhamento com base nos campos dos quadros da camada de enlace. É um dispositivo da camada 2.
- **Roteador:** comutador que toma decisões de encaminhamento com base nos campos dos datagramas da camada de rede. É um dispositivo da camada 3.

A principal diferença entre switches e roteadores está, portanto, na camada do modelo de rede utilizada para tomar as decisões de encaminhamento.

## 4.2 O que há dentro de um roteador?

Um roteador recebe datagramas por seus enlaces de entrada e os encaminha pelos enlaces de saída apropriados. Para realizar essa tarefa, possui quatro componentes principais: **portas de entrada**, **elemento de comutação**, **portas de saída** e **processador de roteamento**.

### Arquitetura de um roteador

- **Portas de entrada:** recebem os pacotes, executam o processamento das camadas física e de enlace e consultam a tabela de repasse para determinar a porta de saída.
- **Elemento de comutação:** transfere os pacotes das portas de entrada para as portas de saída determinadas.
- **Portas de saída:** armazenam temporariamente os pacotes recebidos do elemento de comutação e os transmitem pelo enlace de saída.
- **Processador de roteamento:** executa as funções do plano de controle. Em roteadores tradicionais, executa protocolos de roteamento e calcula a tabela de repasse. Em roteadores SDN, comunica-se com o controlador remoto e instala as informações recebidas.

A figura 4.4 representa esses componentes e a separação entre as funções do plano de dados e do plano de controle.

```mermaid
flowchart TB
    subgraph PC["Plano de controle — software"]
        PR["Processador de roteamento"]
    end

    subgraph PD["Plano de dados — hardware"]
        PE["Portas de entrada"]
        EC["Elemento de comutação"]
        PS["Portas de saída"]
        PE --> EC --> PS
    end

    PR -. "instala informações de repasse" .-> PE
```

As portas de entrada, o elemento de comutação e as portas de saída normalmente são implementados em **hardware**, pois precisam processar pacotes em intervalos muito curtos. Por exemplo, em um enlace de 100 Gbit/s, um datagrama de 64 bytes pode chegar a cada 5,12 nanossegundos. Esse ritmo torna inadequado realizar todo o processamento de repasse em software convencional.

O processador de roteamento, por sua vez, executa as funções de controle em uma escala de tempo maior, geralmente de milissegundos ou segundos, e costuma utilizar uma CPU tradicional.

#### Repasse baseado no destino e repasse generalizado

O roteador pode determinar a saída de um pacote de diferentes maneiras:
- **Repasse baseado no destino:** utiliza o endereço IP de destino para decidir por qual porta o pacote deve sair.
- **Repasse generalizado:** considera outros campos do cabeçalho, além do endereço de destino. A decisão pode depender, por exemplo, do endereço de origem ou de números de porta. Também pode resultar no bloqueio ou na alteração de um pacote.

O livro utiliza a analogia de um pedágio: a porta de entrada corresponde à pista e à cabine de entrada; o elemento de comutação corresponde à área do pedágio; e a porta de saída corresponde à pista pela qual o veículo deixa o local. O atendimento lento pode formar filas na entrada, enquanto uma saída muito procurada pode provocar filas na saída.

### 4.2.1 Processamento na porta de entrada e repasse baseado em destino

A porta de entrada realiza o processamento físico e de enlace, consulta a tabela de repasse e encaminha o pacote ao elemento de comutação. A figura 4.5 apresenta essas etapas.

```mermaid
flowchart LR
    A["Terminação de linha"] --> B["Processamento de enlace"]
    B --> C["Consulta à tabela de repasse"]
    C --> D["Fila de entrada"]
    D --> E["Elemento de comutação"]
```

A **tabela de repasse** é calculada e atualizada pelo processador de roteamento ou recebida de um controlador SDN remoto. Uma cópia é distribuída às placas de linha.

## 4.3 O protocolo da Internet (IP): IPv4, endereçamento, IPv6 e mais

Esta seção apresenta aspectos fundamentais do **Protocolo da Internet (IP)**, responsável pelo endereçamento e pelo repasse de datagramas na Internet. O estudo começa pelo formato do datagrama IPv4, aborda o endereçamento e os mecanismos de atribuição de endereços e, por fim, apresenta o IPv6 e a transição entre as duas versões.

## 4.3.1 Formato de datagrama IPv4

Um pacote da camada de rede é denominado **datagrama**. No IPv4, ele possui um cabeçalho com informações necessárias ao encaminhamento e à interpretação dos dados, seguido pela carga útil, que geralmente contém um segmento TCP ou UDP.

A figura 4.17 apresenta o formato do cabeçalho IPv4. Seus principais campos são:

|Campo|Função|
|---|---|
|**Versão**|Identifica a versão do protocolo IP. No IPv4, seu valor é 4.|
|**Comprimento do cabeçalho**|Indica o tamanho do cabeçalho, necessário porque ele pode conter opções de tamanho variável.|
|**Tipo de serviço (TOS)**|Permite diferenciar tipos de tráfego e indicar características de serviço. Alguns de seus bits são usados pela Notificação Explícita de Congestionamento (ECN).|
|**Comprimento do datagrama**|Informa o tamanho total do datagrama, incluindo cabeçalho e dados. O campo possui 16 bits, permitindo um tamanho máximo teórico de 65.535 bytes.|
|**Identificador, flags e deslocamento de fragmentação**|Controlam a fragmentação de datagramas grandes em unidades menores e sua remontagem no destino.|
|**Tempo de vida (TTL)**|Limita o número de roteadores pelos quais o datagrama pode passar. É decrementado a cada roteador e, quando chega a zero, o datagrama é descartado.|
|**Protocolo**|Identifica o protocolo da camada superior ao qual os dados devem ser entregues, como TCP (valor 6) ou UDP (valor 17).|
|**Soma de verificação do cabeçalho**|Permite detectar erros nos bits do cabeçalho IPv4. É recalculada pelos roteadores porque alguns campos, como o TTL, são modificados.|
|**Endereços IP de origem e destino**|Identificam as interfaces de origem e destino do datagrama. Cada endereço possui 32 bits.|
|**Opções**|Permitem acrescentar informações opcionais ao cabeçalho. São pouco utilizadas.|
|**Dados**|Contêm a carga útil do datagrama, normalmente um segmento da camada de transporte.|

O cabeçalho IPv4 normalmente possui **20 bytes**, quando não há opções. Se transportar um segmento TCP com cabeçalho de 20 bytes, o datagrama terá pelo menos 40 bytes de sobrecarga, além dos dados da aplicação.

### Fragmentação

A **fragmentação** ocorre quando um datagrama IP é dividido em unidades menores para que possa atravessar um enlace que não comporta seu tamanho original. Os fragmentos são encaminhados independentemente e remontados no hospedeiro de destino.

Os campos identificador, flags e deslocamento de fragmentação permitem reconhecer os fragmentos e reconstruir o datagrama original.

### Tempo de vida (TTL)

O campo **TTL (Time to Live)** impede que datagramas permaneçam circulando indefinidamente na rede, por exemplo, em decorrência de um laço de roteamento. Cada roteador decrementa seu valor. Quando ele chega a zero, o datagrama é descartado.

### Protocolo e soma de verificação

O campo **Protocolo** permite que o hospedeiro de destino identifique qual protocolo de transporte deve receber a carga útil do datagrama. Por exemplo, o valor 6 indica TCP e o valor 17 indica UDP.

A **soma de verificação do cabeçalho** detecta erros nos bits do cabeçalho. Como o TTL é alterado em cada roteador, a soma precisa ser recalculada durante o encaminhamento.

Essa verificação não substitui a realizada pelo TCP ou UDP: a soma do IPv4 cobre somente o cabeçalho IP, enquanto a verificação da camada de transporte abrange o segmento.

## 4.3.2 Endereçamento IPv4

Um **endereço IP** é associado a uma interface de rede, e não diretamente ao equipamento que a contém. Um hospedeiro normalmente possui uma interface de rede, enquanto um roteador possui várias, uma para cada enlace ao qual está conectado.

No IPv4, cada endereço possui **32 bits**, o que permite aproximadamente 4,3 bilhões de combinações. A representação mais comum é a **notação decimal pontuada**, na qual os 32 bits são divididos em quatro grupos de 8 bits, convertidos para números decimais e separados por pontos.

Por exemplo:

|Representação|Endereço|
|---|---|
|Decimal pontuada|`193.32.216.9`|
|Binária|`11000001 00100000 11011000 00001001`|

### Interfaces e sub-redes

Uma **sub-rede** é uma rede que interconecta interfaces sem a presença de um roteador entre elas. As interfaces de uma mesma sub-rede compartilham um prefixo de endereço IP.

A figura 4.18 apresenta um roteador conectado a três sub-redes:

|Sub-rede|Interfaces|
|---|---|
|`223.1.1.0/24`|`223.1.1.1`, `223.1.1.2`, `223.1.1.3` e `223.1.1.4`|
|`223.1.2.0/24`|`223.1.2.1`, `223.1.2.2` e `223.1.2.9`|
|`223.1.3.0/24`|`223.1.3.1`, `223.1.3.2` e `223.1.3.27`|

O sufixo `/24` indica que os 24 bits mais significativos identificam a sub-rede. Os oito bits restantes identificam as interfaces dentro dela.

A figura 4.20 amplia esse exemplo, mostrando três roteadores interconectados. Nesse cenário, além das três sub-redes que conectam os hospedeiros aos roteadores, existem outras três sub-redes formadas pelos enlaces entre os próprios roteadores: `223.1.9.0/24`, `223.1.8.0/24` e `223.1.7.0/24`.

Para identificar as sub-redes de uma topologia, o procedimento consiste em separar conceitualmente cada interface de seu equipamento. Cada conjunto de interfaces conectadas sem um roteador intermediário constitui uma sub-rede.

### Roteamento interdomínio sem classes (CIDR)

O **CIDR (Classless Interdomain Routing)** é uma estratégia de atribuição de endereços que divide um endereço IP em duas partes: o **prefixo de rede** e os bits restantes, utilizados para identificar interfaces dentro da organização.

Sua notação é `a.b.c.d/x`, em que `x` indica quantos bits iniciais pertencem ao prefixo de rede.

Por exemplo, em `200.23.16.0/20`, os primeiros 20 bits identificam o bloco de rede. Os bits restantes podem ser utilizados para identificar sub-redes e interfaces.

O CIDR permite distribuir blocos de endereços de tamanhos variados, evitando o desperdício associado ao antigo **endereçamento com classes**:
- **Classe A:** prefixo de 8 bits.
- **Classe B:** prefixo de 16 bits.
- **Classe C:** prefixo de 24 bits.

O sistema com classes era pouco flexível. Uma organização com aproximadamente dois mil hospedeiros, por exemplo, precisava receber um bloco de classe B, capaz de acomodar mais de 65 mil interfaces. Grande parte dos endereços ficava sem utilização.

O CIDR permite ajustar o tamanho do bloco à necessidade de cada organização.

### Agregação de endereços

A **agregação de endereços**, também chamada de agregação ou resumo de rotas, permite que um ISP anuncie um único prefixo para representar vários blocos de endereços menores.

A figura 4.21 ilustra um ISP que anuncia o bloco `200.23.16.0/20`, abrangendo oito organizações, cada uma com um bloco `/23`. Os roteadores externos não precisam conhecer individualmente todas essas organizações: basta conhecer o prefixo anunciado pelo ISP.

A figura 4.22 apresenta uma situação em que uma organização muda de provedor, mas mantém seu bloco de endereços. O novo ISP anuncia uma rota mais específica para esse bloco. Quando os roteadores encontram anúncios que se sobrepõem, aplicam a **concordância do prefixo mais longo**, encaminhando os pacotes pelo anúncio mais específico.

### Endereço de difusão

O endereço `255.255.255.255` é o **endereço de difusão limitada** do IPv4. Quando um hospedeiro envia um datagrama para esse endereço, a mensagem é entregue a todos os hospedeiros da mesma sub-rede. Roteadores normalmente não encaminham essa difusão para outras sub-redes.

### Obtenção de um bloco de endereços

Uma organização pode obter um bloco de endereços IP por meio de seu ISP, que distribui partes de um bloco maior recebido anteriormente.

A figura 4.21 exemplifica essa distribuição: o ISP possui `200.23.16.0/20` e divide esse espaço em oito blocos `/23`, atribuindo um a cada organização.

A administração global dos endereços IP é coordenada pela **ICANN (Internet Corporation for Assigned Names and Numbers)**. Ela aloca blocos a registros regionais, como ARIN, RIPE, APNIC e LACNIC, responsáveis pela administração dos endereços em suas respectivas regiões.

### Obtenção de um endereço de hospedeiro: o protocolo de configuração dinâmica de hospedeiros (DHCP)

O **DHCP (Dynamic Host Configuration Protocol)** permite que um hospedeiro obtenha automaticamente um endereço IP e outras informações de configuração da rede.

Além do endereço IP, o DHCP pode fornecer:
- Máscara de sub-rede.
- Endereço do roteador padrão (*default gateway*).
- Endereço do servidor DNS local.
- Tempo de concessão do endereço.

O endereço pode ser mantido para determinado hospedeiro em conexões futuras ou atribuído temporariamente, podendo mudar quando ele se conecta a outra rede.

O DHCP é especialmente útil em redes nas quais os dispositivos entram e saem com frequência, como redes sem fio de universidades e redes residenciais.

#### Funcionamento do DHCP

O DHCP utiliza o modelo **cliente-servidor**. O cliente é o hospedeiro que solicita as informações de configuração, enquanto o servidor é responsável por disponibilizá-las.

O processo básico possui quatro etapas, ilustradas na figura 4.24:
1. **Descoberta do servidor DHCP:** o cliente envia uma mensagem de descoberta por difusão, pois ainda não conhece o endereço do servidor.
2. **Oferta do servidor DHCP:** um ou mais servidores respondem oferecendo um endereço IP e os parâmetros de configuração.
3. **Solicitação DHCP:** o cliente escolhe uma oferta e envia uma mensagem solicitando os parâmetros correspondentes.
4. **DHCP ACK:** o servidor confirma a solicitação e informa que o endereço foi concedido.

```mermaid
sequenceDiagram
    participant C as Cliente DHCP
    participant S as Servidor DHCP

    C->>S: DHCP Discover
    S-->>C: DHCP Offer
    C->>S: DHCP Request
    S-->>C: DHCP ACK
```

O endereço é concedido por um período chamado **tempo de concessão** (*lease time*). Antes de sua expiração, o cliente pode solicitar a renovação.

O DHCP também apresenta uma limitação relacionada à mobilidade: quando um dispositivo muda de sub-rede, normalmente recebe um novo endereço IP. Isso pode interromper conexões TCP que estavam em andamento.

## 4.3.3 Tradução de endereços de rede (NAT)

A **NAT (Network Address Translation)** permite que vários dispositivos de uma rede privada compartilhem um único endereço IP público ao se comunicarem com a Internet.

Uma rede privada utiliza endereços que só possuem significado dentro dela. O bloco `10.0.0.0/8`, por exemplo, é reservado para esse tipo de utilização. Como diferentes redes podem utilizar os mesmos endereços privados, eles não podem ser usados diretamente como endereços de origem ou destino na Internet global.

O roteador NAT resolve essa questão modificando os endereços IP e os números de porta dos datagramas que atravessam a fronteira entre a rede privada e a Internet.

### Funcionamento da NAT

A figura 4.25 apresenta uma rede residencial que utiliza o bloco `10.0.0.0/24`. O roteador possui um endereço público, `138.76.29.7`, utilizado na comunicação com a Internet.

Quando um hospedeiro interno envia um datagrama, o roteador NAT substitui seu endereço IP de origem pelo endereço público do roteador e também substitui a porta de origem por um número de porta disponível. Essas informações são registradas em uma **tabela de tradução NAT**.

Exemplo simplificado:

|Informação|Antes da tradução|Depois da tradução|
|---|---|---|
|Endereço IP de origem|`10.0.0.1`|`138.76.29.7`|
|Porta de origem|`3345`|`5001`|
|Endereço IP de destino|`128.119.40.186`|`128.119.40.186`|
|Porta de destino|`80`|`80`|

Quando o servidor responde, o datagrama chega ao endereço público do roteador, utilizando a porta `5001`. O roteador consulta sua tabela NAT, identifica o hospedeiro interno correspondente e restaura o endereço e a porta de destino originais.

```mermaid
flowchart LR
    A["Hospedeiro privado<br/>10.0.0.1:3345"] --> B["Roteador NAT<br/>138.76.29.7:5001"]
    B --> C["Servidor na Internet<br/>128.119.40.186:80"]
    C --> B
    B --> A
```

Como o campo de número de porta possui 16 bits, a NAT pode utilizar milhares de portas distintas para identificar conexões simultâneas que compartilham o mesmo endereço público.

### Considerações sobre a NAT

A NAT é amplamente utilizada, mas também apresenta limitações.

Uma delas é que os números de porta foram originalmente concebidos para identificar processos, não para identificar hospedeiros. A alteração desses números pode dificultar conexões iniciadas de fora da rede privada, como ocorre em algumas aplicações P2P e servidores residenciais.

Existem mecanismos específicos de **travessia da NAT**, desenvolvidos para permitir essas comunicações.

Outra crítica diz respeito à arquitetura da Internet: como a NAT modifica campos de protocolos de diferentes camadas, ela interfere na comunicação direta entre hospedeiros e ultrapassa a função tradicional de um roteador IP.

## 4.3.4 IPv6

O **IPv6** foi desenvolvido como sucessor do IPv4, principalmente para ampliar o espaço de endereços disponíveis. O IPv4 utiliza endereços de 32 bits, enquanto o IPv6 utiliza endereços de 128 bits, permitindo uma quantidade muito maior de endereços.

Além da ampliação do espaço de endereçamento, o IPv6 simplifica o cabeçalho e modifica algumas funcionalidades para permitir um processamento mais eficiente pelos roteadores.

### Formato do datagrama IPv6

A figura 4.26 apresenta o cabeçalho IPv6, que possui tamanho fixo de 40 bytes. Suas principais características são:
- **Capacidade de endereçamento expandida:** endereços de 128 bits, em vez de 32 bits.
- **Cabeçalho simplificado:** vários campos do IPv4 foram removidos ou tornados opcionais.
- **Rotulação de fluxo:** permite identificar datagramas pertencentes a um fluxo que pode exigir tratamento especial, como transmissões de áudio e vídeo.

O cabeçalho IPv6 contém os seguintes campos:

|Campo|Função|
|---|---|
|**Versão**|Identifica a versão do protocolo, com valor 6.|
|**Classe de tráfego**|Permite diferenciar o tratamento de determinados tipos de tráfego.|
|**Rótulo de fluxo**|Identifica um fluxo de datagramas que pode receber tratamento especial.|
|**Comprimento da carga útil**|Informa o tamanho, em bytes, dos dados que seguem o cabeçalho fixo.|
|**Próximo cabeçalho**|Identifica o protocolo ou cabeçalho seguinte, como TCP ou UDP.|
|**Limite de saltos**|É decrementado a cada roteador, evitando que datagramas circulem indefinidamente.|
|**Endereço de origem**|Identifica a interface de origem, utilizando 128 bits.|
|**Endereço de destino**|Identifica a interface de destino, utilizando 128 bits.|
|**Dados**|Contêm a carga útil do datagrama.|

O IPv6 também introduz o endereço **anycast**, que permite entregar um datagrama a qualquer hospedeiro pertencente a determinado grupo. Isso pode ser utilizado, por exemplo, para alcançar um servidor disponível entre várias cópias de um mesmo serviço.

### Diferenças entre IPv4 e IPv6

Algumas funcionalidades do IPv4 foram removidas ou modificadas no IPv6 para simplificar o processamento:
- **Fragmentação e remontagem:** roteadores intermediários não fragmentam datagramas IPv6. Se um pacote for grande demais para o enlace, o roteador o descarta e envia uma mensagem ICMP de erro ao remetente, que poderá transmitir datagramas menores.
- **Soma de verificação do cabeçalho:** foi removida, pois outras camadas já realizam verificações de erro. Isso também evita o recálculo da soma a cada roteador.
- **Opções:** não fazem mais parte do cabeçalho básico. São tratadas por cabeçalhos de extensão, identificados pelo campo Próximo cabeçalho.

Essas alterações resultam em um cabeçalho de tamanho fixo, facilitando o processamento dos datagramas pelos roteadores.

### Transição do IPv4 para o IPv6

A transição entre IPv4 e IPv6 apresenta um problema de compatibilidade: sistemas que utilizam IPv6 podem ser preparados para lidar com datagramas IPv4, mas equipamentos que implementam apenas IPv4 não conseguem interpretar datagramas IPv6.

Uma substituição simultânea de todos os dispositivos da Internet seria inviável. Por isso, uma das técnicas utilizadas é o **tunelamento**.

#### Tunelamento

O **tunelamento** permite transportar um datagrama de um protocolo dentro de outro datagrama. No contexto da transição para IPv6, um datagrama IPv6 é encapsulado dentro da carga útil de um datagrama IPv4.

A figura 4.27 apresenta dois roteadores IPv6 conectados por uma rede intermediária que utiliza IPv4:
1. O roteador IPv6 de origem encapsula o datagrama IPv6 dentro de um datagrama IPv4.
2. Os roteadores intermediários IPv4 encaminham esse datagrama como qualquer outro pacote IPv4, sem precisar interpretar seu conteúdo IPv6.
3. O roteador IPv6 de destino recebe o datagrama IPv4, identifica que sua carga útil contém um datagrama IPv6 e o extrai.
4. O datagrama IPv6 original continua seu percurso até o destino.

```mermaid
flowchart LR
    A["Origem IPv6"] --> B["Roteador IPv6"]
    B --> C["Rede intermediária IPv4"]
    C --> D["Roteador IPv6"]
    D --> E["Destino IPv6"]

    subgraph T["Túnel IPv4"]
        C
    end
```

O encapsulamento permite que redes IPv6 se comuniquem mesmo quando existem redes IPv4 entre elas, sem exigir que todos os roteadores intermediários sejam atualizados simultaneamente.

## 4.4 Repasse generalizado e SDN

Na Seção 4.2.1, vimos que o **repasse baseado em destino** utiliza duas etapas: primeiro, consulta o endereço IP de destino do pacote; depois, encaminha-o pela porta de saída indicada na tabela de repasse. Nesta seção, estudaremos um modelo mais abrangente, chamado **repasse generalizado**, que permite tomar decisões com base em diferentes campos dos cabeçalhos dos protocolos.

Nesse modelo, a operação é organizada pelo princípio **combinação mais ação**:
- **Combinação:** identifica pacotes a partir de valores específicos de seus cabeçalhos.
- **Ação:** determina o que deve ser feito com os pacotes que correspondem aos critérios definidos.

As ações possíveis incluem encaminhar pacotes por uma ou mais portas, distribuir o tráfego entre interfaces, modificar campos dos cabeçalhos, descartar pacotes ou enviá-los a servidores para processamento adicional. Essas operações permitem implementar funções como NAT, firewalls, inspeção profunda de pacotes e balanceamento de carga.

Como as decisões podem utilizar informações das camadas de rede e de enlace, os dispositivos que realizam esse processamento são chamados de **comutadores de pacotes**, em vez de serem classificados exclusivamente como roteadores ou switches.

A Figura 4.28 ilustra essa arquitetura: cada comutador possui uma tabela local de combinação mais ação, enquanto um **controlador remoto** calcula, instala e atualiza as regras utilizadas pelos dispositivos. Essa separação entre o controle da rede e o encaminhamento dos pacotes é uma característica importante das redes definidas por software (SDN).

### Tabela de fluxo do OpenFlow

O **OpenFlow** é um padrão que ajudou a estabelecer o modelo de controladores remotos e de repasse baseado em combinação mais ação. Sua tabela de combinação mais ação é chamada de **tabela de fluxo**.

Cada entrada dessa tabela contém três elementos:
- **Valores de combinação:** especificam os campos do cabeçalho que devem ser comparados com os valores dos pacotes recebidos.
- **Contadores:** registram informações sobre os pacotes que correspondem à regra, como a quantidade de pacotes e o tempo desde a última atualização.
- **Ações:** determinam o processamento aplicado aos pacotes correspondentes.

Quando um pacote não corresponde a nenhuma entrada, ele pode ser descartado ou enviado ao controlador remoto para processamento. A tabela de fluxo também funciona como uma **interface de programação de aplicações (API)**, pois permite configurar o comportamento de cada comutador.

### 4.4.1 Combinação

A combinação consiste em verificar se os valores dos campos de cabeçalho de um pacote correspondem aos critérios definidos em uma entrada da tabela de fluxo.

O OpenFlow 1.0 permite utilizar campos de três camadas da pilha de protocolos:
- **Camada de enlace:** porta de ingresso, endereços MAC de origem e destino, tipo Ethernet, identificador VLAN e prioridade VLAN.
- **Camada de rede:** endereços IP de origem e destino, protocolo IP e tipo de serviço IP (ToS).
- **Camada de transporte:** números das portas TCP ou UDP de origem e destino.

A Figura 4.29 apresenta esses campos e sua distribuição entre as camadas. Como a combinação pode considerar informações de diferentes níveis da pilha, um dispositivo compatível com OpenFlow pode realizar tanto funções típicas de roteadores quanto de switches.

As entradas também podem utilizar **curingas**, que permitem aceitar diferentes valores de determinado campo. Por exemplo, o padrão `128.119.*.*` corresponde a endereços IP cujos 16 primeiros bits representam o prefixo `128.119`.

Cada entrada possui uma **prioridade**. Quando um pacote corresponde a mais de uma regra, é selecionada aquela de maior prioridade.

Nem todos os campos dos cabeçalhos podem ser utilizados na combinação. No OpenFlow 1.0, por exemplo, não é possível criar regras com base no TTL ou no comprimento do datagrama. Essa limitação procura equilibrar a funcionalidade oferecida e a complexidade da abstração: a tabela precisa permitir diferentes operações sem se tornar excessivamente complexa.

### 4.4.2 Ação

Uma entrada da tabela de fluxo pode conter zero ou mais ações. Quando há várias, elas são executadas na ordem especificada.

As ações mais importantes são:
- **Repasse:** encaminha o pacote para uma porta de saída específica, para todas as portas (exceto a de entrada) ou para um grupo de portas selecionadas. Também é possível enviá-lo ao controlador remoto, que pode processá-lo, atualizar as regras e devolvê-lo ao comutador.
- **Descarte:** elimina o pacote. Uma entrada sem ações determina que os pacotes correspondentes sejam descartados.
- **Modificação de campos:** altera valores de campos dos cabeçalhos antes do encaminhamento. No OpenFlow 1.0, podem ser modificados dez campos apresentados na Figura 4.29, abrangendo as camadas de enlace, rede e transporte, com exceção do campo de protocolo IP.

### 4.4.3 Exemplos de combinação mais ação do OpenFlow em ação

Para demonstrar o funcionamento do repasse generalizado, o livro utiliza uma rede com seis hospedeiros (`h1` a `h6`), três comutadores de pacotes (`s1`, `s2` e `s3`) e um controlador OpenFlow. Cada comutador possui quatro interfaces locais, numeradas de 1 a 4.

A Figura 4.30 representa essa rede. Os hospedeiros estão distribuídos entre os comutadores e possuem endereços IP organizados em três redes: `10.1.0.*`, `10.2.0.*` e `10.3.0.*`.

#### Um primeiro exemplo: repasse simples

O primeiro cenário estabelece que pacotes enviados por `h5` ou `h6` com destino a `h3` ou `h4` devem seguir de `s3` para `s1` e, depois, de `s1` para `s2`. Assim, o tráfego evita o enlace direto entre `s3` e `s2`.

Para implementar esse comportamento, são necessárias regras nos três comutadores:

|Comutador|Condição de combinação|Ação|
|---|---|---|
|`s3`|IP de origem `10.3.*.*` e destino `10.2.*.*`|Repasse pela porta 3|
|`s1`|Porta de ingresso 1, IP de origem `10.3.*.*` e destino `10.2.*.*`|Repasse pela porta 4|
|`s2`|Porta de ingresso 2 e destino `10.2.0.3`|Repasse pela porta 3|
|`s2`|Porta de ingresso 2 e destino `10.2.0.4`|Repasse pela porta 4|

O exemplo demonstra como regras instaladas em diferentes comutadores podem determinar o caminho percorrido pelos pacotes na rede.

#### Um segundo exemplo: balanceamento de carga

O segundo cenário apresenta um **balanceamento de carga**, no qual o caminho escolhido depende tanto do endereço de destino quanto da porta pela qual o pacote entrou no comutador.

Os pacotes enviados por `h3` com destino à rede `10.1.*.*` devem seguir pelo enlace direto entre `s2` e `s1`. Já os pacotes enviados por `h4` para essa mesma rede devem passar por `s3` antes de chegar a `s1`.

As regras necessárias em `s2` são:

|Condição de combinação|Ação|
|---|---|
|Porta de ingresso 3 e destino `10.1.*.*`|Repasse pela porta 2|
|Porta de ingresso 4 e destino `10.1.*.*`|Repasse pela porta 1|

Também são necessárias regras em `s1` e `s3` para completar os caminhos até os hospedeiros de destino.

Esse comportamento não poderia ser implementado apenas com o repasse baseado no endereço IP de destino, pois os pacotes têm o mesmo destino, mas devem seguir caminhos diferentes conforme sua origem.

#### Um terceiro exemplo: firewalls

No terceiro cenário, o comutador `s2` deve aceitar apenas o tráfego enviado por hospedeiros conectados a `s3`.

As regras de `s2` permitem o encaminhamento de pacotes que tenham endereço IP de origem `10.3.*.*` e destino correspondente a um dos dois hospedeiros conectados a `s2`:

|Condição de combinação|Ação|
|---|---|
|Origem `10.3.*.*` e destino `10.2.0.3`|Repasse pela porta 3|
|Origem `10.3.*.*` e destino `10.2.0.4`|Repasse pela porta 4|

Como não existem outras regras de encaminhamento, os pacotes que não correspondem a essas condições não são repassados. Dessa forma, as tabelas de fluxo implementam uma política de filtragem semelhante à de um **firewall**.

#### Programabilidade dos comutadores

Os exemplos mostram que o repasse generalizado permite implementar diferentes comportamentos lógicos por meio da configuração das tabelas de fluxo. Entre eles estão roteamento, comutação na camada 2, firewalls, balanceamento de carga e **redes virtuais**, que são redes logicamente separadas, embora compartilhem os mesmos enlaces e comutadores físicos.

As tabelas de fluxo oferecem uma forma limitada de **programabilidade**, pois permitem definir como os pacotes devem ser processados com base em condições e ações predefinidas.

Uma abordagem ainda mais flexível é a linguagem **P4 (Programming Protocol-Independent Packet Processors)**, que permite descrever o processamento de pacotes utilizando recursos de linguagens de programação, como variáveis, operações aritméticas, funções e expressões condicionais. Ela foi desenvolvida para permitir a programação de processadores de pacotes de maneira mais abrangente.

## 4.5 Middleboxes

Os roteadores são responsáveis principalmente por encaminhar datagramas IP até seus destinos. Entretanto, existem outros dispositivos intermediários que executam funções adicionais durante o tráfego de dados. Esses dispositivos são chamados de **middleboxes**.

Segundo a definição do RFC 3234, uma middlebox é qualquer dispositivo intermediário que realiza funções além das operações tradicionais de um roteador IP no caminho entre um hospedeiro de origem e um hospedeiro de destino.

Podemos agrupar suas funções em três categorias principais:

- **Tradução de endereços (NAT):** modifica endereços IP e números de porta nos cabeçalhos dos datagramas, permitindo, por exemplo, o uso de endereços privados em redes locais.
- **Serviços de segurança:** incluem firewalls, que bloqueiam tráfego com base em regras; sistemas de detecção de intrusão (IDS), que identificam padrões suspeitos; e mecanismos de inspeção profunda de pacotes (DPI), que analisam o conteúdo dos pacotes. Também existem filtros de e-mail que identificam mensagens indesejadas ou maliciosas.
- **Aprimoramento de desempenho:** inclui compressão, armazenamento em cache de conteúdo e balanceamento de carga entre servidores, distribuindo as solicitações para melhorar o atendimento.

Esses dispositivos podem analisar informações de diferentes camadas da pilha de protocolos. Por exemplo, um NAT modifica campos das camadas de rede e transporte, enquanto um filtro de e-mail pode analisar o conteúdo de mensagens da camada de aplicação.

### Virtualização das funções de rede

A multiplicação de middleboxes aumenta os custos de aquisição, operação e manutenção da infraestrutura. Tradicionalmente, cada função poderia depender de equipamentos especializados, softwares próprios e procedimentos específicos de gerenciamento.

Uma alternativa é a **virtualização das funções de rede (NFV, do inglês *Network Functions Virtualization*)**. Essa abordagem utiliza hardware genérico de rede, computação e armazenamento, executando as funções de rede por meio de software especializado sobre uma plataforma comum.

Outra possibilidade é transferir essas funcionalidades para serviços hospedados na nuvem.

### Princípios na prática: princípios arquitetônicos da Internet

A seção apresenta princípios que ajudam a explicar a arquitetura da Internet. De acordo com o RFC 1958, três ideias fundamentais orientam essa arquitetura:

- **Conectividade:** o objetivo principal é permitir a comunicação entre dispositivos.
- **Protocolo IP:** a conectividade é viabilizada por um protocolo comum na camada de rede.
- **Inteligência fim a fim:** a maior parte da complexidade deve estar nos dispositivos das extremidades da comunicação, e não escondida no núcleo da rede.

Dois conceitos ajudam a compreender essas ideias: a ampulheta IP e o argumento fim a fim.

#### A ampulheta IP

A **ampulheta IP** é uma representação da arquitetura da Internet que destaca o papel central do protocolo IP na comunicação entre diferentes tecnologias de rede.

A arquitetura possui muitos protocolos nas camadas física, de enlace, transporte e aplicação. Entretanto, o IP ocupa uma posição central: diferentes tecnologias das camadas inferiores podem transportar datagramas IP, enquanto diversos protocolos e aplicações podem utilizar os serviços oferecidos por ele.

A Figura 4.31 representa essa estrutura:

- **Acima da cintura:** existem vários protocolos de transporte e aplicação, como TCP, UDP, HTTP, SMTP e QUIC.
- **Na cintura:** está o protocolo IP, que fornece um serviço comum de comunicação.
- **Abaixo da cintura:** existem diferentes tecnologias de enlace e transmissão, como Ethernet, Wi-Fi, Bluetooth, redes celulares, cobre e fibra óptica.

```mermaid
flowchart TB
    subgraph Superior["Camadas superiores"]
        A["Aplicações: HTTP, SMTP, QUIC..."]
        T["Transporte: TCP, UDP..."]
    end

    IP["Camada de rede: IP"]

    subgraph Inferior["Tecnologias inferiores"]
        E["Ethernet, Wi-Fi, Bluetooth..."]
        F["Cobre, rádio, fibra óptica..."]
    end

    A --> T
    T --> IP
    IP --> E
    E --> F
```

A principal vantagem dessa arquitetura é oferecer uma **interface de serviço uniforme** para as camadas superiores, ocultando as diferenças entre as tecnologias de rede subjacentes. Assim, uma aplicação pode se comunicar pela Internet sem precisar conhecer os detalhes da tecnologia física ou de enlace utilizada em cada trecho do caminho.

A simplicidade relativa do IP e sua implementação universal facilitaram a integração de redes muito diferentes, contribuindo para o crescimento da Internet.

Entretanto, o crescimento das middleboxes introduz funcionalidades adicionais no caminho dos pacotes. Isso pode tornar a arquitetura mais complexa e, em certo sentido, ampliar a cintura originalmente estreita da ampulheta IP.

#### O argumento fim a fim

O **argumento fim a fim** defende que determinadas funcionalidades devem ser implementadas nos dispositivos que estão nas extremidades da comunicação, pois somente eles possuem informações suficientes para garantir que essas funções sejam executadas corretamente.

A ideia não significa que os dispositivos intermediários nunca devam oferecer funcionalidades adicionais. Significa que, quando uma função depende do conhecimento completo da aplicação ou da comunicação, sua implementação nas extremidades é indispensável.

Um exemplo é a **transferência confiável de dados**. Pacotes podem ser perdidos durante o percurso pela rede, inclusive devido a falhas em roteadores ou enlaces. Embora alguns protocolos da camada de enlace ofereçam mecanismos locais de detecção e recuperação de erros, eles não garantem a entrega correta de todos os dados entre os hospedeiros.

Por isso, a confiabilidade precisa ser implementada nos pontos finais. O TCP, por exemplo, utiliza mecanismos de controle de erros e retransmissão para oferecer uma comunicação confiável entre os hospedeiros.

Em síntese, os dispositivos intermediários podem contribuir para o desempenho e a segurança, mas não substituem as funcionalidades que precisam ser garantidas de ponta a ponta.
