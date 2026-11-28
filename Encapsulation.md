![[Pasted image 20261016224547.png]]

next 
![[Pasted image 20261016230845.png]]#include <iostream>
#include <string>
using namespace std;

class Student {
private:
    // Attributes
    int id;
    int age;
    string name;
    int nos;

    int* gpa;
    string gf;

public:
    // Default constructor
    Student() {
        id = 0;
        age = 0;
        name = "";
        nos = 0;
        gpa = nullptr;
        gf = "";

        cout << "Student default constructor called" << endl;
    }

    // Setters
    void setId(int id) {
        this->id = id;
    }

    void setAge(int age) {
        if (age > 0) {
            this->age = age;
        }
    }

    void setName(string name) {
        this->name = name;
    }

    void setNos(int nos) {
        if (nos >= 0) {
            this->nos = nos;
        }
    }

    // Getters
    int getId() const {
        return id;
    }

    int getAge() const {
        return age;
    }

    string getName() const {
        return name;
    }

    int getNos() const {
        return nos;
    }

    // Other methods
    void study() {
        cout << name << " is studying." << endl;
    }

    void sleep() {
        cout << name << " is sleeping." << endl;
    }

    void bunk() {
        cout << name << " is bunking classes." << endl;
    }
};

int main() {
    Student s;

    s.setId(101);
    s.setAge(20);
    s.setName("Rahul");
    s.setNos(5);

    cout << "ID: " << s.getId() << endl;
    cout << "Age: " << s.getAge() << endl;
    cout << "Name: " << s.getName() << endl;
    cout << "Number of subjects: " << s.getNos() << endl;

    s.study();
    s.sleep();
    s.bunk();

    return 0;
}