#include <stdio.h>



int main(){

    float num, notas = 0;

    char cod;

    printf("*** Cadastro de notas ***\n");

    

    do {

        notas++;

        printf("Digite sua nota: ");

       scanf("%f", &num);

        if(num >= 0 && num <= 10){ 

         printf("A sua nota é: %.2f. \n", num);

        }

        else{

         printf("Nota inválida. \n");

        } 

        printf("Deseja adicionar outra nota? s/n: ");

        scanf(" %c", &cod);

        if(cod == 's' || cod == 'S'){

        }

        else{

        printf("Você adicionou %.0f notas.\n", notas);

        } 

        }while (cod != 'n');

          

    

    return 0;

}# Algoritmos-e-pensamentos
