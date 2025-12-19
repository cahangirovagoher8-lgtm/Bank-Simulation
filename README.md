#include <stdio.h>

int main() {
    int secim;
    float balans = 500.0, meblegh;

    printf("--- Bankomat Simulyasiyasi ---\n");
    
    while (1) {
        printf("\n1. Balans\n2."); Medaxil\n3. Mexaric\n4. Cixish\nSecim edin: ");
        scanf("%d", &secim);

        if (secim == 4) {
            printf("Sag olun!\n");
            break;
        }

        switch (secim) {
            case 1:
                printf("Cari balansiniz: %.2f AZN\n", balans);
                break;
            case 2:
                printf("Artirilacaq mebleghi daxil edin: ");
                scanf("%f", &meblegh);
                balans += meblegh;
                printf("Yeni balans: %.2f AZN\n", balans);
                break;
            case 3:
                printf("Cixarilacaq mebleghi daxil edin: ");
                scanf("%f", &meblegh);
                if (meblegh > balans)
                    printf("Kifayet qeder vesait yoxdur!\n");
                else {
                    balans -= meblegh;
                    printf("Pul cixarildi. Qaliq: %.2f AZN\n", balans);
                }
                break;
            default:
                printf("Yanlish secim! Yeniden yoxlayin.\n");
        }
    }
    return 0;
}
