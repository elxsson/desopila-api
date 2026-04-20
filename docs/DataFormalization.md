# Data Formalization Document

## 5. Data Formalization

### 5.1 Entities and Attributes

#### User

| Attribute    | Type         | Constraints              | Description                          |
|-------------|-------------|--------------------------|--------------------------------------|
| id          | UUID / Int  | PK, NOT NULL             | Unique user identifier               |
| name        | String(100) | NOT NULL                 | User's full name                     |
| email       | String(255) | NOT NULL, UNIQUE         | Login email (must be unique)         |
| password_hash | String    | NOT NULL                 | Bcrypt password hash                 |
| role        | Enum        | NOT NULL                 | STUDENT \| ASSISTANT \| PROFESSOR    |
| created_at  | DateTime    | NOT NULL, default=now    | Creation timestamp                   |
| is_active   | Boolean     | NOT NULL, default=true   | Indicates if account is active       |

---

#### Booking

| Attribute        | Type         | Constraints                         | Description                                      |
|-----------------|-------------|-------------------------------------|--------------------------------------------------|
| id              | UUID / Int  | PK, NOT NULL                        | Unique booking identifier                        |
| user_id         | UUID / Int  | FK → User, NOT NULL                 | User who created the booking                     |
| booking_date    | Date        | NOT NULL                            | Booking date (within 7-day window)               |
| start_time      | Time        | NOT NULL                            | Start time within a shift                        |
| end_time        | Time        | NOT NULL, end_time > start_time     | End time within the same shift                   |
| status          | Enum        | NOT NULL, default=ACTIVE            | ACTIVE \| CANCELED                               |
| created_at      | DateTime    | NOT NULL, default=now               | Creation timestamp                               |
| canceled_at     | DateTime    | NULLABLE                            | Cancellation timestamp (if applicable)           |
| canceled_by     | UUID / Int  | FK → User, NULLABLE                 | User who performed the cancellation              |

---

#### Instrument

| Attribute     | Type         | Constraints                  | Description                          |
|--------------|-------------|------------------------------|--------------------------------------|
| id           | UUID / Int  | PK, NOT NULL                 | Unique instrument identifier         |
| name         | String(100) | NOT NULL                     | Instrument name (e.g., Guitar)       |
| description  | Text        | NULLABLE                     | Additional description               |
| status       | Enum        | NOT NULL, default=AVAILABLE  | AVAILABLE \| UNAVAILABLE             |
| created_at   | DateTime    | NOT NULL, default=now        | Creation timestamp                   |
| updated_at   | DateTime    | NOT NULL                     | Last update timestamp                |

---

### 5.2 Relationships

| Source Entity | Cardinality | Target Entity      | Description                                             |
|--------------|------------|--------------------|---------------------------------------------------------|
| User         | 1 : N      | Booking            | A user can have multiple bookings                       |
| Booking      | N : 1      | User (canceled_by) | A booking can be canceled by any authorized user        |
| Instrument   | —          | (independent)      | Instruments have no direct relation with bookings       |