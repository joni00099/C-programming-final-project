# 🎓 Student Grade Management System

> A simple, menu-driven C program for registering students, calculating averages, and looking up grades.

![Language](https://img.shields.io/badge/language-C-blue) ![Type](https://img.shields.io/badge/project-Individual-green) ![Course](https://img.shields.io/badge/course-Computer%20Programming-orange)

---

## 📌 Purpose
Teachers often track grades by hand, which is slow and error-prone. This program lets you **store student scores, compute averages and grades automatically, and search records instantly**.

## 👤 Project Type
**Individual project**

| Name | Student ID |
|------|-----------|
| Jonibek Dilshodov | 202605099 |

## ✨ Main Features
| # | Feature | Description |
|---|---------|-------------|
| 1 | ➕ Register student | Enter name and scores for 3 subjects |
| 2 | 📋 View all students | Table with scores, average, and letter grade |
| 3 | 🔍 Search student | Find a record by name or ID |
| 4 | 📊 Statistics | Class average, highest and lowest score |
| 5 | 🗑️ Delete student | Remove a record |
| 0 | 🚪 Exit | Close the program |

## 🧠 C Concepts Used
- Variables, data types, operators
- `printf()` / `scanf()`
- `if / else` and `switch` (menu and grade logic)
- `for` / `while` / `do-while` loops
- Arrays and strings
- User-defined functions (`addStudent()`, `showAll()`, `searchStudent()`, `calcAverage()`, `getGrade()`)
- *(Optional)* `struct`, file input/output

## ▶️ How to Run
```bash
gcc src/main.c -o grade_manager
./grade_manager
```
Or open `src/main.c` in Visual Studio and press **Ctrl + F5**.

## 💻 Source Code (`src/main.c`)
```c
#include <stdio.h>
#include <string.h>

#define MAX_STUDENTS 50
#define SUBJECTS 3
#define NAME_LEN 30

char names[MAX_STUDENTS][NAME_LEN];
int ids[MAX_STUDENTS];
int scores[MAX_STUDENTS][SUBJECTS];
int count = 0;

const char *subjectNames[SUBJECTS] = {"Math", "English", "Programming"};

void clearInput(void) {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}

int readInt(const char *prompt, int min, int max) {
    int value;
    while (1) {
        printf("%s", prompt);
        if (scanf("%d", &value) == 1 && value >= min && value <= max) {
            clearInput();
            return value;
        }
        clearInput();
        printf("  Invalid input! Enter a number from %d to %d.\n", min, max);
    }
}

double calcAverage(int index) {
    int sum = 0, i;
    for (i = 0; i < SUBJECTS; i++) sum += scores[index][i];
    return (double)sum / SUBJECTS;
}

char getGrade(double avg) {
    if (avg >= 90) return 'A';
    else if (avg >= 80) return 'B';
    else if (avg >= 70) return 'C';
    else if (avg >= 60) return 'D';
    return 'F';
}

int findById(int id) {
    int i;
    for (i = 0; i < count; i++)
        if (ids[i] == id) return i;
    return -1;
}

void printRow(int i) {
    double avg = calcAverage(i);
    printf("%-10d %-20s %5d %5d %5d %7.1f   %c\n",
           ids[i], names[i], scores[i][0], scores[i][1], scores[i][2], avg, getGrade(avg));
}

void printHeader(void) {
    printf("\n%-10s %-20s %5s %5s %5s %7s   %s\n", "ID", "Name", "Math", "Eng", "Prog", "Avg", "Grade");
    printf("------------------------------------------------------------\n");
}

void addStudent(void) {
    int id, i;
    if (count >= MAX_STUDENTS) {
        printf("Student list is full!\n");
        return;
    }
    id = readInt("Student ID (1-999999999): ", 1, 999999999);
    if (findById(id) != -1) {
        printf("This ID already exists!\n");
        return;
    }
    printf("Name: ");
    fgets(names[count], NAME_LEN, stdin);
    names[count][strcspn(names[count], "\n")] = '\0';
    if (strlen(names[count]) == 0) {
        printf("Name cannot be empty!\n");
        return;
    }
    ids[count] = id;
    for (i = 0; i < SUBJECTS; i++) {
        char prompt[50];
        sprintf(prompt, "%s score (0-100): ", subjectNames[i]);
        scores[count][i] = readInt(prompt, 0, 100);
    }
    count++;
    printf("Student registered successfully!\n");
}

void showAll(void) {
    int i;
    if (count == 0) {
        printf("No students yet.\n");
        return;
    }
    printHeader();
    for (i = 0; i < count; i++) printRow(i);
}

void searchStudent(void) {
    int choice, i, found = 0;
    char key[NAME_LEN];
    if (count == 0) {
        printf("No students yet.\n");
        return;
    }
    choice = readInt("Search by 1) ID  2) Name : ", 1, 2);
    if (choice == 1) {
        int id = readInt("Enter ID: ", 1, 999999999);
        i = findById(id);
        if (i == -1) printf("Student not found.\n");
        else { printHeader(); printRow(i); }
    } else {
        printf("Enter name: ");
        fgets(key, NAME_LEN, stdin);
        key[strcspn(key, "\n")] = '\0';
        for (i = 0; i < count; i++) {
            if (strstr(names[i], key) != NULL) {
                if (!found) printHeader();
                printRow(i);
                found = 1;
            }
        }
        if (!found) printf("Student not found.\n");
    }
}

void showStatistics(void) {
    int i, best = 0, worst = 0;
    double total = 0;
    if (count == 0) {
        printf("No students yet.\n");
        return;
    }
    for (i = 0; i < count; i++) {
        double avg = calcAverage(i);
        total += avg;
        if (avg > calcAverage(best)) best = i;
        if (avg < calcAverage(worst)) worst = i;
    }
    printf("\n--- Class Statistics ---\n");
    printf("Students     : %d\n", count);
    printf("Class average: %.1f\n", total / count);
    printf("Highest      : %s (%.1f)\n", names[best], calcAverage(best));
    printf("Lowest       : %s (%.1f)\n", names[worst], calcAverage(worst));
}

void deleteStudent(void) {
    int id, i, j;
    if (count == 0) {
        printf("No students yet.\n");
        return;
    }
    id = readInt("Enter ID to delete: ", 1, 999999999);
    i = findById(id);
    if (i == -1) {
        printf("Student not found.\n");
        return;
    }
    for (j = i; j < count - 1; j++) {
        strcpy(names[j], names[j + 1]);
        ids[j] = ids[j + 1];
        memcpy(scores[j], scores[j + 1], sizeof(scores[j]));
    }
    count--;
    printf("Student deleted.\n");
}

int main(void) {
    int choice;
    do {
        printf("\n=====================================\n");
        printf("   STUDENT GRADE MANAGEMENT SYSTEM\n");
        printf("=====================================\n");
        printf(" 1. Register student\n");
        printf(" 2. View all students\n");
        printf(" 3. Search student\n");
        printf(" 4. Statistics\n");
        printf(" 5. Delete student\n");
        printf(" 0. Exit\n");
        choice = readInt("Choose: ", 0, 5);
        switch (choice) {
            case 1: addStudent(); break;
            case 2: showAll(); break;
            case 3: searchStudent(); break;
            case 4: showStatistics(); break;
            case 5: deleteStudent(); break;
            case 0: printf("Goodbye!\n"); break;
        }
    } while (choice != 0);
    return 0;
}
```

## 🖥️ Screenshots
| Main menu | Student list |
|-----------|--------------|
| ![screen1](screenshots/screen1.png) | ![screen2](screenshots/screen2.png) |

## 🤖 AI Usage
- **ChatGPT / Claude** — menu design, debugging, and README writing.
- All AI-generated code was compiled, tested, and understood by me.

## 🧩 Challenges & Solutions
| Challenge | Solution |
|-----------|----------|
| Invalid input (letters instead of numbers) | Checked the return value of `scanf()` and asked again |
| Scores outside 0–100 | Added range validation in a loop |
| Handling many students | Used arrays with a student counter |

## 💭 Reflections
Through this project I learned how to split a program into functions, validate user input, and process data with arrays. The hardest part was handling wrong input safely with `scanf()`. Next, I would like to add saving and loading records using file input/output.

---
⭐ Made for the *2026 Fall Computer Programming* final project.
