---
tags:
  - computação/engenhariaDeSoftware
criação: 2026-04-15
obsidianUIMode: preview
---
Diferente de sistemas monotarefa, em que todos os recursos do computador são destinados a um programa por vez, em sistemas multitarefa eles sempre concorrem pelos recursos do computador.

![[Computação Exemplo concorrência.png]]

## Conceitos
### Sincronização entre processos

Sincronização é como se chama o gerenciamento adequado de múltiplas instruções ou processos concorrentes que acessam o mesmo recurso. Para isso, o SO precisa de mecanismos de comunicação entre os processos de forma a garantir a **integridade e confiabilidade das aplicações concorrentes**.

Vamos dar o exemplo de operações de leitura e gravação em um buffer compartilhado. Para isso, se estabelecem um política para gravação e uma para leitura:
- **Política de gravação**: um processo só pode gravar se o Buffer não estiver cheio. 
- **Política de leitura**: Um processo só pode ler se o Buffer não estiver vazio.

![[Computação Sincronização Leitura x Gravação.png|700]]

### Interrupções e Exceções

Tratam-se de eventos que ocasionam um **desvio no fluxo de execução** 

Podem ser ocasionados por:
- Sinalização de dispositivos de hardware;
- Instruções do próprio programa

#### Interrupção

Ocorrem **assincronamente**, vindas de fora do fluxo normal do programa. São geradas por:
- Dispositivos de E/S (teclado, disco, rede…)
- Timer
- Outros eventos externos

Com base no evento que disparou a interrupção, o SO decidirá como tratá-la.


> [!example] Exemplos de interrupção:
> - **interrupção de timer** para troca de contexto (v. [[SO - Gerência de Processos#Mudança de contexto|mudança de contexto]]);
> - por operações de I/O:
> 	- **interrupção de teclado**;
> 	- **interrupção de *mouse***;
> 	- **interrupção de disco**;
> 	- **interrupção de rede**;
> 	- **interrupção de hardware externo**: sensores, controladores USB, bluetooth

#### Exceções

Semelhante à interrupção, com a diferença de que o próprio programa é quem dispara e deve tratá-la.

Por exemplo, em [[Exceções em Python|Python]] há a [[Classes de Erro em Python#OSError|FileNotFoundError]] que é disparada quando o programa não encontra determinado arquivo.
## Problemas de concorrência

### Problema do produtor-consumidor

```
# variável global

# LP
x = 2

# Processo A
# LP           # assembly
x = x + 1      load x, Rb
					add 1, Rb
					store Rb, x 

# Processo B
## LP          # assembly
x = x - 1      load x, Rb
					sub 1, Rb
					store Rb, x 

```

| Processo |   Instrução   |  x  | R<sub>a</sub> | R<sub>b</sub> |
| :------: | :-----------: | :-: | :-----------: | :-----------: |
|  **A**   | `load x, Ra`  | $2$ |      $2$      |               |
|  **A**   |  `add 1, Ra`  | $2$ |      $3$      |               |
|  **B**   | `load x, Rb`  | $2$ |               |      $2$      |
|  **B**   |  `sub 1, Rb`  | $2$ |               |      $1$      |
|  **A**   | `store Ra, x` | $3$ |      $3$      |               |
|  **B**   | `store Rb, x` | $1$ |               |      $1$      |

>[!success] Solução:
>**Exclusão mútua**: dois processos não usam o mesmo recurso ao mesmo tempo. Apenas quando o primeiro terminar ele será liberado para o segundo.
>
>Para isso, usa-se o conceito de **região crítica**, que é a parte do código do programa onde é feito o acesso ao recurso compartilhado.

#### Técnicas de Exclusão mútua

- Desabilitação de interrupções
	- fácil de implementar
	- garante a exclusão mútua
	- protocolo de entrada
		- o processo desabilita todas as interrupções
- [[SO - Instrução Test-and-set]]

### Técnicas de sincronização

- [[sleep-wakeup]]
- [[SO - Semáforo]]
