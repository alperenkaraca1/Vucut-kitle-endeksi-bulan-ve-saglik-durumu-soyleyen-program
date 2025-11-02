//C dilinde yazıldı.

#include <stdio.h>
#include <stdlib.h>
#include <math.h>

// Vucut kitle endeksi bulan ve saglik durumu soyleyen program
int main(void) {
	
	int boy;
	float kilo;
	char cinsiyet;
	
	while (1) {
        printf("Cinsiyetinizi giriniz (E/K): ");
        scanf(" %c", &cinsiyet);

        if (cinsiyet == 'E' || cinsiyet == 'e' || cinsiyet == 'K' || cinsiyet == 'k') {
            break;
        } 
		else {
            printf("Lutfen sadece 'E' veya 'K' giriniz.\n");
        }
    }
    
    while(1) {
	printf("Boy giriniz (cm): \n");
	scanf("%d", &boy);
	
	
	if (boy<500 && boy>0)
	break;

	else if(boy>=500)
	puts("Cok yuksek bir boy girdiniz\n");
	
	else if (boy<=0)
	puts("Boy sifir veya negatif olamaz\n");
}

    while(1) {	
	printf("Kilo giriniz (kg): \n");
	scanf("%f", &kilo);
	
	if (kilo>0)
	break;
	else
	puts("Lutfen gecerli bir kilo giriniz!");
}
	
	float vki = kilo / ((boy / 100.0) * (boy / 100.0));
	printf("Vucut kitle endeksiniz: %.2f\n", vki);
	
	float ideal_kiloe= 50 + 2.3* ((boy/2.54)-60);
	float ideal_kilok= 45 + 2.3* ((boy/2.54)-60);
	
	if (cinsiyet == 'E' || cinsiyet == 'e')
	printf("Ideal kilonuz: %.2f\n", ideal_kiloe);
	
	else if (cinsiyet == 'K'|| cinsiyet =='k')
	printf ("Ideal kilonuz: %.2f\n", ideal_kilok);
	
	if(vki < 18.5) {
		puts("Cok zayifsiniz.");
		puts("=> Daha saglikli bir kiloya ulasmak icin:");
		puts("- Gunluk kalori aliminizi artirin.");
		puts("- Protein ve karbonhidrat yonunden zengin besinler tuketin.");
		puts("- Doktor veya diyetisyen kontrolunde kilo alma plani uygulayin.");
		puts("- Duzenli uyuyun ve stres seviyenizi azaltin.");
	}
	else if(vki >= 18.5 && vki <= 24.9) {
		puts("Sagliklisiniz!");
		puts("=> Mevcut kilonuzu korumak icin:");
		puts("- Dengeli beslenmeye devam edin.");
		puts("- Haftada en az 3 gun egzersiz yapin.");
		puts("- Yeterli su tuketin ve duzenli uyuyun.");
		puts("- Fast food ve sekerli icecekleri sinirlayin.");
	}
	else if(vki >= 25.0 && vki <= 29.9) {
		puts("Sismansiniz (fazla kilolusunuz).");
		puts("=> Ideal kilonuza ulasmak icin:");
		puts("- Gunluk kalori aliminizi azaltin, sebze ve meyve agirlikli beslenin.");
		puts("- Haftada 3-5 gun tempolu yuruyus veya spor yapin.");
		puts("- Gazli iceceklerden ve islenmis gidalardan uzak durun.");
		puts("- Uyku duzeninize dikkat edin.");
	}
	else if(vki >= 30.0 && vki <= 39.9) {
		puts("Obezsiniz.");
		puts("=> Sagliginizi korumak icin:");
		puts("- Bir beslenme uzmanina veya doktora danisin.");
		puts("- Dusuk kalorili ve dengeli bir diyet plani olusturun.");
		puts("- Duzenli fiziksel aktiviteye baslayin (ornegin yuruyus, yuzme).");
		puts("- Sigaradan ve alkol tuketiminden kacinin.");
	}
	else {
		puts("Morbid obezsiniz.");
		puts("=> Ciddi saglik riskleri altindasiniz.");
		puts("- En kisa zamanda bir doktora veya diyetisyene basvurun.");
		puts("- Kademeli kilo kaybi icin profesyonel destek alin.");
		puts("- Duzenli egzersiz ve tibbi kontrolleri aksatmayin.");
		puts("- Saglikli beslenme aliskanliklarini kalici hale getirin.");
	}
	system("pause");
	return 0;
}
