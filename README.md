# -print-the-no.-which-is-repeting-in-the-given-array.js

// C++ program for function overloading.cpp
#include <iostream>

void area(int a){
    std::cout << a*a<<std::endl;
}
void area(double a){
    std::cout << 2*a<<std::endl;
}
void area(int a,int b){
    std::cout << a*b<<std::endl;
}
int main() {
    area(4.5);
    area(2);
    area(2,3);
    return 0;
}
