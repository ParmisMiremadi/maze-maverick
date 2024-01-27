#include <iostream>
#include <fstream>
#include <string>
#include <vector>
#include <windows.h>
#include <stdio.h>
#include <ctime>
using namespace std;
typedef enum
{
    BLACK = 0,
    BLUE = 1,
    GREEN = 2,
    AQUA = 3,
    RED = 4,
    PURPLE = 5,
    YELLOW = 6,
    WHITE = 7,
    GRAY = 8,
    LIGHT_BLUE = 9,
    LIGHT_GREEN = 10,
    LIGHT_AQUA = 11,
    LIGHT_RED = 12,
    LIGHT_PURPLE = 13,
    LIGHT_YELLOW = 14,
    LIGHT_WHITE = 15
} ConsoleColors;
typedef HANDLE Handle;
typedef CONSOLE_SCREEN_BUFFER_INFO BufferInfo;
typedef WORD Word;
short setTextColor(const ConsoleColors foreground)
{
    Handle consoleHandle = GetStdHandle(STD_OUTPUT_HANDLE);
    BufferInfo bufferInfo;
    if (!GetConsoleScreenBufferInfo(consoleHandle, &bufferInfo))
        return 0;
    Word color = (bufferInfo.wAttributes & 0xF0) + (foreground & 0x0F);
    SetConsoleTextAttribute(consoleHandle, color);
    return 1;
}

int main()
{
    // Menu

    int cho;
    int **tab;
    int **tempTab;

    ifstream file("maps.txt");
    vector<string> maps;
    string map;
    unsigned choice;
    string filename;
    string line;
    int element;
    vector<int> vec;
    int x1, y1;
    int xtemp, ytemp;
    ifstream file1(filename);
    do
    {
        cout << "Enter one of the following options:" << endl;
        cout << "1. Choose from existing maps" << endl
             << "2. Import a custum map" << endl;
        cin >> cho;
        switch (cho)
        {
        case 1:
        { // انتخاب نقشه مد نظر در فایل نقشه
            int z = 1;
            if (file.is_open())
            {
                cout << "Maps list:" << endl;
                while (file >> map)
                {
                    cout << z << ". " << map << endl;
                    maps.push_back(map);
                    file >> xtemp >> ytemp;

                    tempTab = new int *[xtemp];
                    for (int i = 0; i < xtemp; i++)
                    {
                        tempTab[i] = new int[ytemp];
                        for (int j = 0; j < ytemp; j++)
                            file >> tempTab[i][j];
                    }
                    z++;
                }
                file.close();

                cout << "Please enter the number of your desired map: ";
                cin >> choice;
                if (choice > 0 && choice <= maps.size())
                {
                    cout << maps[choice - 1] << ": " << endl;
                    ofstream writeNameInFile("history.txt", ios::app);
                    if (writeNameInFile.is_open())
                    {
                        writeNameInFile << maps[choice - 1] << endl;
                        writeNameInFile.close();
                    }
                }
                else
                {
                    cout << "The entered number is not valid" << endl;
                }

                file.open("maps.txt");
                if (file.is_open())
                {
                    while (file >> map)
                    {

                        if (map == maps[choice - 1])
                        {
                            file >> x1 >> y1;
                            tab = new int *[x1];

                            for (int i = 0; i < x1; i++)
                            {
                                tab[i] = new int[y1];
                                for (int j = 0; j < y1; j++)
                                    file >> tab[i][j];
                            }
                        }
                        else
                        {
                            file >> xtemp >> ytemp;
                            int b;
                            for (int i = 0; i < xtemp; i++)
                            {
                                for (int j = 0; j < ytemp; j++)
                                {
                                    file >> b;
                                }
                            }
                        }
                    }
                    file.close();
                }
                break;
            }
        }

        case 2:
        {
            cout << "Enter the name of the file: ";
            cin >> filename;
            if (file1.is_open())
            {
                // فرض بر اینکه در فایل مورد نظر،اول اسم نقشه، بعد تعداد سطرها
                //  بعد تعداد ستون ها و بعد به ترتیباعضای آرایه ذخیره شده اند
                while (file1 >> line)
                {
                    cout << line << ": " << endl; // the name of the map
                    file1 >> x1 >> y1;            // getting the size of the table from the file.
                    while (file >> element)       // getting the elements of the array(table)
                    {
                        vec.push_back(element);
                    }
                }

                int b = 0;
                for (int i = 0; i < x1; i++)
                { // making the 2d array, tab
                    for (int j = 0; j < y1; j++)
                    {
                        tab[i][j] = vec[b];
                        b++;
                    }
                }
                file1.close();
            }
            else
            {
                cout << "Unable to open file" << endl;
            }
            break;
        }

        default:
        {
            cout << "No such option! Please enter either 1 or 2.";
            break;
        }
        }
    } while (cho != 1 && cho != 2);
    //********************************************************************************************//
    //********************************************************************************************//
    int p = x1 + y1 - 2;
    // Getting username from the user
    string name;
    cout << "Please enter your username: ";
    cin >> name;
    ofstream outputFile("history.txt", ios::app);
    if (outputFile.is_open())
    {
        outputFile << name << endl;
        outputFile.close();
    }
    // رسم جدول
    int i = 0, j = 0;
    char upperLeftCorner = 218, horizontalLine = 196, upperRightCorner = 191, verticalLine = 179, middle = 197, lowerRightCorner = 217, middleLeftCorner = 195, middleRightCorner = 180, lowerLeftCorner = 192, upper = 194, lower = 193;
    // خط اول جدول
    cout << upperLeftCorner;
    for (int it = 0; it < y1 - 1; it++)
    {
        for (int ix = 0; ix < 5; ix++)
            cout << horizontalLine;
        cout << upper;
    }
    for (int it = 0; it < 5; it++)
        cout << horizontalLine;
    cout << upperRightCorner << endl;
    // n خط وسط جدول

    for (int i = 0; i < x1; i++)
    {
        cout << verticalLine;
        for (int j = 0; j < y1; j++)
        {
            if (tab[i][j] >= 0)
            {
                if (i == 0 && j == 0)
                {
                    setTextColor(LIGHT_GREEN);
                }
                cout << "  " << tab[i][j] << "  ";
                setTextColor(LIGHT_WHITE);
                cout << verticalLine;
            }
            else
            {
                if (i == 0 && j == 0)
                {
                    setTextColor(LIGHT_GREEN);
                }
                cout << " " << tab[i][j] << "  ";
                setTextColor(LIGHT_WHITE);
                cout << verticalLine;
            }
        }
        cout << endl;
        if (i != x1 - 1)
        {
            cout << middleLeftCorner;
            for (int j = 0; j < y1 - 1; j++)
            {
                for (int it = 0; it < 5; it++)
                    cout << horizontalLine;
                cout << middle;
            }
            for (int it = 0; it < 5; it++)
                cout << horizontalLine;
            cout << middleRightCorner << endl;
        }
    }
    // خط آخر جدول
    cout << lowerLeftCorner;
    for (int ix = 0; ix < y1 - 1; ix++)
    {
        for (int it = 0; it < 5; it++)
            cout << horizontalLine;
        cout << lower;
    }
    for (int it = 0; it < 5; it++)
        cout << horizontalLine;
    cout << lowerRightCorner << endl;

    //************************************************************************************************************//
    // زمان بازی
    clock_t start = clock();
    // playing
    vector<int> answer;
    answer.push_back(tab[0][0]);
    bool finish = false;
    char move;
    int i1 = 0, j1 = 0;
    bool Bool[x1][y1];
    for (int it = 0; it < x1; it++)
    {
        for (int ix = 0; ix < y1; ix++)
        {
            Bool[it][ix] = false;
        }
    }
    Bool[0][0] = true;
    cout << "In the map you've chosen, your current position is the upper left element of the table."
         << "\nChoose your moves to get from the starting position to the lower right element, so that"
         << "\nthe sum of all the elements you've stepped on equals the last (lower right) element of \nthe table."
         << " Also, the length of the path you take must equal " << p << "."
         << "\nYour moves should be either one of these: r for right, l for left, u for up, d for down. \n";
    do
    {
        cin >> move;
        switch (move)
        {
        case 'r':
        {
            if (tab[i1][j1 + 1] != 0)
            {
                if (j1 != y1 - 1)
                {
                    j1++;
                    Bool[i1][j1] = true;
                    answer.push_back(tab[i1][j1]);
                    system("cls");
                    // Updated map
                    int i = 0, j = 0;
                    char upperLeftCorner = 218, horizontalLine = 196, upperRightCorner = 191, verticalLine = 179, middle = 197, lowerRightCorner = 217, middleLeftCorner = 195, middleRightCorner = 180, lowerLeftCorner = 192, upper = 194, lower = 193;
                    // خط اول جدول
                    cout << upperLeftCorner;
                    for (int it = 0; it < y1 - 1; it++)
                    {
                        for (int ix = 0; ix < 5; ix++)
                            cout << horizontalLine;
                        cout << upper;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << upperRightCorner << endl;
                    // n خط وسط جدول

                    for (int i = 0; i < x1; i++)
                    {
                        cout << verticalLine;
                        for (int j = 0; j < y1; j++)
                        {
                            if (tab[i][j] >= 0)
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << "  " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                            else
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << " " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                        }
                        cout << endl;
                        if (i != x1 - 1)
                        {
                            cout << middleLeftCorner;
                            for (int j = 0; j < y1 - 1; j++)
                            {
                                for (int it = 0; it < 5; it++)
                                    cout << horizontalLine;
                                cout << middle;
                            }
                            for (int it = 0; it < 5; it++)
                                cout << horizontalLine;
                            cout << middleRightCorner << endl;
                        }
                    }
                    // خط آخر جدول
                    cout << lowerLeftCorner;
                    for (int ix = 0; ix < y1 - 1; ix++)
                    {
                        for (int it = 0; it < 5; it++)
                            cout << horizontalLine;
                        cout << lower;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << lowerRightCorner << endl;

                    //*******//
                    if (j1 == y1 - 1 && i1 == x1 - 1)
                        finish = true;
                    else
                    {
                        cout << "Choose r for right, l for left, u for up, d for down. \n"
                             << "Enter your next move: \n";
                    }
                }
                else
                {
                    cout << "Can't go further right, sorry. Please choose another move.\n";
                }
            }
            else if (tab[i1][j1 + 1] == 0)
            {
                cout << "Sorry! You've encountered a block. Try another move.\n";
            }
            break;
        }
        case 'l':
        {
            if (j1 != 0)
            {
                if (tab[i1][j1 - 1] != 0)
                {
                    j1--;
                    Bool[i1][j1] = true;
                    answer.push_back(tab[i1][j1]);
                    system("cls");
                    // cout << "going left.\n";
                    // Updated map
                    int i = 0, j = 0;
                    char upperLeftCorner = 218, horizontalLine = 196, upperRightCorner = 191, verticalLine = 179, middle = 197, lowerRightCorner = 217, middleLeftCorner = 195, middleRightCorner = 180, lowerLeftCorner = 192, upper = 194, lower = 193;
                    // خط اول جدول
                    cout << upperLeftCorner;
                    for (int it = 0; it < y1 - 1; it++)
                    {
                        for (int ix = 0; ix < 5; ix++)
                            cout << horizontalLine;
                        cout << upper;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << upperRightCorner << endl;
                    // n خط وسط جدول

                    for (int i = 0; i < x1; i++)
                    {
                        cout << verticalLine;
                        for (int j = 0; j < y1; j++)
                        {
                            if (tab[i][j] >= 0)
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << "  " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                            else
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << " " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                        }
                        cout << endl;
                        if (i != x1 - 1)
                        {
                            cout << middleLeftCorner;
                            for (int j = 0; j < y1 - 1; j++)
                            {
                                for (int it = 0; it < 5; it++)
                                    cout << horizontalLine;
                                cout << middle;
                            }
                            for (int it = 0; it < 5; it++)
                                cout << horizontalLine;
                            cout << middleRightCorner << endl;
                        }
                    }
                    // خط آخر جدول
                    cout << lowerLeftCorner;
                    for (int ix = 0; ix < y1 - 1; ix++)
                    {
                        for (int it = 0; it < 5; it++)
                            cout << horizontalLine;
                        cout << lower;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << lowerRightCorner << endl;
                    cout << "Choose r for right, l for left, u for up, d for down. \n"
                         << "Enter your next move: \n";

                    //*******//
                }
                else if (tab[i1][j1 - 1] == 0)
                {
                    cout << "Sorry! You've encountered a block. Try another move.\n";
                }
            }
            else
            {
                cout << "Can't go further left, sorry. Please choose another move.\n";
            }

            break;
        }
        case 'u':
        {
            if (i1 != 0)
            {
                if (tab[i1 - 1][j1] != 0)
                {
                    i1--;
                    Bool[i1][j1] = true;
                    answer.push_back(tab[i1][j1]);
                    system("cls");
                    // Updated map
                    char upperLeftCorner = 218, horizontalLine = 196, upperRightCorner = 191, verticalLine = 179, middle = 197, lowerRightCorner = 217, middleLeftCorner = 195, middleRightCorner = 180, lowerLeftCorner = 192, upper = 194, lower = 193;
                    // خط اول جدول
                    cout << upperLeftCorner;
                    for (int it = 0; it < y1 - 1; it++)
                    {
                        for (int ix = 0; ix < 5; ix++)
                            cout << horizontalLine;
                        cout << upper;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << upperRightCorner << endl;
                    // n خط وسط جدول

                    for (int i = 0; i < x1; i++)
                    {
                        cout << verticalLine;
                        for (int j = 0; j < y1; j++)
                        {
                            if (tab[i][j] >= 0)
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << "  " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                            else
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << " " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                        }
                        cout << endl;
                        if (i != x1 - 1)
                        {
                            cout << middleLeftCorner;
                            for (int j = 0; j < y1 - 1; j++)
                            {
                                for (int it = 0; it < 5; it++)
                                    cout << horizontalLine;
                                cout << middle;
                            }
                            for (int it = 0; it < 5; it++)
                                cout << horizontalLine;
                            cout << middleRightCorner << endl;
                        }
                    }
                    // خط آخر جدول
                    cout << lowerLeftCorner;
                    for (int ix = 0; ix < y1 - 1; ix++)
                    {
                        for (int it = 0; it < 5; it++)
                            cout << horizontalLine;
                        cout << lower;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << lowerRightCorner << endl;
                    cout << "Choose r for right, l for left, u for up, d for down. \n"
                         << "Enter your next move: \n";

                    //*******//
                }
                else if (tab[i1 - 1][j1] == 0)
                {
                    cout << "Sorry! You've encountered a block. Try another move.\n";
                }
            }
            else
            {
                cout << "Can't go further up, sorry. Please choose another move.\n";
            }

            break;
        }
        case 'd':
        {
            if (i1 != x1 - 1)
            {
                if (tab[i1 + 1][j1] != 0)
                {
                    i1++;
                    Bool[i1][j1] = true;
                    answer.push_back(tab[i1][j1]);
                    system("cls");
                    // Updated map
                    int i = 0, j = 0;
                    char upperLeftCorner = 218, horizontalLine = 196, upperRightCorner = 191, verticalLine = 179, middle = 197, lowerRightCorner = 217, middleLeftCorner = 195, middleRightCorner = 180, lowerLeftCorner = 192, upper = 194, lower = 193;
                    // خط اول جدول
                    cout << upperLeftCorner;
                    for (int it = 0; it < y1 - 1; it++)
                    {
                        for (int ix = 0; ix < 5; ix++)
                            cout << horizontalLine;
                        cout << upper;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << upperRightCorner << endl;
                    // n خط وسط جدول

                    for (int i = 0; i < x1; i++)
                    {
                        cout << verticalLine;
                        for (int j = 0; j < y1; j++)
                        {
                            if (tab[i][j] >= 0)
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << "  " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                            else
                            {
                                if (Bool[i][j])
                                {
                                    setTextColor(LIGHT_GREEN);
                                }
                                cout << " " << tab[i][j] << "  ";
                                setTextColor(LIGHT_WHITE);
                                cout << verticalLine;
                            }
                        }
                        cout << endl;
                        if (i != x1 - 1)
                        {
                            cout << middleLeftCorner;
                            for (int j = 0; j < y1 - 1; j++)
                            {
                                for (int it = 0; it < 5; it++)
                                    cout << horizontalLine;
                                cout << middle;
                            }
                            for (int it = 0; it < 5; it++)
                                cout << horizontalLine;
                            cout << middleRightCorner << endl;
                        }
                    }
                    // خط آخر جدول
                    cout << lowerLeftCorner;
                    for (int ix = 0; ix < y1 - 1; ix++)
                    {
                        for (int it = 0; it < 5; it++)
                            cout << horizontalLine;
                        cout << lower;
                    }
                    for (int it = 0; it < 5; it++)
                        cout << horizontalLine;
                    cout << lowerRightCorner << endl;

                    //*******//

                    if (i1 == x1 - 1 && j1 == y1 - 1)
                        finish = true;
                    else
                    {
                        cout << "Choose r for right, l for left, u for up, d for down. \n"
                             << "Enter your next move: \n";
                    }
                }
                else if (tab[i1 + 1][j1] == 0)
                {
                    cout << "Sorry! You've encountered a block. Try another move.\n";
                }
            }
            else
            {
                cout << "Can't go further down, sorry. Please choose another move.\n";
            }

            break;
        }

        default:
        {
            cout << "Please enter r, l, u or d \n";
            break;
        }
        }
    } while (!finish);
    // Duration
    clock_t end = clock();
    double duration = (double)(end - start) / CLOCKS_PER_SEC;
    ofstream outputFile1("history.txt", ios::app);
    if (outputFile1.is_open())
    {
        outputFile1 << duration << endl;
        outputFile1.close();
    }
    // بررسی جواب

    // تاریخ و ذخیره در فایل
    time_t now = time(0);
    tm *ltm = localtime(&now);
    int year = 1900 + ltm->tm_year;
    int month = 1 + ltm->tm_mon;
    int day = ltm->tm_mday;
    ofstream outputFile2("history.txt", ios::app);
    if (outputFile2.is_open())
    {
        outputFile2 << year << "/" << month << "/" << day << endl;
        outputFile2.close();
    }

    // بررسی جواب
    ofstream outF("history.txt", ios::app);

    int size = answer.size();
    // p طول
    if ((size - 1) != p)
    {
        cout << "Your chosen path has the wrong length.\n";
        cout << "You lose!" << endl;
        outF << "Loss" << endl;
    }
    else
    {
        int lastnum = answer[size - 1];
        int sum = 0;
        for (int i = 0; i < size - 1; i++)
        {
            sum = sum + answer[i];
        }
        if (sum != lastnum)
        {
            cout << "Wrong path.\n";
            cout << "You lose!" << endl;
            if (outF.is_open())
            {
                outF << "Loss" << endl;
            }
        }
        else
        {
            cout << "You have won!" << endl;
            if (outF.is_open())
            {
                outF << "Win" << endl;
            }
        }
    }
}
