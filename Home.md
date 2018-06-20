/*3°) Ecrire un programme permettant d'afficher la transposée
d'une matrice 2 x 3 de nombres entiers et d'afficher le résultat */
#include <stdio.h>
#include <stdlib.h>
int main()
{
int i,j;
int A[2][3];
printf("Entrez les elements de la matrice:\n");
for(i=0;i<2;i++)
{
for(j=0;j<3;j++)
{
printf("A[%d][%d] = ",i,j);
scanf("%d",&A[i][j]);
}
}
printf("Matrice A : \n");
for(i=0;i<2;i++)
{
for(j=0;j<3;j++)
{
printf(" %d ",A[i][j]);
}
printf("\n");
}
printf("Matrice A transposee : \n");
for(i=0;i<3;i++)
{
for(j=0;j<2;j++)
{
printf("%d ",A[j][i]); //i et j sont inversés
}
printf("\n");
}
return 0;
}
***
