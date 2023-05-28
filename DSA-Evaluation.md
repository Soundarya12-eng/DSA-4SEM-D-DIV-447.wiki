1)# Finding the longest line in a string.
#include<stdio.h>
#include<stdlib.h>
int lent(char str[]);
//void copy(char longest[],char str[]);
int main()
{
    FILE *fp;
    char str[100][10],longest[100];
    int len=0,strlent,i,m,n;
    fp=fopen("line.txt","r");
    if(fp==NULL)
    {
        printf("error");
        return 0;

    }
    while(!feof(fp))
    {
        fgets(str[i],100,fp);
        strlent=lent(str[i]);
        if(len<strlent)
        {
          len=strlent;
          m=0;
          n=0;
          while(str[i][n]!='\0')
          {
              longest[m]=str[i][n];
              m++;
              n++;
          }
          longest[m]='\0';
        }
    puts(str[i]);
    }
    printf("longest line is\n");
    puts(longest);
    fclose(fp);
 return 0;
}

int lent(char str[])
{
    int i=0,len=0;
    while(str[i]!='\0')
    {
        i++;
        len++;
    }
    return len;
}
