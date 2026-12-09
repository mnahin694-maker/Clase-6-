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
### Problema 2
``` cpp
#include <iostream>
using namespace std;

// Clase base
class Empleado {
private:
string Nombre;
public:

Empleado (string n){
    Nombre = n;
}
string getNombre(){
    return Nombre;
}
    void trabajar() {
        cout << "El empleado trabaja aqui" << endl;
    }
};

// Clase derivada
class Programador : public Empleado {
private:
string Lenguaje;
public:

Programador (string n, string l): Empleado(n){
    Lenguaje = l;
}
    void programar() {
        cout << "El programador escribe codigo" << endl;
    }
    void mostrar(){
        cout << "Nombre del empleado: "<<getNombre()<<endl;
        cout << "Lenguaje utilizado: "<< Lenguaje << endl;
    }
};

int main() {
    Programador p{"Ana", "C++"};
    p.trabajar();
    p.programar();
    p.mostrar();
    return 0;
}
```

### Problema 3
``` cpp
#include <iostream>
#include <string>
using namespace std;

// Clase base
class Empleado {
protected:
string empresa;
private:
    string nombre;

public:
    Empleado(string n, string e) {
        nombre = n;
        empresa = e;
    }
    string getempresa(){
        return empresa;
    }

    string getNombre() {
        return nombre;
    }

    void trabajar() {
        cout << "El empleado trabaja aqui" << endl;
    }
};

// Clase derivada
class Programador : public Empleado {
private:
    string lenguaje;

public:
    Programador(string n, string e, string l) : Empleado(n, e) {
        lenguaje = l;
    }

    void mostrar() {
        cout << "Nombre: " << getNombre() << endl;
        cout << "Empresa: " << getempresa() << endl;
        cout << "Lenguaje: " << lenguaje << endl;
    }
    bool compareLenguaje(Programador& otro){
    if(lenguaje == otro.lenguaje){
        return true;
    }
    else{
        return false;
    }
    }
};




int main() {
    Programador p1("Ana", "TechSoft", "C++");
    Programador p2("Luis", "CodeSystems", "C++");
    p1.trabajar();
    p2.trabajar();
    p1.mostrar();
    p2.mostrar();
    
    if(p1.compareLenguaje(p2)){
        cout<<"Usan el mismo lenguaje."<<endl;
    }
    else {
        cout<<"Utilizan distitntos lenguajes."<<endl;
    }
    return 0;
}
```

