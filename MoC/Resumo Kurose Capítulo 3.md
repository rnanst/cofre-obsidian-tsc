---
tags:
  - geradoPorIA
  - computação/redes
criação: 2026-11-12
obsidianUIMode: preview
---
>[!ia] Texto gerado pelo Gemini

## 3.1 Introdução e Serviços de Camada de Transporte

A **camada de transporte** localiza-se entre a camada de aplicação e a camada de rede na pilha de protocolos, tendo o papel fundamental de fornecer **comunicação lógica** diretamente entre **processos de aplicação** que rodam em **hospedeiros** (sistemas finais) diferentes.
- **Comunicação lógica:** Do ponto de vista da aplicação, os processos nos hospedeiros parecem estar conectados diretamente, embora possam estar separados por diversos roteadores e tipos de enlace ao redor do planeta.
- **Funcionamento:** No lado remetente, a camada de transporte converte as mensagens recebidas da aplicação em **segmentos de camada de transporte** (ou **segmentos**), adicionando um cabeçalho e repassando-os à camada de rede. No lado destinatário, os segmentos são processados e entregues à aplicação correspondente. Os roteadores intermediários atuam apenas na camada de rede e não examinam os campos de transporte.

### 3.1.1 Relação entre as camadas de transporte e de rede

Enquanto a camada de transporte fornece comunicação lógica entre *processos*, a camada de rede fornece comunicação lógica entre *hospedeiros*.

Para ilustrar essa diferença, imagine duas casas (hospedeiros) em costas opostas dos EUA, cada uma com uma dúzia de crianças (processos) que trocam cartas semanalmente. Duas crianças encarregadas de coletar e distribuir a correspondência internamente (**Ann e Bill**) representam o **protocolo de camada de transporte**, enquanto o **serviço postal** tradicional e os carteiros representam o **protocolo de camada de rede** (como o **IP**).
- **Resumo da analogia:**
- **Mensagens de aplicação** = Cartas em envelopes
- **Processos** = Primos
- **Hospedeiros (sistemas finais)** = Casas
- **Protocolo de camada de transporte** = Ann e Bill (responsáveis pelo trabalho interno fim a fim)
- **Protocolo de camada de rede** = Serviço postal (responsável pelo transporte entre as residências)

Embora os serviços do transporte sejam limitados pelo modelo de serviço da camada de rede subjacente (por exemplo, se o IP não garante atraso ou largura de banda, o transporte também não pode garantir), determinados recursos podem ser adicionados no transporte, como **transferência confiável de dados** e **criptografia** (para garantir sigilo mesmo em redes não confiáveis).

### 3.1.2 Visão geral da camada de transporte na Internet

A Internet disponibiliza dois protocolos de transporte distintos para as aplicações escolherem ao criar seus **sockets**:
1. **UDP (User Datagram Protocol - Protocolo de Datagrama de Usuário):** Um serviço não confiável e **não orientado para conexão**. Ele realiza apenas o mínimo necessário: multiplexação/demultiplexação de processos e verificação de integridade (erros). Não exige apresentação prévia ("handshake") e não possui controle de congestionamento, sendo muito utilizado em aplicações em tempo real (como streaming de vídeo, DNS e telefonia IP).
2. **TCP (Transmission Control Protocol - Protocolo de Controle de Transmissão):** Um serviço confiável e **orientado para conexão**. Utiliza números de sequência, reconhecimentos, temporizadores e **controle de fluxo** para garantir que os dados cheguem corretos e em ordem. Também implementa **controle de congestionamento** para evitar a saturação da rede. É o protocolo padrão para e-mail (SMTP), web (HTTP) e transferência de arquivos (FTP).

## 3.2 Multiplexação e Demultiplexação

O serviço de **multiplexação** e **demultiplexação** é responsável por estender a entrega de dados de hospedeiro para hospedeiro (fornecida pela camada de rede) para uma entrega **processo a processo** para as aplicações que rodam nesses hospedeiros.
- **Demultiplexação:** No hospedeiro de destino, a camada de transporte recebe segmentos da camada de rede e entrega os dados ao **socket** apropriado do processo correspondente.
- **Multiplexação:** No hospedeiro de origem, consiste em reunir pedaços de dados provenientes de diferentes sockets, encapsulá-los com informações de cabeçalho para formar os segmentos e passá-los para a camada de rede.

Cada socket possui um identificador exclusivo cujo formato depende de o protocolo ser UDP ou TCP.

```mermaid
graph TD
    A[Camada de Rede / Datagrama] -->|Demultiplexação| B[Camada de Transporte]
    B --> C[Socket / Porta 1]
    B --> D[Socket / Porta 2]
    C --> E[Processo P1]
    D --> F[Processo P2]
    
    G[Processo P1 / P2] -->|Multiplexação| B
    B -->|Segmento com Portas| A
```

### O Uso das Portas

Para que a demultiplexação funcione, os segmentos de transporte possuem campos especiais no cabeçalho: o **número da porta de origem** e o **número da porta de destino** (com números de 16 bits, variando de 0 a 65535).
- **Portas bem conhecidas:** Os números entre 0 e 1023 são reservados para protocolos populares, como o HTTP (porta 80) e o FTP (porta 21).

### Multiplexação e Demultiplexação Não Orientadas para Conexão (UDP)

No **UDP**, um socket é totalmente identificado por uma tupla de dois elementos:
1. **Endereço IP de destino**
2. **Número da porta de destino**

Se dois segmentos UDP vindos de clientes diferentes possuem o mesmo endereço IP e a mesma porta de destino, eles serão direcionados para o mesmo processo através do mesmo socket de destino, independentemente de seus endereços ou portas de origem (que servem apenas como "endereço de retorno" para o envio da resposta).

### Multiplexação e Demultiplexação Orientadas para Conexão (TCP)

Diferente do UDP, um **socket TCP** é identificado por uma **tupla de quatro elementos**:
1. Endereço IP de origem
2. Número da porta de origem
3. Endereço IP de destino
4. Número da porta de destino

Quando um segmento TCP chega ao hospedeiro, todos esses quatro campos são utilizados para direcioná-lo ao socket correto. Isso significa que dois clientes diferentes enviando dados para a mesma porta de um servidor (como a porta 80 de um servidor Web) serão atendidos em sockets distintos, permitindo que o servidor suporte múltiplas conexões simultâneas.

> **Segurança em Foco: Varredura de Porta** Ferramentas de **varredura de porta** (como o *nmap*) enviam sondagens TCP ou UDP para descobrir quais portas estão abertas em um hospedeiro remoto. Embora úteis para administradores mapearem suas redes, essas ferramentas também são utilizadas por atacantes para identificar aplicações vulneráveis a falhas de segurança.

## 3.3 Transporte Não Orientado para Conexão: UDP

O **UDP (User Datagram Protocol)**, definido na **RFC 768**, implementa o mínimo que um protocolo de transporte pode fazer. Ele atua quase como uma interface direta entre a aplicação e o protocolo **IP (Internet Protocol)**.
- **Não orientado para conexão:** Não há qualquer tipo de apresentação prévia (*handshake*) entre as entidades remetente e destinatária antes do envio de um segmento.
- **Serviço não confiável:** Assim como o IP, o UDP não garante que os dados enviados cheguem intactos, ordenados ou sequer que cheguem ao destino.

### Por que usar o UDP em vez do TCP?

Apesar de não oferecer confiabilidade, várias aplicações preferem o UDP pelas seguintes razões:
1. **Controle no nível da aplicação:** Tão logo os dados são passados para o UDP, ele os empacota e envia imediatamente à camada de rede, sem ser limitado por mecanismos de controle de congestionamento.
2. **Ausência de estabelecimento de conexão:** Não há atrasos gerados por *handshakes* prévios, o que torna protocolos como o **DNS (Domain Name System)** muito mais rápidos.
3. **Sem estados de conexão:** O UDP não mantém buffers de envio/recebimento ou parâmetros de sequência, permitindo que um servidor suporte muito mais clientes ativos.
4. **Pequeno cabeçalho de pacote:** O cabeçalho UDP possui apenas **8 bytes**, contra **20 bytes** do cabeçalho TCP.

O UDP é amplamente utilizado em aplicações de **streaming de multimídia**, **telefonia por Internet (VoIP)**, **DNS** e **SNMP** (gerenciamento de rede).

### 3.3.1 Estrutura do Segmento UDP

O cabeçalho do UDP é composto por apenas **quatro campos**, cada um com **2 bytes** (32 bits no total):

```mermaid
graph TD
    subgraph udp_header["Cabeçalho UDP (8 bytes)"]
        A["Número da porta de origem (16 bits)"] --- B["Número da porta de destino (16 bits)"]
        C["Comprimento (16 bits)"] --- D["Soma de verificação / Checksum (16 bits)"]
    end
    E["Dados da aplicação / Mensagem"]
    A --> E
```

- **Número da porta de origem e de destino:** Utilizados para realizar a demultiplexação para o processo correto no hospedeiro.
- **Comprimento:** Especifica o tamanho total do segmento UDP em bytes (cabeçalho mais dados).
- **Soma de verificação (Checksum):** Utilizada para detecção de erros (verificando se os bits foram alterados durante a transmissão).

### 3.3.2 Soma de Verificação UDP (Checksum)

A soma de verificação serve para detectar se bits dentro do segmento UDP foram corrompidos por ruído nos enlaces ou na memória dos roteadores.
- **Como funciona no remetente:** O UDP soma todas as palavras de 16 bits do segmento usando a aritmética de complemento de 1 (somando o "vai um" ao bit menos significativo) e, em seguida, inverte todos os bits (complemento de 1) para gerar o valor da soma de verificação.
- **Como funciona no destinatário:** Todas as palavras de 16 bits, incluindo a soma de verificação, são somadas. Se nenhum erro for introduzido, o resultado será composto apenas de1s (`1111111111111111`). Se houver um zero, o destinatário detecta que o pacote está corrompido.
- **Princípio fim a fim:** Embora a camada de enlace (como o Ethernet) também possa fazer verificação de erros, o UDP fornece essa checagem fim a fim na camada de transporte para garantir a integridade caso algum enlace intermediário ou a memória de um roteador falhe. O UDP apenas descarta o segmento danificado ou o repassa com um aviso, pois ele não possui mecanismos de recuperação de erros.

## 3.4 Princípios da transferência confiável de dados

O problema da **transferência confiável de dados** é de importância central nas redes de computadores, ocorrendo nas camadas de transporte, enlace e aplicação. Um **canal confiável** garante que nenhum dado seja corrompido ou perdido, sendo entregue na ordem correta. O lado remetente utiliza a interface `rdt_send()`, enquanto o destinatário emprega `rdt_rcv()` e `deliver_data()`. O canal inferior não confiável utiliza chamadas a `udt_send()`.

### 3.4.1 Construindo um protocolo de transferência confiável de dados

- **rdt1.0 (Canal perfeitamente confiável):** Utiliza um protocolo trivial de estado único onde o remetente empacota e envia os dados, e o destinatário os extrai e entrega diretamente, sem necessidade de controle de erros ou realimentação.
- **rdt2.0 (Canal com erros de bits):** Introduz mecanismos conhecidos como **protocolos ARQ (Automatic Repeat reQuest)** para lidar com corrupção de bits. Utiliza **detecção de erros** com campos de **soma de verificação** (*checksum*), **realimentação do destinatário** através de **reconhecimentos positivos (ACK)** e **reconhecimentos negativos (NAK)**, e **retransmissão**. Funciona em modo **pare e espere** (*stop-and-wait*), onde o remetente aguarda a resposta antes de enviar novos dados.
- **rdt2.1 e rdt2.2 (Correção para ACKs/NAKs corrompidos):** Adiciona **números de sequência** de 1 bit (aritmética de módulo 2) aos pacotes de dados para que o destinatário detecte duplicatas. O **rdt2.2** elimina o uso de NAKs, utilizando em seu lugar **ACKs duplicados** para informar o recebimento correto anterior.
- **rdt3.0 (Canal com perda e com erros de bits):** Adiciona um **temporizador de contagem regressiva** (*countdown timer*) para detectar perdas de pacotes por meio de esgotamentos de temporização (*timeout*). É conhecido como **protocolo bit alternante**.

### 3.4.2 Protocolos de transferência confiável de dados com paralelismo

O desempenho do protocolo pare e espere é limitado em redes de alta velocidade, resultando em uma baixa **utilização do remetente**. Para solucionar isso, utiliza-se o **paralelismo** (*pipelining*), permitindo que o remetente envie múltiplos pacotes sem esperar por reconhecimentos. Isso exige uma faixa ampliada de **números de sequência** e o uso de **buffers**.

### 3.4.3 Go-Back-N (GBN)

No protocolo **Go-Back-N (GBN)**, o remetente pode transmitir múltiplos pacotes sem esperar por reconhecimento, limitado a um tamanho máximo de janela $N$, chamado de **tamanho de janela** ou **protocolo de janela deslizante** (*sliding-window protocol*).
- **Reconhecimentos cumulativos:** O reconhecimento de um pacote com número de sequência $n$ indica que todos os pacotes até $n$ foram recebidos corretamente.
- **Esgotamento de temporização:** Quando ocorre um *timeout*, o remetente reenvia *todos* os pacotes previamente enviados que ainda não foram reconhecidos.
- O destinatário **descarta pacotes fora de ordem** e reenvia um ACK para o último pacote recebido corretamente na ordem.

### 3.4.4 Repetição seletiva (SR)

Os protocolos de **repetição seletiva (SR)** evitam retransmissões desnecessárias do GBN fazendo com que o remetente retransmita apenas os pacotes suspeitos de terem sido perdidos ou corrompidos.
- O destinatário **reconhece individualmente** cada pacote correto, armazenando em buffer os pacotes fora de ordem até que as lacunas sejam preenchidas.
- Exige atenção ao tamanho da janela em relação ao espaço de numeração sequencial para evitar ambiguidades entre pacotes novos e retransmissões.

| **Mecanismo**               | **Uso, comentários**                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Soma de verificação**     | Usada para detectar erros de bits em um pacote transmitido.                                             |
| **Temporizador**            | Usado para controlar a temporização/retransmissão de um pacote perdido ou atrasado.                     |
| **Número de sequência**     | Usado para numeração sequencial; lacunas e duplicatas permitem detectar perdas.                         |
| **Reconhecimento**          | Avisa o remetente que pacotes foram recebidos corretamente (individuais ou cumulativos).                |
| **Reconhecimento negativo** | Avisa o remetente que um pacote não foi recebido corretamente.                                          |
| **Janela, paralelismo**     | Permite enviar múltiplos pacotes não reconhecidos, aumentando a utilização em relação ao pare e espere. |

## 3.6 Princípios de controle de congestionamento

O **congestionamento** ocorre quando demasiadas fontes tentam enviar dados a uma taxa muito alta para a rede, fazendo com que a capacidade dos enlaces e roteadores seja excedida. Enquanto a retransmissão de pacotes trata apenas de um sintoma do problema (a perda), o controle de congestionamento busca tratar a sua **causa raiz**.

### 3.6.1 As causas e os custos do congestionamento

O impacto do congestionamento pode ser compreendido através de três cenários fundamentais:
- **Cenário 1 (Dois remetentes e roteador com buffers infinitos):** Dois hospedeiros compartilham um enlace de saída de capacidade $R$ através de um roteador. Conforme a taxa de envio se aproxima de $R/2$, a vazão atinge seu limite máximo, mas o **atraso médio** na fila cresce vertiginosamente, tornando-se infinito quando a taxa ultrapassa $R/2$.
- **Cenário 2 (Dois remetentes e roteador com buffers finitos):** Com buffers limitados, pacotes são descartados ao lotar a memória. Isso introduz custos como a necessidade de **retransmissões** pelo remetente e o desperdício de largura de banda quando temporizações prematuras causam o reenvio de pacotes que estavam apenas atrasados na fila.
- **Cenário 3 (Múltiplos remetentes e trajetos de vários saltos):** Em redes com múltiplos roteadores e caminhos sobrepostos, o descarte de pacotes sob tráfego pesado faz com que toda a capacidade de transmissão já gasta nos enlaces anteriores seja completamente **desperdiçada**, provocando uma queda acentuada na vazão útil da rede.

### 3.6.2 Mecanismos de controle de congestionamento

No nível mais alto, os mecanismos são classificados de acordo com a participação da camada de rede:
- **Controle de congestionamento fim a fim:** A camada de rede não fornece suporte explícito. Os sistemas finais inferem a existência de congestionamento através da observação de perdas de pacotes e atrasos (abordagem clássica utilizada pelo TCP).
- **Controle de congestionamento assistido pela rede:** Os roteadores fornecem realimentação direta ou indireta aos sistemas finais sobre o estado da fila. Isso pode ocorrer através de **pacotes de congestionamento (*choke packets*)** enviados à origem ou por meio de marcações de bits nos cabeçalhos dos datagramas IP repassados ao destino.

```mermaid
graph TD
    A[Mecanismos de Controle de Congestionamento] --> B[Fim a Fim]
    A --> C[Assistido pela Rede]
    B --> B1[Rede não auxilia; hospedeiros inferem por perdas e atrasos]
    C --> C1[Roteadores fornecem feedback explícito via pacotes ou marcações]
```

## 3.7 Controle de Congestionamento do TCP

O **TCP** utiliza um mecanismo de controle de congestionamento fim a fim, onde cada hospedeiro remetente limita dinamicamente a taxa com que envia dados para a rede com base nas condições percebidas. Para isso, o remetente mantém a **janela de congestionamento (`cwnd`)**, que restringe a quantidade de dados não reconhecidos (*in-flight*) permitidos na rede.

### 3.7.1 Princípio AIMD (Aumento Aditivo, Diminuição Multiplicativa)

O núcleo do controle de congestionamento clássico do TCP baseia-se na estratégia **AIMD**:
- **Aumento aditivo:** O remetente incrementa gradualmente o tamanho de `cwnd` em **1 MSS (Maximum Segment Size)** a cada **RTT (Round-Trip Time)** enquanto nenhum pacote for perdido, sondando a largura de banda livre.
- **Diminuição multiplicativa:** Quando uma perda de pacote é detectada, o `cwnd` é reduzido pela metade.

### 3.7.2 Partida Rápida (Slow Start)

No início de uma nova conexão TCP, o `cwnd` começa tipicamente pequeno (por exemplo, 1 MSS ou valores maiores em implementações modernas). Como a capacidade disponível na rede pode ser muito maior do que o tamanho inicial, o estado de **partida rápida** faz o `cwnd` crescer de forma exponencial:
- O remetente envia um segmento e, ao receber o reconhecimento (ACK), dobra a janela enviando dois, depois quatro, e assim sucessivamente a cada RTT.
- Esse crescimento exponencial continua até que ocorra uma perda de pacote ou o `cwnd` atinja o valor limite denominado **`ssthresh` (*slow start threshold*)**.

### 3.7.3 Prevenção de Congestionamento (Congestion Avoidance)

Assim que o `cwnd` atinge ou ultrapassa o limiar `ssthresh`, a partida rápida é interrompida para evitar a saturação repentina da rede. O protocolo entra na fase de **prevenção de congestionamento**, onde o crescimento do `cwnd` torna-se linear (aumentando de forma conservadora em 1 MSS por RTT).

### 3.7.4 Reação a Perdas e Recuperação Rápida

O TCP identifica episódios de congestionamento através de duas formas principais:
1. **Esgotamento de temporizador (*timeout*):** Evento considerado de forte congestionamento. O `cwnd` é reduzido para 1 MSS, o limiar `ssthresh` é redefinido para metade do valor anterior e o protocolo reinicia a partida rápida.
2. **Três ACKs duplicados:** Indicam um congestionamento mais brando, pois os pacotes seguintes continuam chegando ao destino. O TCP aciona a **recuperação rápida (*fast recovery*)**, ajusta o `ssthresh` para metade do `cwnd` atual e reduz a janela proporcionalmente antes de retomar o crescimento linear.

![Vídeo explicativo sobre o controle de congestionamento do TCP](https://www.youtube.com/watch?v=AJ-x3sEzmqQ)

Este vídeo complementa o estudo ao demonstrar visualmente o comportamento dinâmico da janela de congestionamento e as transições de estados do TCP.

## 3.8 Evolução da funcionalidade da camada de transporte

Embora o **UDP** e o **TCP** sejam os pilares tradicionais da camada de transporte da Internet, as necessidades de desempenho e as restrições de diferentes cenários impulsionaram a evolução contínua dos protocolos. Novas versões do TCP foram desenvolvidas para lidar com enlaces sem fio, alta largura de banda e datacenters, destacando-se variantes como o **TCP CUBIC** (padrão no Linux) e o **BBR**.

### QUIC: Conexões de Internet UDP Rápidas

Para superar limitações dos protocolos tradicionais, surgiu o **QUIC (Quick UDP Internet Connections)**, um protocolo de camada de aplicação construído sobre o **UDP** que aprimora o desempenho para o tráfego HTTP seguro (base para o **HTTP/3**).
- **Orientado para conexão e seguro:** O QUIC combina o estabelecimento da conexão de transporte com a criptografia e autenticação (substituindo o TLS tradicional), reduzindo significativamente o atraso inicial (*handshake* em menos RTTs).
- **Múltiplos fluxos (*Streams*):** Permite multiplexar vários fluxos independentes de dados sobre uma única conexão QUIC. Se houver perda de pacote em um fluxo, os outros fluxos não são bloqueados, eliminando o problema do **bloqueio de cabeça de linha (*Head-of-Line Blocking*)** comum no TCP.
- **Confiabilidade e Controle de Congestionamento:** O QUIC implementa a sua própria **transferência confiável de dados** e **controle de congestionamento** por fluxo, mantendo-se amigável ao TCP.

```mermaid
graph TD
    subgraph Pilha HTTP/3 com QUIC
        A[HTTP/3 / Aplicação] --> B[QUIC: Criptografia + Confiabilidade + Fluxos]
        B --> C[UDP / Transporte]
        C --> D[IP / Rede]
    end
```
