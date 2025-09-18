# Stud
Record mngt sys
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Student {
    int roll_no;
    char name[50];
    float percentage;
};

void insertRecord(struct Student records[], int *count);
void displayRecords(struct Student records[], int count);
void searchRecord(struct Student records[], int count);
void updateRecord(struct Student records[], int count);
void deleteRecord(struct Student records[], int *count);

int main() {
    struct Student student_records[100];
    int record_count = 0;
    int choice;

    do {
        printf("\n--- Student Record System Menu ---\n");
        printf("1. Insert Record\n");
        printf("2. Display Records\n");
        printf("3. Search Record\n");
        printf("4. Update Record\n");
        printf("5. Delete Record\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                insertRecord(student_records, &record_count);
                break;
            case 2:
                displayRecords(student_records, record_count);
                break;
            case 3:
                searchRecord(student_records, record_count);
                break;
            case 4:
                updateRecord(student_records, record_count);
                break;
            case 5:
                deleteRecord(student_records, &record_count);
                break;
            case 6:
                printf("Exiting program. Goodbye!\n");
                exit(0);
                break;
            default:
                printf("Invalid choice. Please try again.\n");
        }
    } while (choice != 6);

    return 0;
}

void insertRecord(struct Student records[], int *count) {
    if (*count >= 100) {
        printf("Error: Record limit reached. Cannot add more students.\n");
        return;
    }

    printf("\n--- Insert New Record ---\n");
    printf("Enter Roll Number: ");
    scanf("%d", &records[*count].roll_no);
    printf("Enter Name: ");
    scanf(" %s", records[*count].name);
    printf("Enter Percentage: ");
    scanf("%f", &records[*count].percentage);

    (*count)++;
    printf("Record inserted successfully!\n");
}

void displayRecords(struct Student records[], int count) {
    if (count == 0) {
        printf("No records to display.\n");
        return;
    }

    printf("\n--- Student Records ---\n");
    printf("--------------------------------------------------\n");
    printf("Roll No.\tName\t\tPercentage\n");
    printf("--------------------------------------------------\n");
    for (int i = 0; i < count; i++) {
        printf("%d\t\t%s\t\t%.2f\n", records[i].roll_no, records[i].name, records[i].percentage);
    }
    printf("--------------------------------------------------\n");
}

void searchRecord(struct Student records[], int count) {
    if (count == 0) {
        printf("No records to search.\n");
        return;
    }

    int search_roll_no;
    printf("\n--- Search Record ---\n");
    printf("Enter Roll Number to search: ");
    scanf("%d", &search_roll_no);

    int found = 0;
    for (int i = 0; i < count; i++) {
        if (records[i].roll_no == search_roll_no) {
            printf("Record found!\n");
            printf("Roll No: %d\n", records[i].roll_no);
            printf("Name: %s\n", records[i].name);
            printf("Percentage: %.2f\n", records[i].percentage);
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("Record with Roll Number %d not found.\n", search_roll_no);
    }
}

void updateRecord(struct Student records[], int count) {
    if (count == 0) {
        printf("No records to update.\n");
        return;
    }
    
    int update_roll_no;
    printf("\n--- Update Record ---\n");
    printf("Enter Roll Number of the record to update: ");
    scanf("%d", &update_roll_no);

    int found = 0;
    for (int i = 0; i < count; i++) {
        if (records[i].roll_no == update_roll_no) {
            printf("Record found. Enter new details:\n");
            printf("Enter new Name: ");
            scanf(" %s", records[i].name);
            printf("Enter new Percentage: ");
            scanf("%f", &records[i].percentage);
            printf("Record updated successfully!\n");
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("Record with Roll Number %d not found.\n", update_roll_no);
    }
}

void deleteRecord(struct Student records[], int *count) {
    if (*count == 0) {
        printf("No records to delete.\n");
        return;
    }

    int delete_roll_no;
    printf("\n--- Delete Record ---\n");
    printf("Enter Roll Number of the record to delete: ");
    scanf("%d", &delete_roll_no);

    int found_index = -1;
    for (int i = 0; i < *count; i++) {
        if (records[i].roll_no == delete_roll_no) {
            found_index = i;
            break;
        }
    }

    if (found_index != -1) {
        for (int i = found_index; i < *count - 1; i++) {
            records[i] = records[i+1];
        }
        (*count)--;
        printf("Record deleted successfully!\n");
    } else {
        printf("Record with Roll Number %d not found.\n", delete_roll_no);
    }
}
