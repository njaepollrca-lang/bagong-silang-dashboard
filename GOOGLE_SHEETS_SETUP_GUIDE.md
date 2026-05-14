# BAGONG SILANG HIGH SCHOOL - Google Sheets Setup Guide

## Overview
This guide explains how to set up the complete Google Sheets dashboard for the Student Guidance & Discipline Management System.

---

## SHEET 1: COVER PAGE (Dashboard Overview)

### Layout:
This sheet contains the main dashboard with statistics and alerts.

#### A1: Title Section
```
BAGONG SILANG HIGH SCHOOL
Student Guidance & Discipline Management System
```

#### A3-D5: Statistics Cards (Use formulas to count from Data Sheet)
```
Total Cases This Month: =COUNTIFS('Case Data'!A:A,">=TODAY()-30",'Case Data'!A:A,"<=TODAY()")
Guidance Office Cases: =COUNTIF('Case Data'!D:D,"Guidance")
Discipline Office Cases: =COUNTIF('Case Data'!D:D,"Discipline")
Child Protection Cases: =COUNTIF('Case Data'!D:D,"Child Protection")
```

#### A7-A30: Search Section
```
SEARCH BY LRN: [Input box]
SEARCH BY NAME: [Input box]
[SEARCH BUTTON]
```

#### A32-D50: Alerts Section - Students with 3+ Offenses
```
Use COUNTIF formula:
=COUNTIF('Case Data'!B:B, [Student LRN]) >= 3
```

**Display in RED** any student name where violations >= 3

Example formula for Column A (Student Name):
```
=IF(COUNTIF('Case Data'!B:B,[LRN])>=3,[Name],"")
```

#### A52-D80: Monthly Statistics Table
```
Columns: Month | Guidance | Discipline | Child Protection | Total
Rows: For each month of the year
Use SUMIFS to count cases by office and month
```

Formula Example:
```
=SUMIFS('Case Data'!A:A, 'Case Data'!D:D, "Guidance", 'Case Data'!A:A, ">=2026-01-01", 'Case Data'!A:A, "<2026-02-01")
```

---

## SHEET 2: CASE DATA

### Column Headers (Row 1):
| A | B | C | D | E | F | G | H | I | J | K |
|---|---|---|---|---|---|---|---|---|---|---|
| Date | LRN | Student Name (Surname, First) | Referred To | Grade Level | Section | Gender | Adviser Name | Case/Misdemeanor | Action Taken | Case Status |

### Data Validation (Dropdowns):

**Column D - Referred To (Guidance, Discipline, Child Protection):**
```
Data > Validity
Criteria: List of items
List: Guidance Office, Discipline Office, Child Protection Advocate
Show dropdown arrow: YES
```

**Column E - Grade Level (10, 11, 12):**
```
Data > Validity
Criteria: List of items
List: Grade 10, Grade 11, Grade 12
Show dropdown arrow: YES
```

**Column G - Gender:**
```
Data > Validity
Criteria: List of items
List: Male, Female, Other
Show dropdown arrow: YES
```

**Column I - Case/Misdemeanor (DepEd Rules):**
```
Complete list of DepEd misdemeanors:

MINOR OFFENSES:
1. Tardiness/Cutting Classes (Level 1)
2. Incomplete Uniform/Grooming Violation (Level 1)
3. Using Mobile Phone in Class (Level 1)
4. Failure to Submit Requirements (Level 1)
5. Disrespect to School Properties (Level 2)
6. Forgery/Document Falsification (Level 2)

MAJOR OFFENSES:
7. Bullying/Harassment (Level 3)
8. Physical Altercation (Level 3)
9. Bringing Prohibited Items (Level 3)
10. Substance Abuse/Possession (Level 4)
11. Sexual Misconduct (Level 4)
12. Vandalism of School Property (Level 3)
13. Cheating/Academic Dishonesty (Level 3)
14. Theft (Level 4)
15. Insubordination (Level 2)
16. Absenteeism (Level 2)
17. Gambling (Level 3)
18. Gang-Related Activities (Level 4)
19. Weapons/Dangerous Objects (Level 4)
20. Threats/Violence (Level 4)

Use Data > Validity with these options
```

**Column J - Action Taken:**
```
Data > Validity
Criteria: List of items
List: Behavioral Contract, Mediation, Restitution, Expulsion, Suspension, Written Warning, Parent Conference, Guidance Counseling
Show dropdown arrow: YES
```

**Column K - Case Status:**
```
Data > Validity
Criteria: List of items
List: Solved, Ongoing, Referred to Higher Authority, Closed
Show dropdown arrow: YES
```

### Data Entry Format:
- **Date (Column A):** MM/DD/YYYY format
- **LRN (Column B):** 12-digit format
- **Student Name (Column C):** SURNAME, FIRSTNAME format
- **Grade Level (Column E):** Grade 10, Grade 11, Grade 12
- **Gender (Column G):** Male, Female, Other

---

## SHEET 3: GUIDANCE OFFICE ORGANIZATIONAL CHART

### Structure:
```
GUIDANCE OFFICE ORGANIZATIONAL CHART

                          HEAD OF GUIDANCE OFFICE
                          [Name/Position]
                                    |
                _____________________|_____________________
                |                    |                    |
         GUIDANCE              GUIDANCE              GUIDANCE
         COUNSELOR 1           COUNSELOR 2           AIDE
         [Name]                [Name]                [Name]
             |                     |                    |
        [Responsibilities]   [Responsibilities]   [Responsibilities]
```

### Suggested Table Format:
| Position | Name | Qualifications | Responsibilities | Contact |
|----------|------|----------------|------------------|---------|
| Head of Guidance Office | | | | |
| Senior Guidance Counselor | | | | |
| Guidance Counselor 1 | | | | |
| Guidance Counselor 2 | | | | |
| Guidance Aide | | | | |

---

## SHEET 4: DISCIPLINE OFFICE ORGANIZATIONAL CHART

### Structure:
```
DISCIPLINE OFFICE ORGANIZATIONAL CHART

                    DISCIPLINE OFFICE HEAD / DEAN
                    [Name/Position]
                              |
              ________________|________________
              |                              |
        ASSISTANT DEAN          DISCIPLINE OFFICER
        (Records)               (Enforcement)
        [Name]                  [Name]
              |                        |
        [Responsibilities]      [Responsibilities]
```

### Suggested Table Format:
| Position | Name | Qualifications | Responsibilities | Contact |
|----------|------|----------------|------------------|---------|
| Dean of Discipline | | | | |
| Assistant Dean | | | | |
| Discipline Officer | | | | |
| Record Officer | | | | |

---

## SHEET 5: CHILD PROTECTION ADVOCATE OFFICE ORGANIZATIONAL CHART

### Structure:
```
CHILD PROTECTION ADVOCATE OFFICE ORGANIZATIONAL CHART

                    CHILD PROTECTION ADVOCATE
                    [Name/Position]
                              |
              ________________|________________
              |                              |
        CHILD WELFARE             CHILD SAFETY
        SPECIALIST                OFFICER
        [Name]                     [Name]
              |                        |
        [Responsibilities]      [Responsibilities]
```

### Suggested Table Format:
| Position | Name | Qualifications | Responsibilities | Contact |
|----------|------|----------------|------------------|---------|
| Child Protection Advocate | | | | |
| Child Welfare Specialist | | | | |
| Child Safety Officer | | | | |
| Coordinator | | | | |

---

## SHEET 6: MONTHLY ANALYSIS (Optional but Recommended)

### Create Charts from Case Data:
1. **Cases Per Office (Pie Chart)**
   - Uses data from CASE DATA sheet
   - Categories: Guidance, Discipline, Child Protection
   
2. **Cases Per Grade Level (Bar Chart)**
   - Uses data from CASE DATA sheet
   - Categories: Grade 10, Grade 11, Grade 12

3. **Trend Over Months (Line Chart)**
   - Shows cases trend across months
   - Use COVER PAGE data

---

## SETUP INSTRUCTIONS:

### Step 1: Create Google Sheet
1. Go to Google Sheets (sheets.google.com)
2. Create a new blank spreadsheet
3. Rename to "BAGONG SILANG HIGH SCHOOL - Case Management"

### Step 2: Create Sheets
1. Right-click on default sheet and rename to "Cover Page"
2. Add new sheets:
   - Case Data
   - Guidance Office Org Chart
   - Discipline Office Org Chart
   - Child Protection Org Chart
   - Monthly Analysis (optional)

### Step 3: Set Up Case Data Sheet First
1. Go to "Case Data" sheet
2. Enter headers from table above
3. Set up data validation for dropdown columns
4. Format header row (bold, green background)

### Step 4: Set Up Cover Page
1. Add title and search section
2. Create formulas to pull statistics from Case Data
3. Set up alerts for students with 3+ offenses
4. Create charts using Chart tool (Insert > Chart)

### Step 5: Set Up Organizational Charts
1. Create tables for each office
2. Add positions, names, and responsibilities
3. Use org chart format or table format

### Step 6: Link HTML Dashboard
1. Get your Google Sheet ID from URL
2. Replace "YOUR_SHEET_ID" in dashboard.html with actual ID
3. Update button links to open the Google Sheet

### Step 7: Share Settings
1. Click Share button
2. Set permissions (Editor for administrators, Viewer for report-only users)
3. Share with appropriate staff

---

## COLOR SCHEME (Green Aesthetic):

- **Primary Green:** #1e5631 (Dark Green)
- **Secondary Green:** #2d7a3e (Medium Green)
- **Accent Green:** #4CAF50 (Light Green)
- **Background Green:** #e8f5e9 (Very Light Green)
- **Alert Red:** #ff6b6b (For students with 3+ offenses)

### Apply to Google Sheet:
1. Guidance Office: Green backgrounds
2. Discipline Office: Red/Orange accents
3. Child Protection: Yellow/Gold accents

---

## FORMULAS FOR COVER PAGE:

### Total Cases This Month:
```
=COUNTIFS('Case Data'!A:A,">="&DATE(2026,MONTH(TODAY()),1),'Case Data'!A:A,"<="&TODAY())
```

### Cases by Office:
```
=COUNTIF('Case Data'!D:D,"Guidance Office")
=COUNTIF('Case Data'!D:D,"Discipline Office")
=COUNTIF('Case Data'!D:D,"Child Protection Advocate")
```

### Students with 3+ Offenses:
```
=FILTER('Case Data'!C:C, COUNTIF('Case Data'!B:B, 'Case Data'!B:B) >= 3)
```

---

## ADDITIONAL FEATURES:

1. **Add conditional formatting** for Case Data:
   - Highlight "Solved" cases in green
   - Highlight "Ongoing" cases in yellow
   - Highlight "Referred to Higher Authority" in red

2. **Add filters** to Case Data sheet for easy navigation

3. **Lock header rows** to make scrolling easier

4. **Set up automatic backup** using version history

5. **Create printable dashboard** views for monthly reports

---

## MOBILE & SHARING:
- Dashboard HTML can be shared as a standalone file or hosted on Google Drive
- Google Sheet can be accessed on mobile devices
- Both are accessible from anywhere with internet connection

---

## SUPPORT & MAINTENANCE:
- Regular backups of data
- Monthly review of statistics
- Quarterly update of organizational charts
- Annual policy review based on DepEd updates

---

For questions or modifications, contact your IT department.
