## Exercise 1

(a) True, student removed
course has 6 credits
course has been dropped

(b) Course must have removeStudent(), getCredits()
UndergraduateStudent must have removeCredits()

(c) break

## Exercise 2

```mermaid
sequenceDiagram
    autonumber
    participant S as service: EnrollmentService
    participant E as enrollment: Enrollment
    participant P as printer: Printer
    S->>E: new Enrollment(student, course)
    E-->>S: True
    S->>P: printConfirmation(enrollment)
    S->>P

```

(a) 

(b) dashed line

## Exercise 3

```mermaid
sequenceDiagram
    participant S as service: EnrollmentService
    participant C as course: Course
    participant L as lab: LabSession
    opt S->>C: hasLab()
        C-->>S: True
        S->>L: reserveBench(student)
    end
```

## Exercise 4

```mermaid
sequenceDiagram
    actor User
    participant S as service: EnrollmentService
    participant C as course: Course
    participant W as waitlist: Waitlist
    User->>S:  enroll(student, course)
    alt S->>C: hasLab()
        C-->>S: True
        S->>L: reserveBench(student)
    end
```