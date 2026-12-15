---
criação: 2026-03-25
tags:
  - computação
obsidianUIMode:
professor: Átila Lopes
disciplina: "[[Sistemas Operacionais]]"
---
***Sistema operacional*** é um conjunto de programas para o gerenciamento dos recursos de hardware e software do computador.

A estrutura de um SO é formada pelos seguintes componentes:
- *kernel*
- *drivers*
- código de inicialização (*bootloader*)
- programas utilitários
- aplicativos

![[Computação - Diagrama Estrutura SO.svg]]
## Estrutura principal
### Núcleo (*kernel*)

- responsável pela gerência dos recursos de hardware;
- conjunto de programas (rotinas) dos principais serviços do SO;
	- executadas de forma concorrente sem uma ordem predefinida
	- exemplos:
		- tratamento de interrupções e exceções
		- concorrência e sincronização de processos  e *threads*
		- escalonamento e controle de processos/threads
		- gerência de processos, memória, arquivos e dispositivos E/S
		- suporte às redes locais e distribuídas, etc
- formas de interação com o *kernel*:
	- por intermédio de chamadas de sistemas, realizadas por aplicações;
	- utilitários ou linguagens de comando (*shell*);

#### Modos de acesso

- Mecanimos de proteção do *kernel* presente no *hardware* dos processadores
- Utiliza dois métodos de acesso para executar instruções privilegiadas:
	- **modo *kernel***: acesso total às instruções do SO e endereços de memória;
	- **modo usuário**: acesso limitado a algumas instruções da memória.
### *Drivers*

- programas específicos para acessar os dispositivos físicos;
- um driver para cada tipo de dispositivo (discos rígidos, portas USB, placas de vídeo, etc.)
- geralmente é construído pelo fabricante do *hardware*

### *Bootloader*

Serve para:
- reconhecer, testar e configurar os dispositivos instalados;
- carregar o *kernel* em memória e iniciar sua execução;

### Utilitários

- programas que facilitam o uso do SO;
- fornecem funcionalidades complementares ao *kernel*:
	- formatação de disco;
	- configuração de dispositivos;
	- manipulação de arquivos;
	- interpretador de comandos;
	- interface gráfica.

## Arquitetura de SO

- Representação visual da estrutura do sistema operacional

- Monstra como os componentes internos são organizados e integram entre si:
	- estrutura: disposição dos módulos
	- organização definição de hierarquia

### Arquitetura Monolítica
- SO implementado como um bloco único de rotinas
	- compiladas separadamente e ligads em um único código
- Forte integração entre as rotinas
- cada rotina possui interface bem definida
- podem interagir livremente entre si
- serviços oferecidos via *system call*
- executa em modo *kernel*

| Vantagens                                           | Desvantagens                                 |
| --------------------------------------------------- | -------------------------------------------- |
| alto desempenho e eficiência                        | baixa modularidade                           |
| acesso direto aos recurso do hardware (baixo nível) | Difícil implementação, manutenção e evolução |
| rotinas interagem livremente (alto acoplamento)     | Falhas impactam todo os sistema.             |

### Em camadas

- Sistema dividido em camadas sobrepostas hierarquicamente
- Cada camada oferece um conjunto de funções para as outras
- uma camada só faz referência à camada imediatamente abaixo
- organização:
	- hardware
	- kernel
	- programas do sistema
	- utilitários
	- aplicativos do usuário

| Vantagens                         | Desvantagens                 |
| --------------------------------- | ---------------------------- |
| alta modularidade                 | possível perda de desempenho |
| facilidade de manutenção e testes | difícil…                     |
### *Microkernel*

- kernel mínimo (apenas funções essenciais)
	- gerência de processos
	- comunicação entre processos
- Demais serviços rodam em modo usuário
- Exemplo: Unix, QNX
  
| Vantagens                     | Desvantagens                  |
| ----------------------------- | ----------------------------- |
| alta modularidade             | Overhead de comunicação (IPC) |
| alta segurança e estabilidade |                               |

### Máquina virtual

- Cópia virutal dos recursos de hardware de uma máquina real
- Desvincula o SO/aplicações do usuário do hardware da máquina real
- Insere uma camada intermediária entre hardwaree e SO da máquina real
	- Hipervisor ou Monitor (VMM)

| Vantagens                 | Desvantagens              |
| ------------------------- | ------------------------- |
| Isolamento total          | Consumo de recursos       |
| Execução de múltiplos SOs | overhead de virtualização |

- Componentes
	- Hospedeiro ou anfitrião:  a máquina real
	- hóspede: sistema virtual
	- hipervisor/monitor: cria e gerencia VMs
- Tipos:
	- VM de aplicação: suporta apenas uma aplicação (ex.: JVM);
	- VM de sistema: suporta um SO completo (ex.: VirtualBox);
	