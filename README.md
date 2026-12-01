# QuickChat Console Application — PROG5121 PoE

## 🚀 About the Project
This project is a Java-based console application developed in **Programming 1A (PROG5121)** Portfolio of Evidence (PoE). **QuickChat** is a secure, feature-filled Java messaging platform built to strict academic and professional software engineering standards, incorporating user authentication, string validation, message composition, JSON file serialization, array-based management, and automated reporting. 

The project emphasizes clean code principles, test-driven development via **JUnit**, and a fully automated continuous integration (CI) pipeline using **GitHub Actions**.

---

## 🛠️ Tech Stack & Tools
* **Language:** Java
* **IDE / Build Tool:** Apache NetBeans (Maven)
* **Testing Framework:** JUnit
* **Version Control & CI/CD:** Git, GitHub, and GitHub Actions (Automated CI workflows)
* **Data Persistence:** Local JSON file storage and retrieval

---

## 📋 Features & Implementation Breakdown

### Part 1: Registration and Login Feature
* **Username Validation:** Enforces that usernames contain an underscore (`_`) and are no more than 5 characters long.
* **Password Complexity Rules:** Requires passwords to be at least 8 characters long and contain at least one uppercase letter, one number, and one special character.
* **Cell Phone Validation:** Utilizes regular expressions (Regex) to validate South African cell phone numbers, including the international country code (`+27`).
* **Authentication Logic:** Verifies user login credentials against registered data and returns appropriate confirmation or error messaging.

### Part 2: Sending Messages & File Storage
* **Secure Access Control:** Restricts message dispatching features until the user has successfully logged in.
* **Interactive Numeric Menu:** Provides a console menu loop allowing users to send messages, view recently sent messages (placeholder/development state), or exit the program.
* **Message Composition & Processing:**
  * Auto-generates a unique 10-digit tracking Message ID.
  * Auto-increments sent message counters.
  * Validates message length limits (maximum 250 characters).
  * Generates uppercase dynamic **Message Hashes** (e.g., `00:0:HITHANKS`) based on ID segments, sequence numbers, and boundary words.
* **Action Options & Persistence:** Allows users to *Send*, *Disregard/Delete*, or *Store* messages, automatically saving message payloads into a JSON format.

### Part 3: Data Management & Reporting
* **Dynamic Parallel Arrays:** Populates parallel arrays for sent, disregarded, and stored messages, message hashes, and IDs without hardcoding.
* **Advanced Operations & Analytics:**
  * Display sender and recipient details for all stored messages.
  * Identify and display the longest stored message.
  * Search for specific Message IDs to retrieve corresponding recipient and message payloads.
  * Filter and display all messages associated with a particular recipient.
  * Delete specific messages using their unique Message Hash.
  * Generate a comprehensive text-based report listing all message details.

---

## 🧪 Testing & Automated CI/CD Pipeline
* **JUnit Unit Testing:** Comprehensive unit tests covering boundary conditions, success/failure paths, and array operations using assertions (`assertEquals`, `assertTrue`, `assertFalse`).
* **GitHub Actions Automation:** Configured with a workflow (`TestJava.yml`) that automatically executes the entire JUnit test suite on every push and commit, ensuring continuous code quality and integration.

---

[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/lyCHyKcU)
