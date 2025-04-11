
---

# Database Interaction & Testing

This section covers database integration and testing strategies.

## Hibernate Entity Mappings
- **Entities**: User, Customer, Vehicle, Appointment, Invoice
- **DAO Layer**: CRUD operations via Hibernate sessions
- **Example Mapping**: Customer (id, name, contact) → Oracle "customers" table
![image](https://github.com/user-attachments/assets/29bd1b10-c8f1-4133-8fec-ef822b975da3)


## Java Class to Table Mapping
- `Customer.java` → `customers` table
![image](https://github.com/user-attachments/assets/03526f03-f6c5-4f27-bc2a-6be6b298ab24)

- `Appointment.java` → `appointments` table
![image](https://github.com/user-attachments/assets/e45e5576-9b56-431b-b564-a9068a92ffdf)

- `Invoice.java` → `invoices` table
![image](https://github.com/user-attachments/assets/05ecd404-ed91-42c4-883d-2aaad50e219f)


## Testing Plan
- **CRUD Operations**:
  - Insert: Add new customer
  - Update: Modify users
  - Delete: Remove a customer
  - Read: Display vehicle list
- **Evidence**: Screenshots of successful operations

-Updating the users using stored procedure
![image](https://github.com/user-attachments/assets/e0a36f7a-f1bb-44ab-b214-bd96ac529f98)

-Reading of vehicles
![image](https://github.com/user-attachments/assets/84133689-ae15-45b3-b296-eb6db0e55ce9)

-Insertion of customers using stored procedure
![image](https://github.com/user-attachments/assets/871b65ec-cd45-4903-af82-d152f020b7db)

-Deletion of customers using stored procedure
![image](https://github.com/user-attachments/assets/6f15e277-03e6-412a-99f2-a63a29691aa3)


## System Integration
- Frontend sends requests via Hibernate to Oracle database
- Backend responses populate GUI components