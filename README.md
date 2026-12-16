# Gerenciamento Concorrente de CPU e E/S

Simulador concorrente desenvolvido em **Java** para modelar o escalonamento multiprocessado de processos que alternam rajadas de processamento (CPU) e operações de Entrada/Saída (E/S), aplicando primitivas reais de sincronização (`Semaphore` e exclusão mútua) e análise empírica de contenção de recursos.

---

## Sobre o Projeto

Em um sistema operacional multiprogramado, múltiplos processos disputam recursos finitos de hardware enquanto alternam entre computação e espera por dispositivos de E/S. Este simulador implementa essa dinâmica em dois níveis:

* **Nível Lógico (Modelo do Simulador):** Cada processo é representado por uma *thread* dedicada que executa o ciclo determinístico **CPU 1 → E/S → CPU 2 → Concluído**, disputando $K$ permissões de CPU e $1$ dispositivo único de E/S. As durações de cada etapa são simuladas com `Thread.sleep()`.
* **Nível Físico (JVM e Sistema Operacional):** As *threads* Java são reais e escalonadas de forma não determinística pelo kernel do sistema operacional hospedeiro, exigindo controle estrito de concorrência para evitar condições de corrida e impasses (*deadlocks*).

---

## Arquitetura e Mecanismos de Sincronização

* **Semáforos Contadores Justos (`Recursos.java`):**
  * **CPU:** `Semaphore(K, true)` controla o limite de $K$ processos executando simultaneamente em CPU, utilizando política justa (fila FIFO aproximada).
  * **Dispositivo de E/S:** `Semaphore(1, true)` garante acesso exclusivo ao dispositivo único de entrada/saída.
* **Mutex da Tabela e Logs (`Registro.java`):** Um semáforo binário protege regiões críticas curtas responsáveis por atualizar o estado dos processos, os contadores de ocupação simultânea e a geração sequencial dos eventos, mantendo as pausas (`Thread.sleep`) e esperas fora da seção crítica.
* **Prevenção de Deadlock (`ProcessoSimulado.java`):** A permissão de CPU é obrigatoriamente devolvida (garantida em blocos `finally`) **antes** de a *thread* solicitar o recurso de E/S, eliminando a condição de posse e espera (*hold and wait*) e evitando ociosidade indevida da CPU.

### Ciclo de Vida e Eventos Registrados

Cada processo gera exatamente **10 eventos** em ordem causal local:

1. `PRONTO_1` → Solicita permissão de CPU
2. `CPU_INICIO_1` → Adquire CPU (`cpu +1`) e simula primeira rajada
3. `CPU_FIM_1` → Libera CPU (`cpu -1`)
4. `IO_ESPERA` → Solicita dispositivo de E/S
5. `IO_INICIO` → Adquire E/S (`io +1`) e simula operação
6. `IO_FIM` → Libera dispositivo de E/S (`io -1`)
7. `PRONTO_2` → Solicita novamente permissão de CPU
8. `CPU_INICIO_2` → Adquire CPU (`cpu +1`) e simula segunda rajada
9. `CPU_FIM_2` → Libera CPU (`cpu -1`)
10. `CONCLUIDO` → Finaliza execução

---

## Estrutura do Repositório

```text
├── SimuladorCPU.java        # Classe principal: leitura, validação, disparo e join das threads
├── ProcessoSimulado.java    # Implementação Runnable do ciclo de vida de cada processo
├── Recursos.java            # Encapsulamento dos semáforos de CPU (K vagas) e E/S (1 vaga)
├── Registro.java            # Monitor/Mutex para estados, métricas de ocupação e log de eventos
├── DadosProcesso.java       # Modelo imutável com ID e durações (cpu1, io, cpu2) de cada processo
├── ArquivosCPU.java         # Leitura/validação de CSV de entrada e exportação dos eventos
├── dados/                   # Instâncias de entrada utilizadas nos experimentos (1, 6 e 50 processos)
│   ├── cpu_1.csv
│   ├── cpu_6.csv
│   ├── cpu_6_io_lento.csv
│   └── cpu_50.csv
└── resultados/              # Logs CSV gerados nos experimentos obrigatórios
    ├── exp1_p01.csv
    ├── exp2_k1.csv
    ├── exp3_k2.csv
    ├── exp4_io_lento.csv
    ├── exp5_50_k1.csv
    ├── exp5_50_k2.csv
    └── exp5_50_k4.csv
