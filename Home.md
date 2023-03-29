#include <stdio.h>
#include <pthread.h>

void *STRINGSEMPARENTESES(void *arguments)
{
    printf("\nSTRINGSEMPARENTESES\n");
    pthread_exit(NULL);
}

int main ()
{
    pthread_t thread;
    int flag, i;
    printf("a criar uma nova thread\n");
    flag=pthread_create(&thread,NULL, STRINGSEMPARENTESES, NULL); //tem quatro funções.
    //ainda sobre a criação da thread.
    //a primeira guarda a informação sobre  a thread guardada.
    //a segunda especifica algumas propriedades da thread a criar. NULL valore por defeito
    //a terceira é a nova thread vai executar
    //quarto represtar argumentos a função
    if (flag!=0)printf("Erro na criaçaõ duma nova thread\n");
    
    STRINGSEMPARENTESES(NULL);
    pthread_exit(NULL);
    return 0;
}