# SAP Infotypes — Quick Reference

This document lists all key SAP HR Infotypes used across the Hire-to-Retire (H2R) process.

---

## What is an Infotype?

An **Infotype** in SAP HR is a data container — a structured screen that holds a specific category of employee information. Every piece of employee data (salary, address, leave balance, etc.) is stored in a numbered infotype. Records are **time-delimited**, meaning SAP maintains the full history of every change.

---

## Core Infotypes in H2R

| Infotype | Name | Used In |
|---|---|---|
| **0000** | Actions | Records all HR events — hiring, transfer, promotion, termination |
| **0001** | Organizational Assignment | Links employee to company code, personnel area, position |
| **0002** | Personal Data | Name, DOB, gender, nationality, marital status |
| **0006** | Addresses | Home address, emergency contact |
| **0007** | Planned Working Time | Work schedule rule, shift type |
| **0008** | Basic Pay | Pay scale, wage types, salary amount |
| **0009** | Bank Details | Bank account number for payroll transfer |
| **0014** | Recurring Deductions | PF, loan EMIs, periodic deductions |
| **0015** | Additional Payments | Bonus, arrears, one-time payments |
| **0022** | Education | Academic qualifications |
| **0023** | Other/Previous Employers | Previous employment history |
| **0024** | Qualifications | Skills, certifications, training completions |
| **0045** | Loans | Employee loan details |
| **0105** | Communication | Email ID for ESS login and notifications |
| **0130** | Development Plans | Long-term career development and training plans |
| **0167** | Health Plans | Health insurance enrollment |
| **0168** | Insurance Plans | Life/group insurance plans |
| **0169** | Savings Plans | Retirement savings and provident fund |
| **0170** | Flexible Spending Accounts | FSA enrollment |
| **0582** | India — Tax Declaration | India-specific tax declarations (TDS) |
| **2001** | Absences | Leave taken — type, duration, approval status |
| **2002** | Attendances | Clock-in/clock-out, actual attendance records |
| **2006** | Absence Quotas | Leave balance per quota type |

---

## Infotypes by H2R Phase

### Hiring (Step 3)
- IT0000, IT0001, IT0002, IT0006, IT0007, IT0008, IT0009, IT0105

### Onboarding (Step 4)
- IT0022, IT0023, IT0024

### Time Management (Step 5)
- IT0007, IT2001, IT2002, IT2006

### Payroll (Step 6)
- IT0008, IT0009, IT0014, IT0015, IT0045, IT0582

### Benefits (Step 7)
- IT0167, IT0168, IT0169, IT0170

### Personnel Changes (Step 10)
- IT0000, IT0001, IT0008

### Offboarding (Step 11)
- IT0000 (Termination action)

---

*SAP Business Data Cloud • H2R Capstone • Param Shekhar (23052173)*
