#include <iostream>
#include <conio.h>
#include <stdio.h>
#include <windows.h>
#include <string.h>
#include <fstream>
using namespace std;
int main ()
{
    int x, y;
    cout << "Enter number of lines:";
    cin >> x;
    cout << "Enter number of columns:";
    cin >> y; 
    cout << "Enetr the name of the map: ";   
    string Name;
    cin >> Name;

    int p=x+y-2;
    int al=-3, au=3, bl=2, bu=5;
    int j=0, i=0, sum=0;
    // cout << sum <<endl;
    //مشخص کردن m
    int table[x][y];
for (i=0; i<x; i++){
        table[i][j]=rand()%6-3;
        while (table[i][j]==0){
            table[i][j]=rand()%6-3;
        }
        sum+=table[i][j];

    }
    // for (i=0; i<x; i++){
    //     cout << table[i][j] << endl;
    // }
    i=x-1;
    for (j=1; j<y-1; j++){
        table[i][j]=rand()%6-3;
        while (table[i][j]==0){
            table[i][j]=rand()%6-3;
        }
        sum+=table[i][j];

    }
    // cout << sum <<endl;
    //مشخص کردن m
    table[x-1][y-1]=sum;
    //تعیین بلوک های صفر
    int numberOfBlocks=rand()%(bu-bl)+bl;
    int X1[numberOfBlocks], Y1[numberOfBlocks];
    for (int o=0; o<numberOfBlocks; o++){
        X1[o]=rand()%(x-2);
        Y1[o]=rand()%(y-2)+1;
        
    }
    for (int o=0; o<numberOfBlocks; o++){
        for (int z=numberOfBlocks-1; z>=numberOfBlocks-1-o; z--){
            if (X1[o]==X1[z] && Y1[o]==Y1[z]){
                X1[o]=rand()%(x-2);
                Y1[o]=rand()%(y-2)+1;
            }
        }
        table[X1[o]][Y1[o]]=0;
    }
     //تعیین بقیه خانه های جدول
    for (i=0; i<x-1; i++){
        for (j=1; j<y; j++){
            for (int o=0; o<numberOfBlocks; o++){
                if (i==X1[o] && j==Y1[o]){
                    table[i][j]=0;
                    break;
                }
                else {
                    table[i][j]=rand()%(au-al)+al;
                    while (table[i][j]==0){
                        table[i][j]=rand()%6-3;
                    }
                    break;
                }
            }
        }
    }
    //اسم نقشه



    //رسم جدول

        char upperLeftCorner=218, horizontalLine=196, upperRightCorner=191, verticalLine=179, middle=197, lowerRightCorner=217, middleLeftCorner=195, middleRightCorner=180, lowerLeftCorner=192, upper=194, lower=193;
    //خط اول جدول
    cout << upperLeftCorner;
    for (int it=0; it<y-1; it++){
        for (int i=0; i<5; i++)
            cout << horizontalLine;
        cout << upper;
    }
    for (int it=0; it<5; it++)
        cout << horizontalLine;
    cout << upperRightCorner << endl;
    //n خط وسط جدول
    
    for (int i=0; i<x; i++){
        cout << verticalLine;
        for (int j=0; j<y; j++){
            if (table[i][j] >=0)
                cout << "  " << table[i][j] << "  " << verticalLine;
            else {cout << " " << table[i][j] << "  " << verticalLine;}
        }
        cout << endl;
        if (i!=x-1){
            cout << middleLeftCorner;
            for (int j=0; j<y-1; j++){
             for (int it=0; it<5; it++)
                    cout << horizontalLine;
                cout << middle;
            }
            for (int it=0; it<5; it++)
                cout << horizontalLine;
            cout << middleRightCorner << endl;
        }
    }
    //خط آخر جدول
    cout <<lowerLeftCorner;
    for (int i=0; i<y-1; i++){
        for (int it=0; it<5; it++)
            cout << horizontalLine;
        cout << lower;       
    }
    for (int it=0; it<5; it++)
        cout << horizontalLine;
    cout<<lowerRightCorner;

    
    //saving table in file "maps.txt"

    ofstream fout;
    fout.open("maps.txt");
    //name of the map:
    fout << Name << endl;
    fout << x << y << endl;
    
    for (int i=0; i<x; i++){
        for (int j=0; j<y; j++){
            fout << table[i][j] << "\t";
        }
    }
    fout << endl;

}
