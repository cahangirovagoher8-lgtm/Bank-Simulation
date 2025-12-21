#include <stdio.h>

int main() {
    int secim;
    float balans = 1000;

    printf("=== BANKOMAT ===\n");
    printf("1. Balansa bax\n");
    printf("2. Pul cek\n");
    printf("3. Pul yatir\n");
    printf("4. Cixis\n");
    printf("Seciminizi edin: ");
    scanf("%d", &secim);

    if (secim == 1) {
        printf("Balansiniz: %.2f AZN\n", balans);
    }
    else if (secim == 2) {
        float mebleg;
        printf("Cekilecek mebleg: ");
        scanf("%f", &mebleg);
        if (mebleg <= balans) {
            balans -= mebleg;
            printf("Yeni balans: %.2f AZN\n", balans);
        } else {
            printf("Balans kifayet etmir!\n");
        }
    }
    else if (secim == 3) {
        float mebleg;
        printf("Yatirilacaq mebleg: ");
        scanf("%f", &mebleg);
        balans += mebleg;
        printf("Yeni balans: %.2f AZN\n", balans);
    }
    else if (secim == 4) {
        printf("Cixis edildi.\n");
    }
    else {
        printf("Yanlis secim!\n");
    }

    return 0;
}
