Java 

package seriefibonacci;

import java.util.Scanner;

public class SerieFibonacci {

 public static void main(String[] args) {

         Scanner sc = new Scanner(System.in);

        int numero,fibo1,fibo2,i;

        do{

            System.out.print("Introduce numero mayor que 1: ");

            numero = sc.nextInt();

        }while(numero<=1);

        System.out.println("Los " + numero + " primeros términos de la serie de Fibonacci son:"); 


        fibo1=1;

        fibo2=1; 

     System.out.print(fibo1 + " ");

        for(i=2;i<=numero;i++){

             System.out.print(fibo2 + " ");

             fibo2 = fibo1 + fibo2;

             fibo1 = fibo2 - fibo1;

        }

        System.out.println();

    }

}

![java ](https://www.dropbox.com/s/2xcwsdq8x1g4t9t/f.png?dl=0)

 
Python

fibonacci=[]

x=0

y=1

num = int(input("Numero de elementos:"))

for n in range(num):

    fibonacci.append(x+y)

    aux = x + y

    x = y

    y = aux

print(fibonacci)

 


