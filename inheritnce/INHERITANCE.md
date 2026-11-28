![[Pasted image 20261016232302.png]]next

![[Pasted image 20261016232501.png]]next
![[Pasted image 20261016232632.png]]next 

![[Pasted image 20261017190532.png]]next

![[Pasted image 20261017190651.png]]next
![[Pasted image 20261017191159.png]]next
![[Pasted image 20261017191709.png]]#include <iostream>
#include <string>
using namespace std;

class Vehicle {
public:
    string name;
    string model;
    int noOfTyres;

    Vehicle(string _name, string _model, int _noOfTyres) {
        name = _name;
        model = _model;
        noOfTyres = _noOfTyres;
    }

    void start_engine() {
        cout << "Engine is starting " << name << " " << model << endl;
    }

    void stop_engine() {
        cout << "Engine is stopping " << name << " " << model << endl;
    }
};

class Car : public Vehicle {
public:
    int noOfDoors;
    string transmissionType;

    Car(string _name, string _model, int _noOfTyres,
        int _noOfDoors, string _transmissionType)
        : Vehicle(_name, _model, _noOfTyres) {

        noOfDoors = _noOfDoors;
        transmissionType = _transmissionType;
    }

    void startAC() {
        cout << "AC has started in " << name << endl;
    }
};

int main() {
    Car c1("Toyota", "Fortuner", 4, 4, "Automatic");

    c1.start_engine();
    c1.startAC();
    c1.stop_engine();

    cout << "Name: " << c1.name << endl;
    cout << "Model: " << c1.model << endl;
    cout << "Number of tyres: " << c1.noOfTyres << endl;
    cout << "Number of doors: " << c1.noOfDoors << endl;
    cout << "Transmission type: " << c1.transmissionType << endl;

    return 0;
}