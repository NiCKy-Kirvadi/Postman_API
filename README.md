# 📚 Postman API Fundamentals - Student Expert Project


This repository contains the Postman Collection created as part of the **Postman API Fundamentals Student Expert** certification. 

In this project, I acted as a "Digital Librarian," interacting with the **Postman Library API** to manage book entries, handle authentication, and automate workflows using test scripts.

## 🚀 Project Overview

The goal of this project was to demonstrate proficiency in API testing and backend communication. It covers the full API lifecycle, from making simple requests to complex chaining of data.

### 🛠️ Tools & Technologies
- **Postman:** For API development and testing.
- **JavaScript:** Used for writing test scripts and visualizers.
- **JSON:** Data format for request bodies and responses.
- **Postman Library API v2:** The backend service used for testing.

## 🧪 Key Features Implemented

This collection demonstrates the following skills:

1.  **CRUD Operations:**
    * **GET:** Retrieving books by genre and specific IDs.
    * **POST:** Adding new books to the database.
    * **PATCH:** Updating "checked out" status of books.
    * **DELETE:** Removing books from the system.

2.  **Advanced Request Handling:**
    * **Query Parameters:** Filtering search results (e.g., `?genre=fiction`).
    * **Path Parameters:** Dynamically targeting resources (e.g., `/books/:id`).
    * **Authentication:** Using API Keys in headers to authorize requests.

3.  **Automation & Scripting:**
    * **Variables:** Using Collection Variables (`baseUrl`, `id`) to avoid hardcoding.
    * **Chaining Requests:** Automatically extracting an ID from a response and saving it to a variable for the next request.
    * **Test Scripts:** Writing JavaScript (`pm.test`) to verify status codes (200, 201, 204) and response data.

## 📂 How to Run This Project

You can import this collection into your own Postman workspace to see the requests in action.

1.  **Download the JSON File:**
    * Click on the `.json` file in this repository (e.g., `Postman_Fundamentals_Collection.json`).
    * Download the raw file to your computer.

2.  **Import into Postman:**
    * Open Postman.
    * Click the **Import** button in the top left.
    * Drag and drop the file you just downloaded.

3.  **Run the Collection:**
    * Open the collection folder.
    * Click **Run** (or the "Play" icon) to open the Collection Runner.
    * Click **Run Postman API Fundamentals** to execute the tests.

## 🏆 Certification

[Print Certificate - Parchment Digital Badges.pdf](https://github.com/user-attachments/files/24997033/Print.Certificate.-.Parchment.Digital.Badges.pdf)

This project was the final assessment for the **Postman Student Expert** badge.
* **Verification:** The collection was validated against Postman's official test suite to ensure all endpoints and scripts functioned correctly.

---

*Created by Nikitha as part of the Postman Student Expert Program.*
