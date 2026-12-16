# C++ enum yapısı
## Nerede karşılaştım?
Enum yapısını BSM103 dersinin enum, struct ve typedef konusunu çalışırken gördüm ve dikkatimi çekti.
## Ne öğrendim?
Enum birbiriyle ilgili sabit değerlere sayı yerine anlamlı isimler vermeni sağlayan bir veri türüdür
## Örnek
```
#include <iostream>
using namespace std;

enum Gun { PZT, SAL, CAR, PER, CUM };

int main() {
    Gun bugun = CAR;

    switch (bugun) {
        case PZT: cout << "Hafta basi" << endl; break;
        case CUM: cout << "Hafta sonu yakin" << endl; break;
        default:  cout << "Hafta ortasi" << endl; break;
    }

    cout << "CAR degeri: " << bugun << endl;
    return 0;
}v
```
## Kaynak
[cppreference - Enumeration declaration](https://en.cppreference.com/w/cpp/language/enum)






