#include<stdio.h>
#include<string.h>
void addBooks();
void searchBooks();
void changeStatus();
void checkAvailibity();
int main(){
  while(1){
    printf("1. Add new books\n");
    printf("2. Search for a book by name\n");
    printf("3. Change books status\n");
    printf("4. See all the listed books\n");
            printf("---------------------------------------------");
        int choice;
        printf("Enter your choice from (1-4):");
        scanf("%d",&choice);
        if(choice <1 || choice >5)
            printf("Invalid choice!\n");
        else{
            if(choice == 1){
                addBooks();
            }
            else if(choice == 2){
                seachBooks();
            }
            else if(choice ==3){
                changeStatus();
            }
            else if(choice == 4){
                checkAvailability();
            }
            else if(choice == 5){
                printf("Thank you for using our system!\n");
                break;
            }
        }
    }
    return 0;
}
