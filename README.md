# Student Counter Application

## Project Overview
The Student Counter Application is an Android-based application developed using Java and Firebase Cloud Firestore. It allows users to save student information, including student name and section, and automatically generates a unique sequential ID for each student.

The application also allows users to view all saved student records.

## Features
- Add student name and section.
- Automatically generate sequential student IDs (Student-01, Student-02, Student-03, etc.).
- Store student records in Firebase Cloud Firestore.
- Maintain the student counter even after restarting the application.
- View all saved student records.
- Display validation messages when required fields are empty.
- Show success and failure messages.

## Technologies Used
- **Programming Language:** Java
- **IDE:** Android Studio
- **Database:** Firebase Cloud Firestore
- **UI Design:** XML
- **Platform:** Android

## How It Works
1. Enter the student's name.
2. Enter the student's section.
3. Press the **Save Student** button.
4. The application generates the next sequential student ID.
5. Student information is saved in Firebase Cloud Firestore.
6. Press **View Students** to display all saved records.

## Student ID Example

| Student ID | Name | Section |
|---|---|---|
| Student-01 | Ali | BSSE-A |
| Student-02 | Ahmed | BSSE-B |
| Student-03 | Sara | BSSE-A |

## Installation and Setup
1. Clone or download this repository.
2. Open the project in Android Studio.
3. Create or select a Firebase project.
4. Register your Android application in Firebase using the correct package name.
5. Enable Cloud Firestore.
6. Add your own `google-services.json` file inside the `app` folder.
7. Sync Gradle and run the application.

## Important Note
The `google-services.json` configuration file is not included in this repository. Users must add their own Firebase configuration file.

## Author
Developed as part of the Mobile Application Development course assignment.

## License
This project is developed for educational purposes.
