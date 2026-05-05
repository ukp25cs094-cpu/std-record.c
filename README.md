# std-record.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Student {
    int roll;
    char name[50];
    float mark1, mark2, mark3;
    float total;
};

void addStudent();
void displayStudents();
void generateRankList();

int main() {
    int choice;

    while (1) {
        printf("\n===== STUDENT RECORD MANAGEMENT =====\n");
        printf("1. Add Student Record\n");
        printf("2. Display All Student Records\n");
        printf("3. Generate Rank List\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addStudent();
                break;
            case 2:
                displayStudents();
                break;
            case 3:
                generateRankList();
                break;
            case 4:
                printf("Exiting Program...\n");
                exit(0);
            default:
                printf("Invalid choice! Try again.\n");
        }
    }

    return 0;
}

void addStudent() {
    FILE *fp;
    struct Student s;

    fp = fopen("students.dat", "ab");
    if (fp == NULL) {
        printf("File could not be opened!\n");
        return;
    }

    printf("\nEnter Roll Number: ");
    scanf("%d", &s.roll);

    printf("Enter Name: ");
    scanf(" %[^\n]", s.name);

    printf("Enter Marks of 3 Subjects: ");
    scanf("%f %f %f", &s.mark1, &s.mark2, &s.mark3);

    s.total = s.mark1 + s.mark2 + s.mark3;

    fwrite(&s, sizeof(struct Student), 1, fp);
    fclose(fp);

    printf("Student record added successfully!\n");
}

void displayStudents() {
    FILE *fp;
    struct Student s;

    fp = fopen("students.dat", "rb");
    if (fp == NULL) {
        printf("No records found!\n");
        return;
    }

    printf("\n===== STUDENT RECORDS =====\n");
    printf("Roll\tName\t\tMarks1\tMarks2\tMarks3\tTotal\n");

    while (fread(&s, sizeof(struct Student), 1, fp)) {
        printf("%d\t%-10s\t%.2f\t%.2f\t%.2f\t%.2f\n",
               s.roll, s.name, s.mark1, s.mark2, s.mark3, s.total);
    }

    fclose(fp);
}

void generateRankList() {
    FILE *fp;
    struct Student s[100], temp;
    int count = 0, i, j;

    fp = fopen("students.dat", "rb");
    if (fp == NULL) {
        printf("No records found!\n");
        return;
    }

    while (fread(&s[count], sizeof(struct Student), 1, fp)) {
        count++;
    }
    fclose(fp);

    if (count == 0) {
        printf("No student records available!\n");
        return;
    }

    // Sorting in descending order of total marks
    for (i = 0; i < count - 1; i++) {
        for (j = 0; j < count - i - 1; j++) {
            if (s[j].total < s[j + 1].total) {
                temp = s[j];
                s[j] = s[j + 1];
                s[j + 1] = temp;
            }
        }
    }

    printf("\n===== RANK LIST =====\n");
    printf("Rank\tRoll\tName\t\tTotal Marks\n");

    for (i = 0; i < count; i++) {
        printf("%d\t%d\t%-10s\t%.2f\n",
               i + 1, s[i].roll, s[i].name, s[i].total);
    }
}
