# **Sprint 2 Plan**

## **1. Sprint Goal**
- Initialize a React project and upload it to GitHub.
- Implement the frontend using Figma wireframe.
- Enable user login and authentication to secure and personalize the user experience.
- Research and utilize a weather API to fetch weather forecasts.
- Create and connect a database to store user data.
- Develop functions to recommend clothing to users based on weather data and user wardrobe.
- Conduct testing and bug-fixing.

---

## **2. Backlog Items**

| Task ID  | Summary                                   | Description | Acceptance Criteria | Story Points |
|----------|-------------------------------------------|-------------|----------------------|--------------|
| TASK-001 | Create initial home page                 | Develop the initial home page based on the Figma wireframe. | Home page remains the same as Figma wireframe. | 3 |
| TASK-002 | User Login and Authentication            | Create a user-friendly frontend for sign-up and login. Use external authentication. | Users can log in with valid credentials and register with required fields. | 3 |
| TASK-003 | Fetch Weather Data API                   | Integrate an API to fetch real-time weather data. | Weather data is fetched based on location and displayed successfully. | 5 |
| TASK-004 | User Weather and Clothing Data Storage   | Design a database schema to store user, weather, and clothing data. | Data is stored correctly and can be retrieved without issues. | 5 |
| TASK-005 | Recommend Clothing Based on Weather      | Build a rule-based recommendation engine. | Users receive appropriate clothing recommendations based on weather, gender, and age. | 8 |
| TASK-006 | Build Frontend UI                        | Develop UI to input weather details and view recommendations. | Users can enter location details, view weather data, and see recommendations. | 8 |
| TASK-007 | Upload Clothing Images                   | Implement functionality to upload and store clothing images in the system. | Users can upload images of clothes to create a wardrobe. | 5 |
| TASK-008 | Image Classification                     | Implement a CNN model to classify uploaded clothing images. | Images are correctly categorized into predefined categories. | 8 |
| TASK-009 | User Story & Test Case Verification      | Write test cases based on user stories and verify implementation. | Test cases are created and validated per acceptance criteria. | 3 |
| TASK-010 | Functional Testing & Bug Fixing          | Conduct testing for API, recommendation system, and UI. | All functionalities are tested, and major bugs are fixed. | 5 |

---

## **3. Team Assignments**

| Task ID  | Task Owner | Collaborators  | Due Date    | Description |
|----------|-----------|---------------|------------|-------------|
| TASK-001 | Cristian  | Parth (DB)    | Feb 13     | Develop the initial home screen based on the Figma wireframe. |
| TASK-002 | Cristian  | Parth (DB)    | Feb 14     | Build frontend for user sign-up and login with validation and backend connection. |
| TASK-003 | Parth     | Cristian (Test), Shloka (UI) | Feb 15 | Integrate API for real-time weather data. Ensure accuracy. |
| TASK-004 | Parth     | Riya (ML)     | Feb 17     | Set up a database for user, weather, and clothing data. |
| TASK-005 | Riya      | Parth (Data)  | Feb 20     | Develop a rule-based recommendation system based on weather. |
| TASK-006 | Shloka    | Cristian (UI) | Feb 22     | Create UI for weather input and clothing recommendations. |
| TASK-007 | Shloka    | Cristian (Test), Parth (UI) | Feb 23 | Implement clothing image upload functionality. |
| TASK-008 | Riya      | Cristian (Test) | Feb 24    | Build a CNN model to classify clothing images. |
| TASK-009 | Cristian  | All Members   | Feb 25     | Write test cases based on user stories and validate implementation. |
| TASK-010 | Cristian  | All Members   | Feb 26     | Conduct functional testing and resolve major bugs. |

---

## **4. Effort Distribution**

| Team Member | Tasks Assigned              | Story Points | Focus Area          |
|-------------|-----------------------------|--------------|---------------------|
| **Shloka**  | TASK-006, TASK-007          | 13           | Frontend Development |
| **Parth**   | TASK-003, TASK-004          | 10           | Backend Development  |
| **Riya**    | TASK-005, TASK-008          | 16           | Machine Learning    |
| **Cristian**| TASK-001, TASK-009, TASK-010 | 14           | Frontend & QA       |

---

## **Key Notes & Considerations**
- **Dependencies**:
  - **TASK-004 (Database Setup)** should be completed before TASK-005 (Recommendation System).
  - **TASK-007 (Upload Images)** must be done before TASK-008 (Image Classification).
- **Testing**:
  - Ensure **security testing** for authentication.
  - Conduct **performance testing** for API response time and recommendation speed.
- **Sprint Success Criteria**:
  - Functional weather-based clothing recommendations.
  - Working user authentication.
  - A fully functional UI for input and recommendations.
  - Successfully stored and classified clothing images.

---

🚀 **Sprint 2 Goal**
- Deliver a functional, data-driven weather-based clothing recommendation system with authentication and a working UI.
