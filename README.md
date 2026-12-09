# Clase-6-
### Problema 1 
``` cpp
#include <iostream>
#include <string>
using namespace std;

// Clase base
class Animal {
private: 
string Raza;
public:

Animal (string r){
    Raza = r;
}
 string getRaza(){
     return Raza;
 }
    void comer() {
        cout << "El animal come" << endl;
    }
};

// Clase derivada
class Perro : public Animal {
    
private: 

string Nombre;

public:

Perro (string r, string n):Animal(r){
    Nombre = n;
}
    void ladrar() {
        cout << "El perro ladra" << endl;
    }
    
void mostrar(){
    cout<<"Nombre: "<< getRaza() <<endl;
    cout << "Raza: "<< Nombre<<endl;
}
};

int main() {
    Perro p{"Alma", "Salchicha"};
    p.comer();   // heredado
    p.ladrar(); // propio
    p.mostrar();
}
```
