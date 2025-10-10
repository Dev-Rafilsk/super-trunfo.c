#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char nomePais[50];
    int populacao;
    float area;
    float pib;
    int pontosTuristicos;
    float densidadeDemografica;
} CartaPais;

const char* obterNomeAtributo(int escolha) {
    switch (escolha) {
        case 1: return "População";
        case 2: return "Área";
        case 3: return "PIB";
        case 4: return "Pontos Turisticos";
        case 5: return "Densidade Demografica";
        default: return "Invalido";
    }
}

float obterValorAtributo(CartaPais carta, int escolha) {
    switch (escolha) {
        case 1: return (float)carta.populacao;
        case 2: return carta.area;
        case 3: return carta.pib;
        case 4: return (float)carta.pontosTuristicos;
        case 5: return carta.densidadeDemografica;
        default: return 0.0f;
    }
}

void limparNovaLinha(char *str) {
    size_t len = strlen(str);
    if (len > 0 && str[len - 1] == '\n') {
        str[len - 1] = '\0';
    }
}


int main() {
    CartaPais carta1, carta2;
    int escolha1, escolha2;

    printf("--- Cadastro da Primeira Carta (Pais 1) ---\n");
    printf("Nome do Pais: ");
    fgets(carta1.nomePais, 50, stdin);
    limparNovaLinha(carta1.nomePais);
    printf("População: ");
    scanf("%d", &carta1.populacao);
    printf("Área (km2): ");
    scanf("%f", &carta1.area);
    printf("PIB: ");
    scanf("%f", &carta1.pib);
    printf("Pontos Turisticos: ");
    scanf("%d", &carta1.pontosTuristicos);
    carta1.densidadeDemografica = (carta1.area > 0) ? ((float)carta1.populacao / carta1.area) : 0;
    while (getchar() != '\n');
    printf("\n");

    printf("--- Cadastro da Segunda Carta (Pais 2) ---\n");
    printf("Nome do Pais: ");
    fgets(carta2.nomePais, 50, stdin);
    limparNovaLinha(carta2.nomePais);
    printf("População: ");
    scanf("%d", &carta2.populacao);
    printf("Área (km2): ");
    scanf("%f", &carta2.area);
    printf("PIB: ");
    scanf("%f", &carta2.pib);
    printf("Pontos Turisticos: ");
    scanf("%d", &carta2.pontosTuristicos);
    carta2.densidadeDemografica = (carta2.area > 0) ? ((float)carta2.populacao / carta2.area) : 0;
    printf("\n");

    printf("======================================\n");
    printf("  ESCOLHA O PRIMEIRO ATRIBUTO PARA COMPARAR\n");
    printf("======================================\n");
    printf("1. População\n");
    printf("2. Área\n");
    printf("3. PIB\n");
    printf("4. Pontos Turisticos\n");
    printf("5. Densidade Demografica\n");
    printf("Digite sua escolha (1-5): ");
    scanf("%d", &escolha1);
    printf("\n");

    printf("======================================\n");
    printf("  ESCOLHA O SEGUNDO ATRIBUTO PARA SOMAR\n");
    printf("======================================\n");
    if (escolha1 != 1) printf("1. População\n");
    if (escolha1 != 2) printf("2. Área\n");
    if (escolha1 != 3) printf("3. PIB\n");
    if (escolha1 != 4) printf("4. Pontos Turisticos\n");
    if (escolha1 != 5) printf("5. Densidade Demografica\n");
    printf("Digite sua escolha: ");
    scanf("%d", &escolha2);
    printf("\n");

    if (escolha2 < 1 || escolha2 > 5 || escolha2 == escolha1) {
        printf("Escolha invalida! Os atributos devem ser diferentes.\n");
        return 1;
    }

    float valor1_c1 = obterValorAtributo(carta1, escolha1);
    float valor1_c2 = obterValorAtributo(carta2, escolha1);
    float valor2_c1 = obterValorAtributo(carta1, escolha2);
    float valor2_c2 = obterValorAtributo(carta2, escolha2);

    const char* nomeAtributo1 = obterNomeAtributo(escolha1);
    const char* nomeAtributo2 = obterNomeAtributo(escolha2);

    float soma_carta1 = valor1_c1 + valor2_c1;
    float soma_carta2 = valor1_c2 + valor2_c2;

    printf("======================================\n");
    printf("      RESULTADO DA RODADA\n");
    printf("======================================\n\n");
    
    printf("Paises: %s vs %s\n\n", carta1.nomePais, carta2.nomePais);
    
    printf("--- Atributos Individuais ---\n");
    printf("-> %s:\n", nomeAtributo1);
    printf("   - %s: %.2f\n", carta1.nomePais, valor1_c1);
    printf("   - %s: %.2f\n", carta2.nomePais, valor1_c2);
    printf("\n");

    printf("-> %s:\n", nomeAtributo2);
    printf("   - %s: %.2f\n", carta1.nomePais, valor2_c1);
    printf("   - %s: %.2f\n", carta2.nomePais, valor2_c2);
    printf("\n");

    printf("--- Soma Final ---\n");
    printf("Soma para %s: %.2f + %.2f = %.2f\n", carta1.nomePais, valor1_c1, valor2_c1, soma_carta1);
    printf("Soma para %s: %.2f + %.2f = %.2f\n", carta2.nomePais, valor1_c2, valor2_c2, soma_carta2);
    printf("\n");

    printf("--------------------------------------\n");
    if (soma_carta1 > soma_carta2) {
        printf("  VENCEDOR DA RODADA: %s!\n", carta1.nomePais);
    } else if (soma_carta2 > soma_carta1) {
        printf("  VENCEDOR DA RODADA: %s!\n", carta2.nomePais);
    } else {
        printf("  RESULTADO DA RODADA: EMPATE!\n");
    }
    printf("--------------------------------------\n");
    
    return 0;
    
}
