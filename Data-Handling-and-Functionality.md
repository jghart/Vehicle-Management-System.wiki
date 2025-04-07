# Data Handling & Functionality

This section describes data validation, implemented modules, and core operations.

## Data Validation Rules
- **Username**: String, 6-20 characters, alphanumeric
- **Customer Name**: String, max 50 characters
- **Appointment Date**: Date, must be future date
- **Payment Amount**: Double, positive value

## Implemented Functionality Modules
- **User Login/Logout**: Authentication with username/password
- **Customer and Vehicle Registration**: Form submission to database
- **Appointment Booking and Payment**: Schedule and pay for services
- **Invoice Generation**: Create and display invoices

## Data Loading with Hibernate
- Data fetched from Oracle database via Hibernate ORM
- Displayed in JavaFX TableViews and TextFields
- Example: Customer list loaded into Dashboard TableView

## Core Operations
*(Pseudocode example for Appointment Booking)*
```plaintext
IF (validateInputs(date, service)) THEN
    appointment = new Appointment(date, service, customer)
    dao.save(appointment)
    updateGUI(appointment)
ELSE
    showError("Invalid input")
ENDIF