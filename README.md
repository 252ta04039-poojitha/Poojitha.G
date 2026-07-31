#include<stdio.h>
int main()
{
int a,b,c;
printf("enter the numbers");
scanf("%d%d%d",&a,&b,&c);
if(a>=b&&a>=c)
printf("biggest number=%d",a);
else if(b>=a&&b>=c)
printf("biggest number=%d",b);
else
printf("biggest number=%d",c);
return 0;
}
