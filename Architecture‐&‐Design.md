# Architecture

## System Overview
The **"LevelUp"** system consists of three main components: Admin Interface, Instructor Interface, and Student Interface, all connected to a centralized Cloud NoSQL Database.

* **The Admin:** Manages the educational hierarchy, staff accounts, and the central curriculum using a rich-text editor.
* **The Instructors:** Manage their respective groups, add students (generating custom sequential IDs), track activity, and evaluate assignments.
* **The Students:** Access their specific level's materials, receive notifications, and submit plain-text answers.

The database (Firebase) serves as the central repository, ensuring real-time synchronization, secure authentication, and optimized data retrieval through embedded documents and advanced search tags.

---


<img width="871" height="1024" alt="WhatsApp Image 2026-04-26 at 3 18 47 PM" src="https://github.com/user-attachments/assets/3b754d8b-2ef5-44ff-8387-b277737a3c40" />



## Presentation Layer
The Presentation Layer is built using **Flutter**, ensuring a responsive cross-platform experience. It manages all user interactions, displays specialized dashboards based on the user's role, captures inputs (like rich text or plain text), and shows real-time feedback and notifications.

### Key Components:
* **Admin Dashboard:** Interfaces for managing users (Staff sequential IDs 1-1000), structuring the curriculum, and viewing global audit logs.
* **Instructor Dashboard:** Interfaces for group management, generating student credentials (IDs 1001+, PINs), local searching within groups, and a split-screen view for assignment evaluation.
* **Student Dashboard:** Interfaces for consuming formatted learning materials (`Delta JSON` rendering), executing assignments, and viewing feedback.
* **Rich Text Editor (UI):** A specialized component handling complex text formatting and image insertions for Admins and Instructors.

---

## Logic Layer (Middleware)
The Logic Layer acts as the bridge between the Presentation and Data layers. It processes business rules, handles API calls to Firebase services, and ensures data is formatted correctly before storage or display.

### Key Components:
* **User Authentication System:** Integrates with Firebase Auth to securely manage Admin/Instructor logins (Email/Password) and custom local login logic for Students (Username/PIN).
* **Search Engine Logic:** Manages dual-search operations: "Cloud Search" using `searchTags` for curriculum, and "Local Search" using embedded arrays for fast student lookups.
* **Data Parsers (Delta JSON):** Converts rich-text inputs into structured JSON operations for lightweight database storage and reconstructs them upon retrieval.
* **Notification Manager:** Handles the pushing of alerts to students when new materials or assignments are published.

---

## Data Layer
The Data Layer stores and retrieves all system data securely. It uses a NoSQL document-based structure to ensure high scalability and fast read operations, alongside a dedicated storage bucket for media files.

### Key Components:
* **Cloud Firestore (NoSQL):** The core database containing strictly architected collections: 
  * `USERS` (Includes operational data and staff contact info like `phoneNumber` and `address`).
  * `GROUPS` (With embedded student data and a sequential `groupNumber`).
  * `CURRICULUM` (Structured using `Delta JSON` for rich content).
  * `ASSIGNMENTS` (Tracks exact creation time `createdAt` and deadlines).
  * `SUBMISSIONS` (Tracks exact submission timestamps `submittedAt`).
  * `AUDIT_LOGS` (System-wide action tracking).
* **Firebase Storage:** A dedicated bucket for storing media (e.g., images uploaded via the Rich Text Editor), keeping the main database lightweight by only storing image URLs.
* **Auto-Counters:** Hidden documents managing the sequential generation of IDs for Staff, Students, and Groups to prevent duplication.


<img width="1253" height="711" alt="WhatsApp Image 2026-04-26 at 3 30 14 PM" src="https://github.com/user-attachments/assets/c3b58188-563f-4cf1-8a79-b0e3e62a287b" />





