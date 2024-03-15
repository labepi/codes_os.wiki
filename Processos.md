# Manipulação de Processos

Os códigos descritos aqui são referentes à sessão de manipulação de processos.

Podem ser encontrados tanto aqui quanto [aqui](https://github.com/labepi/codes_os/tree/main/processos).

## meupid.c
Visualizar o **pid**, **ppid** e **grpid** do processo

Código:
```c
#include <stdio.h>
#include <unistd.h>

int main(int argc, const char *argv[])
{
    printf("Eu sou o processo %d, meu pai é o processo %d, e o grupo é o %d\n", getpid(), getppid(), getpgrp());

    return 0;
}
```
Compilar e Executar:
```bash
bash@bash:~$ gcc meupid.c -o meupid
bash@bash:~$ ./meupid
```

Nesse código, as funções getpid(), getppid(), getpgrp() servem, respectivamente, para:

- Mostrar o pid do processo atual;
- Mostrar o pid do processo *pai*;
- Mostrar o id do grupo do processo.

## execv.c
_Executar_ o cat e ler o conteudo de /etc/issue
Código:
```c
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

int main(int argc, const char *argv[])
{
    //char *cmd[] = {"cat", "/etc/passwd", (char *)0};
    char *cmd[] = {"cat", "/etc/issue", (char *)0};
    
    printf("Vou chamar o programa cat para ler o conteudo de /etc/issue\n");

    execv("/bin/cat", cmd);

    printf("Esta mensagem nao sera impressa.\n");

    exit(0);
}
```
Compilar e Executar:
```bash
bash@bash:~$ gcc execv.c -o execv
bash@bash:~$ ./execv
```
O `char *cmd[]` armazena o comando que será passado para o cat, nesse caso o `cat /etc/issue` 

O `execv` substitui o código do processo atual pelo informado no primeiro argumento (`/bin/cat`) e executa a instrução informada no segundo argumento.

> [!NOTE]
> Por **SUBSTITUIR** o código atual por outro, o último `printf` não é executado.

## system.c
_Chamar_ o cat e ler o conteúdo de /etc/issue

Código:
```c
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>

int main()
{
    printf("Vou chamar o programa cat para ler o conteudo de /etc/issue\n");

    system("/bin/cat /etc/issue");
    
    printf("Esta mensagem sera impressa\n");

    return(0);
}
```

Compilar e Executar:
```bash
bash@bash:~$ gcc system.c -o system
bash@bash:~$ ./system
```

Diferente do `execv` , o `system` não *substitui* o código atual por um novo.

Ao invés disso, ele *chama* o programa passado por parâmetro, sem substituir o atual.

> [!NOTE]
> Por **NÃO SUBSTITUIR** o código atual, o último `printf` é executado.

## fork_simples.c
Cria um processo filho e o espera finalizar

```c
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#include <sys/wait.h>

int main(int argc, const char *argv[])
{
    int id;
    id = fork();

    if (id != 0)
    {
        printf("Sou o pai esperando pelo filho %d\n", id);
        wait(0);
        printf("Meu filho acabou, terminando\n");
    }
    else
    {
        printf("Sou o filho %d, esperarei 10 segundos\n", getpid());
        sleep(10);
        printf("Ja esperei, terminando...\n");
    }

    return 0;
}
```
Compilar e Executar:
```bash
bash@bash:~$ gcc fork_simples.c -o fork_simples
bash@bash:~$ ./fork_simples
```

Nesse programa, o `fork()` é responsável por criar um processo filho.

Caso seja criado com sucesso, a função retorna 0.

Após a chamada do `fork()`, o programa é “dividido em dois”.

- Processo 1 (Pai)
    - A variável `id` NÃO é 0, vai ser o id do processo filho criado;
    - Programa entra no primeiro `if`;
    - Espera (com `wait(0)`) o processo filho acabar.
- Processo 2 (Filho)
    - A variável `id` É 0, indicando que é o filho;
    - Programa entra no segundo `if`;
    - Espera (com `sleep(10)`) 10 segundos antes de finalizar.

## fork_loop.c
Cria um processo e deixa ele executando indefinidamente

Código:
```c
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#include <sys/wait.h>

int main(int argc, const char *argv[])
{
    int pid;

    printf("Meu numero de processo é %d. Vou criar um processo filho.\n", getpid());

    pid = fork();

    if (pid == 0)
    {
        printf("\t\tProcesso filho criado com PID %d\n",getpid());
        printf("\t\tVou ficar executando indefinidamente\n");
        for(;;);
    }
    else
    {
        sleep(5);
        printf("O processo pai termina e deixa filho orfao\n");
        printf("Veja se o processo filho continua rodando com o comando ps\n");
    }

    exit(0);
}
```
Compilar e Executar:
```bash
bash@bash:~$ gcc fork_loop.c -o fork_loop
bash@bash:~$ ./fork_loop
```

A função `fork()` cria um novo processo filho.

Caso seja criado com sucesso, ela retorna 0.

Como no fork_simples, após isso o programa é "dividido em dois".

- Processo 1 (Pai):
    - Não tem o `pid` 0, entra no else;
    - Espera 5 segundos (`sleep(5)`) e então finaliza;
    - Nesse caso, o processo pai não é obrigado a esperar que o filho acabe por não ter nenhum `wait()`.
- Processo 2 (Filho):
    - Tem o `pid` 1, entra no if;
    - Após os prints, entra em um loop infinito causado pelo `for(;;)`.

Após isso, o processo filho ficará rodando indeterminadamente em background até que seja interrompido pelo usuário.
> [!TIP]
> Para  matar o processo órfão, utilize o comando `kill -9 PID`