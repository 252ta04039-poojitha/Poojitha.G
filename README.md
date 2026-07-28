# include<stdio.h>
int main() {
int n,temp,rev=0,rem;
printf("enter the number");
scanf("%d",&n);
temp=n;
while (n!=0){
rem=n%10;
revers=rev*10+rem;
n=n/10;
}
if(temp==rev)
printf("palindrome");
else
printf("not palindrome ");
return 0;
}
