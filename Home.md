Giulia Araki       RA: 10408954

Maria Gabriela     RA: 10409037

Raphaela Polonis   RA: 10408843




**PROJETO 1 - CONCORRÊNCIA**

A solução implementada para a condição de corrida apresentada no problema é: 

O problema de concorrência apresentado neste código é causado pelo acesso concorrente e não sincronizado às variáveis de saldo das contas from e to. Para garantir a consistência dos saldos e evitar condições de corrida, é necessário implementar mecanismos de exclusão mútua.
Uma solução para esse problema é usar semáforos para garantir que apenas uma transferência seja realizada por vez. Aqui está uma modificação do código que implementa essa solução:

    #define _GNU_SOURCE

    #include <stdlib.h>

    #include <malloc.h>

    #include <sys/types.h>

    #include <sys/wait.h>

    #include <signal.h>

    #include <sched.h>

    #include <stdio.h>

    #include <semaphore.h>

    // 64kB stack
    #define FIBER_STACK (1024*64)

    struct c {
    int saldo; };

    typedef struct c conta;
    conta from, to;
    int valor;

    sem_t mutex;

    // The child thread will execute this function

    int transferencia(void *arg) {

    sem_wait(&mutex); // Entrando na região crítica


    if (from.saldo >= valor) {
        from.saldo -= valor;
        to.saldo += valor;
    }

    printf("Transferência concluída com sucesso! \n");
    printf("Saldo de c1: %d\n", from.saldo);
    printf("Saldo de c2: %d\n", to.saldo);

    sem_post(&mutex); // Saindo da região crítica

    return 0; }

    int main() {

    void *stack;
    pid_t pid;
    int i;
    // Inicializando o semáforo
    sem_init(&mutex, 0, 1);

    // Allocate the stack
    stack = malloc(FIBER_STACK);
    if (stack == 0) {
        perror("malloc: could not allocate stack");
        exit(1);
    }

    // Todas as contas começam com saldo 100
    from.saldo = 100;
    to.saldo = 100;
    printf("Transferindo 10 para a conta c2\n");
    valor = 10;

    for (i = 0; i < 100; i++) { // Ajuste para permitir até 100 transações simultâneas
        // Call the clone system call to create the child thread
        pid = clone(&transferencia, (char *)stack + FIBER_STACK,
                    SIGCHLD | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_VM, 0);
        if (pid == -1) {
            perror("clone");
            exit(2);
        }
    }

    // Aguardando todas as transações serem concluídas
    for (i = 0; i < 100; i++) {
        wait(NULL);
    }

    // Liberando o semáforo
    sem_destroy(&mutex);

    // Free the stack
    free(stack);
    printf("Transferências concluídas e memória liberada. \n");
    return 0;
    }

Assim, comprovando que os resultados propostos foram alcançados, executamos o código pela AWS:

![image](https://github.com/giugiuprograms/PROJ1-SO--Concorr-ncia/assets/125514650/0a582f5f-6fce-4a6e-8461-f09d194dfe54)


Contribuições individuais: 

Cada contribuição de todos os membros do grupo foi essencial para a execução desse projeto. Tendo sido feita a Implementação do
Semáforo pela Raphaela, na qual, foi inicializada, usado para proteger a região crítica onde as operações de transferência são realizadas e depois destruido para liberar recursos; a Execução das
Transferências em Múltiplas Threads, foi feita pela Maria Gabriela, onde reconheceu a necessidade de executar várias transferências simultaneamente. Um loop foi adicionado no main () para criar múltiplas threads de transferência, cada uma chamando a função transferencia); e por fim, Aguardar a Conclusão das Transferências, foi feita pela Giulia, em que garantiu que todas as transferências foram concluídas antes de liberar recursos e encerrar o programa. Um loop for foi adicionado após o loop de criação de threads para esperar que todas as transferências sejam concluídas, usando a função wait (NULL).
