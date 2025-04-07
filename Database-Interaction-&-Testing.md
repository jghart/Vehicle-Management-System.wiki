
---

### Page 5: Database Interaction & Testing
```markdown
# Database Interaction & Testing

This section covers database integration and testing strategies.

## Hibernate Entity Mappings
- **Entities**: User, Customer, Vehicle, Appointment, Invoice
- **DAO Layer**: CRUD operations via Hibernate sessions
- **Example Mapping**: Customer (id, name, contact) → Oracle "customers" table

## Java Class to Table Mapping
- `Customer.java` → `customers` table
- `Appointment.java` → `appointments` table
- `Invoice.java` → `invoices` table

## Testing Plan
- **CRUD Operations**:
  - Insert: Add new customer
  - Update: Modify appointment time
  - Delete: Remove canceled appointment
  - Read: Display customer list
- **Evidence**: Screenshots of successful operations
*(Insert screenshots or logs here)*

## System Integration
- Frontend sends requests via Hibernate to Oracle database
- Backend responses populate GUI components