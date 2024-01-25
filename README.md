//menu//main
#include <iostream>
using namespace std;
int main()
{
  cout << "1. Create a new map" << endl;
  cout << "2. Playground" << endl;
  cout << "3. Solve a maze" << endl;
  cout << "4. History" << endl;
  cout << "5. Exit" << endl;
  int choice1;
  do
  {
    cin >> choice1;
    switch (choice1)
    {
      case 1:
      {
        //create a new map
        break;
      }
      case 2:
      {
        //playground
        break;
      }
      case 3:
      {
        //solve a maze
        break;
      }
      case 4:
      {
        //history
        break;
      }
      case 5:
      {
        cout << "Exiting program";
        exit (0);
      }
      default:
      {
        cout << "Please enter one of the following numbers: 1,2,3,4 or 5" << endl;
        break;
      }
    }
  } while (true);
  return 0;
}
