# Application Design & Architecture

This section outlines the design of the JavaFX frontend application.

## GUI Layout Mockups
- **Login Screen**: Username/password fields, Sign in button
![image](https://github.com/user-attachments/assets/af02b2b0-d6c3-42e4-8637-734b55c2eb83)

- **Admin Dashboard**: In the admin dashboard we have the respective tabs as customers, vehicles, appointments, inventory, invoices, employees and Log Out.
![image](https://github.com/user-attachments/assets/3af381c9-df12-44b2-9e3a-ee0e0e36fe99)
![image](https://github.com/user-attachments/assets/243fa4c0-2f41-40ad-ba34-b28e81360641)
![image](https://github.com/user-attachments/assets/af5361f4-86de-4173-b622-e5e0d2c0d123)
![image](https://github.com/user-attachments/assets/d087f97a-7e01-4c5c-a32e-ad6c91b93df7)
![image](https://github.com/user-attachments/assets/3325c6c9-6869-4bf3-ad7e-7a045b5c0b35)
![image](https://github.com/user-attachments/assets/10e75a4f-1f3d-450d-a76c-4fc006eab78a)
![image](https://github.com/user-attachments/assets/cdfca96d-e42b-41c8-b1d6-c60989d60652)
![image](https://github.com/user-attachments/assets/3abc6665-7b1b-4a3c-8d49-dadb88dbd663)
![image](https://github.com/user-attachments/assets/eff5e4f3-03e2-41ba-ae74-a86fd1c09c36)



-- **Sales Rep Dashboard**: In the sales representative dashboard we have there is the customers, vehicles, appointments, invoices and Log Out 
![image](https://github.com/user-attachments/assets/f54659a4-8acb-4f38-90f2-507c6e5a355b)

-- **Mechanic Dashboard**: In the mechanic dashboard there is the presence of the appointments, inventory and Log Out.
![image](https://github.com/user-attachments/assets/b1923be7-6383-4f17-a3ab-18b5d8174ed9)
- **Reports**: Invoice summaries

## Component Interaction Diagram
- **GUI Elements**: Buttons, TextFields, Tables
- **Controllers**: Handle user input and update views
- **Services**: Business logic and database calls


## GUI Components


- **Customer Module**: Form fields for name, contact, vehicle details
- **Appointment Module**: Date picker, service selection dropdown
- **Invoice Module**: TableView for items, total cost display

## Module Layouts
- **Customer**: GridPane with labeled fields
- **Appointment**: BorderPane with form and confirmation section
- **Service**: ListView of available services
- **Invoice**: VBox with itemized list and summary

## Navigation Flow
- Login → Dashboard
- Dashboard → Customer Registration
![image](https://github.com/user-attachments/assets/89babf7b-7532-49e8-8d1d-fef5dd53d2a6)

## Design Refinement
- Adjusted layouts based on instructor feedback (e.g., larger buttons, clearer labels)
- Improved usability after testing (e.g., added tooltips, error messages)