# Normalization

## Assigns

- Unnormalized Form: **P_ID(PK)**, P_name, P_duration, P_type, **D_ID(PK)**, D_name, D_head
- **1NF**: **P_ID(PK)**, P_name, P_duration, P_type, **D_ID(PK)**, D_name, D_head
- **2NF**:
  1. **P_ID(PK)**, P_name, P_duration, P_type
  2. **D_ID(PK)**, D_name, D_head
  3. **P_ID(PK)**, _D_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **P_ID(PK)**, P_name, P_duration, P_type
  2. **D_ID(PK)**, D_name, D_head
  3. **P_ID(PK)**, _D_ID(FK)_

## Conducts

- Unnormalized Form: **D_ID(PK)**, D_name, D_head, **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
- **1NF**: **D_ID(PK)**, D_name, D_head, **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
- **2NF**:
  1. **D_ID(PK)**, D*name, D_head, _E_ID(FK)_
  2. **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
- **3NF**: Same as 2NF
- Tables:
  1. **D_ID(PK)**, D*name, D_head, _E_ID(FK)_
  2. **E_ID(PK)**, E_Date, E_type, E_roomno, Mark

## Sits

```mermaid
---
title: Sits
---
erDiagram
    STUDENT }|--|{ EXAM : sits
    STUDENT {
        number S_ID PK
        string S_name
        string S_mail
        string S_contact
        string EnrollYear
    }
    EXAM {
        int  E_ID PK
        string E_Date
        string E_type
        string E_roomno
        number Mark
    }
```

- Unnormalized Form: **S_ID(PK)**, S_name, S_mail, S_contact, EnrollYear, **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
- **1NF**: **S_ID(PK)**, S_name, S_mail, S_contact, EnrollYear, **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
- **2NF**:
  1. **S_ID(PK)**, S_name, S_mail, S_contact, EnrollYear
  2. **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
  3. **S_ID(PK)**, _E_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **S_ID(PK)**, S_name, S_mail, S_contact, EnrollYear
  2. **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
  3. **S_ID(PK)**, _E_ID(FK)_

## Teaches

- Unnormalized Form: **F_ID(PK)**, F_name, F_contact, F_mail, **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
- **1NF**: **F_ID(PK)**, F_name, F_contact, F_mail, **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
- **2NF**:
  1. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _F_ID(FK)_
  2. **F_ID(PK)**, F_name, F_contact, F_mail
- **3NF**: Same as 2NF
- Tables:
  1. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _F_ID(FK)_
  2. **F_ID(PK)**, F_name, F_contact, F_mail

## Attends

- Unnormalized Form: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **Cl_roomno(PK)**, Cl_time, Cl_name
- **1NF**: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **Cl_roomno(PK)**, Cl_time, Cl_name
- **2NF**:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **Cl_roomno(PK)**, Cl_time, Cl_name
  3. **S_ID(PK)**, _Cl_roomno(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **Cl_roomno(PK)**, Cl_time, Cl_name
  3. **S_ID(PK)**, _Cl_roomno(FK)_

## Enrolls

- Unnormalized Form: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **P_ID(PK)**, P_name, P_duration, P_type
- **1NF**: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **P_ID(PK)**, P_name, P_duration, P_type
- **2NF**:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **P_ID(PK)**, P_name, P_duration
  3. **S_ID(PK)**, _P_ID(FK)_
- Tables:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **P_ID(PK)**, P_name, P_duration
  3. **S_ID(PK)**, _P_ID(FK)_

## Takes

- Unnormalized Form: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **C_ID(PK)**, C_name, C_duration, C_credit
- **1NF**: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **C_ID(PK)**, C_name, C_duration, C_credit
- **2NF**:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **C_ID(PK)**, C_name, C_duration, C_credit
  3. **S_ID(PK)**, _C_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  2. **C_ID(PK)**, C_name, C_duration, C_credit
  3. **S_ID(PK)**, _C_ID(FK)_

## Chooses

- Unnormalized Form: **F_ID(PK)**, F_name, F_contact, F_mail, **C_ID(PK)**, C_name, C_duration, C_credit
- **1NF**: **F_ID(PK)**, F_name, F_contact, F_mail, **C_ID(PK)**, C_name, C_duration, C_credit
- **2NF**:
  1. **F_ID(PK)**, F_name, F_contact, F_mail
  2. **C_ID(PK)**, C_name, C_duration, C_credit
  3. **F_ID(PK)**, _C_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **F_ID(PK)**, F_name, F_contact, F_mail
  2. **C_ID(PK)**, C_name, C_duration, C_credit
  3. **F_ID(PK)**, _C_ID(FK)_

## Has

- Unnormalized Form: **C_ID(PK)**, C_name, C_duration, C_credit, **E_ID(PK)**, E_date, E_type, E_roomno, Mark
- **1NF**: **C_ID(PK)**, C_name, C_duration, C_credit, **E_ID(PK)**, E_date, E_type, E_roomno, Mark
- **2NF**:
  1. **C_ID(PK)**, C_name, C_duration, C_credit
  2. **E_ID(PK)**, E*date, E_type, E_roomno, Mark, _C_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **C_ID(PK)**, C_name, C_duration, C_credit
  2. **E_ID(PK)**, E*date, E_type, E_roomno, Mark, _C_ID(FK)_

## Offers

- Unnormalized Form: **D_ID(PK)**, D*name, D_head, **F_ID(PK)**, F_name, F_contact, F_mail, _C_ID(FK)_, C_name, C_duration, C_credit
- **1NF**: **D_ID(PK)**, D*name, D_head, **F_ID(PK)**, F_name, F_contact, F_mail, _C_ID(FK)_, C_name, C_duration, C_credit
- **2NF**:
  1. **D_ID(PK)**, D_name, D_head
  2. **F_ID(PK)**, F*name, F_contact, F_mail, _C_ID(FK)_, C*name, C_duration, C_credit, _D_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **D_ID(PK)**, D_name, D_head
  2. **F_ID(PK)**, F*name, F_contact, F_mail, _C_ID(FK)_, C*name, C_duration, C_credit, _D_ID(FK)_

## Observes

- Unnormalized Form: **D_ID(PK)**, D_name, D_head, **A_mail(PK)**, A_name, A_role, A_contact
- **1NF**: **D_ID(PK)**, D_name, D_head, **A_mail(PK)**, A_name, A_role, A_contact
- **2NF**:
  1. **D_ID(PK)**, D*name, D_head, _A_mail(FK)_
  2. **A_mail(PK)**, A_name, A_role, A_contact
- **3NF**: Same as 2NF
- Tables:
  1. **D_ID(PK)**, D*name, D_head, _A_mail(FK)_
  2. **A_mail(PK)**, A_name, A_role, A_contact

## Gets

- Unnormalized Form: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **G_ID(PK)**, CGPA, Semester, Sem_year
- **1NF**: **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear, **G_ID(PK)**, CGPA, Semester, Sem_year
- **2NF**:
  1. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _G_ID(FK)_
  2. **G_ID(PK)**, CGPA, Semester, Sem_year
- **3NF**: Same as 2NF
- Tables:
  1. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _G_ID(FK)_
  2. **G_ID(PK)**, CGPA, Semester, Sem_year

## Submits

- Unnormalized Form: **F_ID(PK)**, F_name, F_contact, F_mail, **G_ID(PK)**, CGPA, Semester, Sem_year
- **1NF**: **F_ID(PK)**, F_name, F_contact, F_mail, **G_ID(PK)**, CGPA, Semester, Sem_year
- **2NF**:
  1. **F_ID(PK)**, F_name, F_contact, F_mail
  2. **G_ID(PK)**, CGPA, Semester, Sem*year, _F_ID(FK)_
- **3NF**: Same as 2NF
- Tables:
  1. **F_ID(PK)**, F_name, F_contact, F_mail
  2. **G_ID(PK)**, CGPA, Semester, Sem*year, _F_ID(FK)_

# Finalization

  1. **P_ID(PK)**, P_name, P_duration, P_type
  2. **D_ID(PK)**, D_name, D_head
  3. **P_ID(PK)**, _D_ID(FK)_
  4. **D_ID(PK)**, D*name, D_head, _E_ID(FK)_
  5. **E_ID(PK)**, E_Date, E_type, E_roomno, Mark
  6. **S_ID(PK)**, S_name, S_mail, S_contact, EnrollYear
  - ~~**E_ID(PK)**, E_Date, E_type, E_roomno, Mark~~
  7. **S_ID(PK)**, _E_ID(FK)_
  8. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _F_ID(FK)_
  9. **F_ID(PK)**, F_name, F_contact, F_mail
  10. **S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear
  11. **Cl_roomno(PK)**, Cl_time, Cl_name
  12. **S_ID(PK)**, _Cl_roomno(FK)_
  - ~~**S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear~~
  13. **P_ID(PK)**, P_name, P_duration
  14. **S_ID(PK)**, _P_ID(FK)_
  - ~~**S_ID(PK)**, S_name, S_contact, S_mail, EnrollYear~~
  15. **C_ID(PK)**, C_name, C_duration, C_credit
  16. **S_ID(PK)**, _C_ID(FK)_
  - ~~**F_ID(PK)**, F_name, F_contact, F_mail~~
  - ~~**C_ID(PK)**, C_name, C_duration, C_credit~~
  17. **F_ID(PK)**, _C_ID(FK)_
  - ~~**C_ID(PK)**, C_name, C_duration, C_credit~~
  18. **E_ID(PK)**, E*date, E_type, E_roomno, Mark, _C_ID(FK)_
  - ~~**D_ID(PK)**, D_name, D_head~~
  19. **F_ID(PK)**, F*name, F_contact, F_mail, _C_ID(FK)_, C*name, C_duration, C_credit, _D_ID(FK)_
  20. **D_ID(PK)**, D*name, D_head, _A_mail(FK)_
  21. **A_mail(PK)**, A_name, A_role, A_contact
  22. **S_ID(PK)**, S*name, S_contact, S_mail, EnrollYear, _G_ID(FK)_
  23. **G_ID(PK)**, CGPA, Semester, Sem_year
  - ~~**F_ID(PK)**, F_name, F_contact, F_mail~~
  24. **G_ID(PK)**, CGPA, Semester, Sem*year, _F_ID(FK)_