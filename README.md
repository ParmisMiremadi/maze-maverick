#include <iostream>
#include <string>
#include <vector>
#include <fstream>
using namespace std;

int main()
{
    ifstream readFile("history.txt");
    int index = 0;
    string mapName[10], UserName[10], duration1[10], date1[10], result1[10];
    if (readFile.is_open())
    {
        while (index != 10)
        {
            readFile >> mapName[index] >> UserName[index] >> duration1[index] >> date1[index] >> result1[index];
            index++;
        }
        cout << "Information of the last 10 games played:\n";
        for (int it = 0; it < 10; it++)
        {
            cout << "Game " << it + 1 << ":\n";
            cout << "Map's name: " << mapName[it] << endl;
            cout << "Username: " << UserName[it] << endl;
            cout << "Duration: " << duration1[it] << " seconds" << endl;
            cout << "Date: " << date1[it] << endl;
            cout << "Result: " << result1[it] << endl;
        }
        readFile.close();
    }
}
