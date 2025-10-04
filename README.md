#include <stdio.h>

void moverTorre(int casas, int atual) {
    if (atual > casas) return; 
    printf("Direita (%d casa)\n", atual);
    moverTorre(casas, atual + 1); 
}

void moverBispoRec(int casas, int atual) {
    if (atual > casas) return;
    printf("Cima, Direita (%d casa)\n", atual);
    moverBispoRec(casas, atual + 1);
}

void moverBispoLoops(int casas) {
    for (int v = 1; v <= casas; v++) {       
        for (int h = 1; h <= 1; h++) {       
            printf("Cima, Direita (passo %d)\n", v);
        }
    }
}

void moverRainha(int casas, int atual) {
    if (atual > casas) return;
    printf("Esquerda (%d casa)\n", atual);
    moverRainha(casas, atual + 1);
}

void moverCavalo() {
    int movVertical = 2;
    int movHorizontal = 1;

    printf("Movimento do Cavalo:\n");

    for (int i = 1; i <= movVertical; i++) {
        printf("Cima (%d casa)\n", i);
    }

    for (int x = 1; x <= movHorizontal; x++) {
        printf("Direita (%d casa)\n", x);
    }
}

int main() {
    int casasTorre = 5;
    int casasBispo = 5;
    int casasRainha = 8;
    
    printf("=== Movimento da Torre (Recursivo) ===\n");
    moverTorre(casasTorre, 1);

    printf("\n=== Movimento do Bispo (Recursivo) ===\n");
    moverBispoRec(casasBispo, 1);

    printf("\n=== Movimento do Bispo (Loops Aninhados) ===\n");
    moverBispoLoops(casasBispo);

    printf("\n=== Movimento da Rainha (Recursivo) ===\n");
    moverRainha(casasRainha, 1);

    printf("\n=== Movimento do Cavalo ===\n");
    moverCavalo();

    return 0;
}
