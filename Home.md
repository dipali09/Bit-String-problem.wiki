#include<stdio.h>
unsigned long long int fib(unsigned long long int n)
{
  unsigned long long int a = 0, b = 1, c, i;
  for (i = 2; i <= n; i++)
  {
     c = a + b;
     a = b;
     b = c;
  }
  return b;
}

int main ()
{
    int t;
    scanf("%d",&t);
    while(t--)
    {
        unsigned long long int n;
        scanf("%llu",&n);
        printf("%llu\n", fib(n+2));
    }
  return 0;
}

Welcome to the Bit-String-problem wiki!
