# Step 3: Hiring & Employee Data Creation

## Business Context

Once a candidate accepts the offer, a formal **hiring action** is executed in SAP PA. This creates the employee's personnel master record and links them to a position in the org chart.

---

## Transaction Code

- **PA40** — Personnel Actions (Action Type: Hiring)

---

## Infotypes Maintained During Hiring

| Infotype | Name | Data Captured |
|---|---|---|
| 0000 | Actions | Hiring action, start date, personnel area |
| 0001 | Organizational Assignment | Company code, personnel area, employee group, position |
| 0002 | Personal Data | Name, DOB, gender, nationality, marital status |
| 0006 | Addresses | Home address, emergency contact |
| 0007 | Planned Working Time | Work schedule rule, shift type |
| 0008 | Basic Pay | Pay scale type, level, basic salary |
| 0009 | Bank Details | Bank account number for payroll transfers |
| 0105 | Communication | Employee email ID for ESS access |

---

## Key Feature: Time-Stamped Records

Every infotype record is **time-stamped and versioned** in SAP. Any changes create new time-delimited entries — preserving the complete audit trail of the employee's master data.

---

*← [Step 2](./02_Recruitment.md) | Back to [README](../README.md) | [Step 4](./04_Onboarding.md) →*
