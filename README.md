#include <iostream> 
#include <string> 
#include <vector> 
#include <fstream> 
using namespace std;

int main() { 
    ifstream readFile("history.txt"); 
    int index = 0; 
    string mapName[10], UserName[10], duration1[10], date1[10], result1[10]; 
    
    if (readFile.is_open()) { 
        // Read the file and store the information in reverse order
        while (!readFile.eof()) {
            readFile >> mapName[index % 10] >> UserName[index % 10] >> duration1[index % 10] >> date1[index % 10] >> result1[index % 10]; 
            index++; 
        } 
        
        readFile.close();

        // Print the information in reverse order
        cout << "Information of the last 10 games played:\n"; 
        for (int it = index - 1; it >= index - 10; it--) { 
            cout << "Game " << index - it << ":\n"; 
            cout << "Map's name: " << mapName[it % 10] << endl; 
            cout << "Username: " << UserName[it % 10] << endl; 
            cout << "Duration: " << duration1[it % 10] << " seconds" << endl; 
            cout << "Date: " << date1[it % 10] << endl; 
            cout << "Result: " << result1[it % 10] << endl; 
        } 

    } 
    else {
        cout << "Unable to open the file." << endl;
    }
    
    return 0;
}
