# 📚 LibroManager - Library Management System

**Author:** İsmail Mert Uysal  
**Role:** Software Engineering Intern  
**Location:** Antalya, Türkiye  
**Contact:** [imertt1903@gmail.com](mailto:imertt1903@gmail.com)

---

## 📖 Overview

**LibroManager** is a Java-based desktop application designed for efficient management of diverse reading materials. From traditional books and novels to technical journals and e-books, this system provides a unified interface to catalog, manage, and persist data.

This project serves as a comprehensive demonstration of **Object-Oriented Programming (OOP)** principles, featuring a modular architecture that is both scalable and easy to maintain.

### ✨ Key Features

* **Polymorphic Material Support:** Handles various types including `Book`, `Novel`, `Magazine`, `TechnicalJournal`, `Textbook`, `ComicBook`, and `EBook`.
* **Dynamic GUI:** A responsive **Java Swing** interface that adapts its input fields based on the selected material type (e.g., showing 'Illustrator' for comics vs 'Impact Factor' for journals).
* **Data Persistence:** Integrated file-based storage using `FileHandler` to save and retrieve data from `books.txt`.
* **Robust Class Hierarchy:** Utilizes abstract classes and inheritance to minimize code duplication.

---

## 🏗️ System Architecture (OOP Design)

The project is structured to showcase clean code and architectural planning. Below is the conceptual class hierarchy:

```text
[ReadingMaterial] (Abstract Foundation)
 ├── [Book] 
 │    ├── [Novel] (Genre based)
 │    ├── [ComicBook] (Illustrator based)
 │    ├── [EBook] (File format based)
 │    └── [Textbook] (Academic level based)
 ├── [Magazine] (Issue/Date based)
 └── [TechnicalJournal] (Impact Factor/Scope based)