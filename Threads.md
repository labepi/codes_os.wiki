# Threads

Os códigos descritos nesse tópico são referentes à seção de threads.

Podem ser encontrados tanto aqui quanto nesse [link](https://github.com/labepi/codes_os/tree/main/threads).

## exemplo_pthread.c
Visualizar o **tid** da thread

Código:
```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <sys/types.h>

void* funcao_thread(void* arg)
{
    printf("\tNova thread criada com PID %d e TID %d\n", 
            getpid(), gettid());
    sleep(50);
    return NULL;
}

int main()
{
    pthread_t thread1, thread2;

    printf("Processo pesado PID %d\n", getpid());
    
    pthread_create(&thread1, NULL, &funcao_thread, NULL);
    
    pthread_create(&thread2, NULL, &funcao_thread, NULL);

    //printf("Identificador da thread %lu\n",thread1);
    //printf("Identificador da thread %lu\n",thread2);
    
    sleep(20);
    
    printf("Main finalizando\n");

    return 0;
}
```
Compilar e Executar:
```bash
gcc -pthread exemplo_pthread.c -o exemplo_pthread
./exemplo_pthread
```

Nesse exemplo, serão criadas duas threads usando o ``pthread_create``, que executarão duas instâncias da função ``funcao_thread``.
> [!NOTE]
> Não serão criados dois processos novos, como acontece usando o ``fork``. Sendo assim, será o **mesmo processo**, mas executando duas instâncias da função que ainda compartilham os mesmos dados, e o mesmo código.

Cada uma das threads vai imprimir no terminal o ``PID`` do processo e o ``TID``, o ID da thread, após isso, a chamada da função ``sleep(50)``, faz com que as duas fiquem em pausa por 50 segundos.

É importante notar que nesse exemplo, o programa vai esperar apenas **20 segundos**, por conta do ``sleep(20)`` após as duas ``pthread_create`` que se encontram no main.

Isso significa que as threads não terão tempo de serem concluídas, pois após 20 segundos o programa acaba e as threads são encerradas. O ``main`` não vai esperar as threads finalizarem ao menos que isso seja indicado. Para isso, assim como no ``fork`` tínhamos o ``wait(0)``, para threads temos o ``pthread_join``, assim o main só irá finalizar quando todas as threads forem finalizadas. 

Código modificado com o ``pthread_join``:
```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>
#include <sys/types.h>

void* funcao_thread(void* arg)
{
    printf("\tNova thread criada com PID %d e TID %d\n", 
            getpid(), gettid());
    sleep(50);
    printf("Thread finalizada.\n");
    return NULL;
}

int main()
{
    pthread_t thread1, thread2;

    printf("Processo pesado PID %d\n", getpid());
    
    pthread_create(&thread1, NULL, &funcao_thread, NULL);
    
    pthread_create(&thread2, NULL, &funcao_thread, NULL);

    //printf("Identificador da thread %lu\n",thread1);
    //printf("Identificador da thread %lu\n",thread2);

    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);

    // sleep(20);
    
    printf("Main finalizando\n");

    return 0;
}
```
Compilar e Executar:
```bash
gcc -pthread exemplo_thread.c -o exemplo_thread
./exemplo_thread
```

Com essa modificação, agora o ``main`` vai esperar as duas threads finalizarem para então continuar a execução. 

## concorrentes.c
Mostra a execução "simultânea" de duas threads

Código:
```c
#include <pthread.h>
#include <stdio.h>

void * ProcessoLeve1()
{
    int i;
    printf("T1\n");
    for (i = 1; i < 100000; i++)
    //for (i = 1; i < 100; i++)
        printf("\tThread 1 - %d\n",i);
}

void * ProcessoLeve2()
{
    int i;
    printf("T2\n");
    for (i = 100000; i < 200000; i++)
    //for (i = 100; i < 200; i++)
        printf("\t\tThread 2 - %d\n",i);
}

int main()
{
    pthread_t thread1, thread2;
    
    pthread_create(&thread1, NULL, ProcessoLeve1, NULL);
    pthread_create(&thread2, NULL, ProcessoLeve2, NULL);
    
    pthread_join(thread1, NULL);
    pthread_join(thread2, NULL);
    
    pthread_detach(thread1);
    pthread_detach(thread2);

    return 0;
}
```
Compilar e Executar:
```bash
gcc -pthread concorrentes.c -o concorrentes
./concorrentes
```

Nesse exemplo, também são criadas duas threads com o ``pthread_create`` para executar duas funções diferentes: ``ProcessoLeve1`` e ``ProcessoLeve2``.

O ``ProcessoLeve1`` apenas imprime na tela: ``Thread 1 - i``, onde i é incrementado de 1 até 99999.

O ``ProcessoLeve2`` apenas imprime na tela: ``Thread 2 - i``, onde i é incrementado de 100000 até 199999.

Ao executar o código, é possível notar que os dois prints das funções são executados aleatoriamente. Pode ser que seja impresso 7 da ``thread1`` e 4 da ``thread2`` por vez. Ou 6 da ``thread1`` e 20 da ``thread2``, não tem como prever.

Isso acontece porque as duas threads criadas estão _**concorrendo**_ pelo processador. 

Cada thread quer usar os recursos do processador para executar e finalizar a sua tarefa, mas não só elas como também todos os outros processos que estão sendo executados no computador. Isso leva à execução alternada e completamente aleatória das duas funções.

> [!NOTE]
> Isso também acontece no exemplo anterior, todas as threads e processos concorrem pelo uso do processador.