#include <stdio.h>
int main()
{
FILE *fp1, *fp2;
int ch, choice;
char key = 'K';
printf("===== FILE ENCRYPTION AND DECRYPTION =====\n");
printf("1. Encryption\n");
printf("2. Decryption\n");
printf("\nEnter your choice: ");
scanf("%d", &choice);
if (choice == 1)
{
fp1 = fopen("input.txt", "rb");
fp2 = fopen("encrypted.txt", "wb");
}
else if (choice == 2)
{
fp1 = fopen("encrypted.txt", "rb");
fp2 = fopen("decrypted.txt", "wb");
}
else
{
printf("\nInvalid choice.\n");
return 0;
}
if (fp1 == NULL || fp2 == NULL)
{
printf("\nUnable to open file.\n");
if (fp1 != NULL)
fclose(fp1);
if (fp2 != NULL)
fclose(fp2);
return 0;
}
while ((ch = fgetc(fp1)) != EOF)
{
ch = ch ^ key;
fputc(ch, fp2);
}
fclose(fp1);
fclose(fp2);
if (choice == 1)
printf("\nFile Encrypted Successfully.\n");
else
printf("\nFile Decrypted Successfully.\n");
return 0;
}
