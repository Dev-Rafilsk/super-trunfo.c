#include <stdio.h>

int main(){
    int população;
    float area;
    float PIB;
    char carta;
    char estado;
    char cidade[50];
    int pontos_turisticos;

    printf("Digite a população:");
    scanf("%d", &população);

    printf("Digite a área km²:");
    scanf("%f", &area);

    printf("Digite o PIB:");
    scanf("%f", &PIB);

    printf("Digite a carta (1, 2, 3, 4):");
    scanf(" %c", &carta);

    printf("Digite o estado (A, B, C, D):");
    scanf(" %c", &estado);

    printf("Digite o nome da cidade:");
    scanf(" %[^\n]s", cidade);

    printf("Digite o número de pontos turísticos:");
    scanf("%d", &pontos_turisticos);

    printf("\nPopulação: %d", população);
    printf("\nÁrea km²: %.2f", area);
    printf("\nPIB: %.2f", PIB);
    printf("\nCarta: %c", carta);
    printf("\nEstado: %c", estado);
    printf("\nCidade: %s", cidade);
    printf("\nNúmero de pontos turísticos: %d\n", pontos_turisticos);
    return 0;
}
