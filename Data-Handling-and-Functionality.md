# Data Handling & Functionality

This section describes data validation, implemented modules, and core operations.

## Data Validation Rules
- **Username**: String, max 20 characters
- **Customer Name**: String, max 50 characters
- **Appointment Date**: Date, must be future date

## Implemented Functionality Modules
- **User Login/Logout**: Authentication with username/password
- **Customer and Vehicle Registration**: Form submission to database
- **Appointment Booking**: Schedule and pay for services
- **Invoice Generation**: Create and display invoices

## Data Loading with Hibernate
- Data fetched from Oracle database via Hibernate ORM
- Displayed in JavaFX TableViews and TextFields
- Example: Customer list loaded into Dashboard TableViews
