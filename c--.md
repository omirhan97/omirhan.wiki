#include<iostream>
#include<string.h>
#include<fstream>
#include<conio.h>
using namespace std;
int main()
{
string fam;
string fam1;
int nomer;
fstream fileoku("file.txt");
cout<<"Fam engiz:";
cin>>fam1;
cout<<"nomer:";
while(!fileoku.eof()){
	fileoku>>fam;
	fileoku>>nomer;
	if(fam1==fam){
		cout<<nomer;
		
	}
}
fileoku.close();
getch();
return 0;
}
