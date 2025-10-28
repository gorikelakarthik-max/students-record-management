#include <stdio.h> 
#include <string.h> 
#define MAX 100 
struct Student { 
 int id; 
 char name[50]; 
 float marks; 
}; 
struct Student records[MAX]; 
int count = 0; 
void addStudent() { 
 if (count >= MAX) { 
 printf("Database is full!\n"); 
 return; 
 } 
 printf("Enter ID: "); 
 scanf("%d", &records[count].id); 
 printf("Enter Name: "); 
 scanf("%s", records[count].name); 
 printf("Enter Marks: "); 
 scanf("%f", &records[count].marks); 
 count++; 
 printf("Student added successfully.\n");
} 
void viewAll() { 
 if (count == 0) { 
 printf("No records to display.\n"); 
 return; 
 } 
 for (int i = 0; i < count; i++) { 
 printf("ID: %d | Name: %s | Marks: %.2f\n", records[i].id, records[i].name, 
records[i].marks); 
 } 
} 
void updateStudent() { 
 int id, found = 0; 
 printf("Enter ID of student to update: "); 
 scanf("%d", &id); 
 for (int i = 0; i < count; i++) { 
 if (records[i].id == id) { 
 printf("Enter new Name: "); 
 scanf("%s", records[i].name); 
 printf("Enter new Marks: "); 
 scanf("%f", &records[i].marks); 
 printf("Record updated successfully.\n");
found = 1; 
 break; 
 } 
 }
if (!found) 
 printf("Student with ID %d not found.\n", id); 
} 
void deleteStudent() { 
 int id, found = 0; 
 printf("Enter ID of student to delete: "); 
 scanf("%d", &id); 
 for (int i = 0; i < count; i++) { 
 if (records[i].id == id) { 
 for (int j = i; j < count - 1; j++) { 
 records[j] = records[j + 1]; 
 } 
 count--; 
 printf("Record deleted successfully.\n"); 
 found = 1; 
 break; 
 } 
 } 
 if (!found) 
 printf("Student with ID %d not found.\n", id);
} 
int main() { 
 int choice; 
 while (1) {
printf("\n1. Add Student\n2. View All\n3. Update Student\n4. Delete Student\n5. 
Exit\nEnter choice: "); 
 scanf("%d", &choice); 
 switch (choice) { 
 case 1: addStudent(); break; 
 case 2: viewAll(); break; 
 case 3: updateStudent(); break; 
 case 4: deleteStudent(); break; 
 case 5: return 0; 
 default: printf("Invalid choice!\n");
}
}
}
