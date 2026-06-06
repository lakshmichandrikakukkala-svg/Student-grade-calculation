# Student-grade-calculation
#include<stdio.h>
char calculate(float percentage);

struct Student {
    char name[30];
    int rollno;
    float percentage;
};

int main() {
    int n;
    struct Student s[10];
    char grade;
    printf("Enter how many students details you want: ");
    scanf("%d", &n);

    for(int i = 0; i < n; i++) {
        printf("\nEnter details for student %d (Name, RollNo, Percentage):\n", i + 1);
        scanf("%s", &s[i].name);
        scanf("%d", &s[i].rollno);      
        scanf("%f", &s[i].percentage);  
    }

    printf("\n--- RESULTS ---\n");
    for(int i = 0; i < n; i++) {
        printf("\nStudent %d details:\n", i + 1);
        printf("Name: %s \n", s[i].name);
        printf("Roll no: %d \n", s[i].rollno);
        printf("Percentage: %.2f \n", s[i].percentage);
        grade = calculate(s[i].percentage); 
        
        printf("Roll No %d got %c grade\n", s[i].rollno, grade);
    }
    return 0;
}
char calculate(float percentage) {
    if(percentage >= 90) return 'O';
    if(percentage >= 80) return 'A';
    if(percentage >= 70) return 'B';
    if(percentage >= 60) return 'C';
    if(percentage >= 50) return 'D';
    else return 'F';
}
