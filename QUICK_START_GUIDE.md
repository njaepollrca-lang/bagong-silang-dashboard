# QUICK START GUIDE - Bagong Silang High School Dashboard

## What You Have:

1. **dashboard.html** - Interactive green aesthetic dashboard interface
2. **GOOGLE_SHEETS_SETUP_GUIDE.md** - Complete setup instructions
3. **MISDEMEANOR_REFERENCE.md** - All misdemeanor options for data validation
4. **QUICK_START_GUIDE.md** - This file

---

## IMMEDIATE NEXT STEPS:

### Step 1: Create Google Sheet (5 minutes)
1. Go to [sheets.google.com](https://sheets.google.com)
2. Create new blank spreadsheet
3. Name it: "BAGONG SILANG HIGH SCHOOL - Case Management"
4. Save the URL - you'll need it later

### Step 2: Set Up Sheet Tabs (2 minutes)
Right-click the first sheet tab and:
1. Rename to "Cover Page"
2. Add new sheet → Name "Case Data"
3. Add new sheet → Name "Guidance Org Chart"
4. Add new sheet → Name "Discipline Org Chart"
5. Add new sheet → Name "Child Protection Org Chart"

### Step 3: Configure Case Data Sheet (15 minutes)
1. Go to "Case Data" sheet
2. Add headers in Row 1:
   ```
   A: Date
   B: LRN
   C: Student Name (Surname, First)
   D: Referred To
   E: Grade Level
   F: Section
   G: Gender
   H: Adviser Name
   I: Case/Misdemeanor
   J: Action Taken
   K: Case Status
   ```

3. Format headers: Bold + Green background (#1e5631)
4. Set up dropdowns (See below)

### Step 4: Set Up Data Validation (Dropdowns) (10 minutes)

**For Column D (Referred To):**
- Select D2:D1000
- Data > Validity
- List of items
- Enter: `Guidance Office,Discipline Office,Child Protection Advocate`

**For Column E (Grade Level):**
- Select E2:E1000
- Data > Validity
- List of items
- Enter: `Grade 10,Grade 11,Grade 12`

**For Column F (Section):**
- Select F2:F1000
- Data > Validity
- List of items
- Enter: `A,B,C,D,E,F` (or your actual sections)

**For Column G (Gender):**
- Select G2:G1000
- Data > Validity
- List of items
- Enter: `Male,Female,Other`

**For Column I (Case/Misdemeanor):**
- Select I2:I1000
- Data > Validity
- List of items
- Copy entire list from MISDEMEANOR_REFERENCE.md
- Paste into the items field

**For Column J (Action Taken):**
- Select J2:J1000
- Data > Validity
- List of items
- Enter: `Behavioral Contract,Mediation,Restitution,Expulsion,Suspension,Written Warning,Parent Conference,Guidance Counseling`

**For Column K (Case Status):**
- Select K2:K1000
- Data > Validity
- List of items
- Enter: `Solved,Ongoing,Referred to Higher Authority,Closed`

### Step 5: Create Cover Page Dashboard (20 minutes)
1. Go to "Cover Page" sheet
2. Add title in A1:C1: "BAGONG SILANG HIGH SCHOOL"
3. Add subtitle in A2:C2: "Student Guidance & Discipline Management System"
4. Format with green background

**Add Statistics Section (A4:D8):**
```
A4: Total Cases This Month
B4: =COUNTIFS('Case Data'!A:A,">="&DATE(2026,MONTH(TODAY()),1))

A5: Guidance Office Cases
B5: =COUNTIF('Case Data'!D:D,"Guidance Office")

A6: Discipline Office Cases
B6: =COUNTIF('Case Data'!D:D,"Discipline Office")

A7: Child Protection Cases
B7: =COUNTIF('Case Data'!D:D,"Child Protection Advocate")
```

**Add Alert Section for 3+ Violations (A10:D20):**
```
A10: STUDENTS WITH 3+ OFFENSES
```

Create a helper column to identify students:
```
Use COUNTIF to check if LRN appears 3+ times in Case Data
Display student name in RED if count >= 3
```

**Add Monthly Analysis Table (A22:E34):**
```
Headers: Month, Guidance, Discipline, Child Protection, Total

Use SUMIFS formulas to count cases by office and month
```

### Step 6: Create Organizational Charts (10 minutes each)

**Guidance Org Chart Sheet:**
```
Row 1: GUIDANCE OFFICE ORGANIZATIONAL CHART

Row 3-10: Create table with columns:
- Position
- Name
- Qualifications
- Contact
- Responsibilities

Add rows for:
- Head of Guidance Office
- Senior Guidance Counselor
- Guidance Counselor 1
- Guidance Counselor 2
- Guidance Aide
```

**Discipline Org Chart Sheet:**
```
Similar format, with positions:
- Dean of Discipline
- Assistant Dean
- Discipline Officer
- Record Officer
```

**Child Protection Org Chart Sheet:**
```
Similar format, with positions:
- Child Protection Advocate
- Child Welfare Specialist
- Child Safety Officer
- Coordinator
```

### Step 7: Customize the HTML Dashboard (5 minutes)
1. Open dashboard.html in a text editor
2. Find this line (around line 295):
   ```
   const sheetUrl = "https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit";
   ```
3. Replace `YOUR_SHEET_ID` with your actual Google Sheet ID
   - Get ID from your sheet URL: `sheets.google.com/spreadsheets/d/[THIS_IS_YOUR_ID]/edit`
4. Save the file

### Step 8: Share and Deploy (5 minutes)
1. In Google Sheet, click "Share"
2. Add email addresses for:
   - Guidance Office staff
   - Discipline Office staff
   - Child Protection Office staff
   - School administrators
3. Set permissions: Editor for admins, Viewer for reports-only users

4. To use the HTML dashboard:
   - Save dashboard.html to shared drive or email to staff
   - Or open it in a browser by dragging file into browser
   - Clicking office buttons will open the Google Sheet

---

## TESTING THE SYSTEM:

### Add Sample Data:
1. Go to Case Data sheet
2. Add 5-10 sample entries with test data
3. Include some students with multiple entries (to test 3+ offense alert)

### Verify Cover Page Updates:
1. Check statistics update automatically
2. Verify student alerts appear in red

### Test Dashboard:
1. Open dashboard.html in browser
2. Click office buttons - should open Google Sheet
3. Try search function (will prompt to check data)
4. Verify green aesthetic displays correctly

---

## DATA ENTRY WORKFLOW:

### Daily Tasks:
1. Open dashboard.html for quick overview
2. Go to Google Sheet to enter new cases
3. Fill in all columns with appropriate data
4. Use dropdowns to select from predefined options
5. Cover Page updates automatically

### Weekly Tasks:
1. Review "Ongoing" cases
2. Check for students nearing 3 offenses
3. Update case status as resolved
4. Export report if needed

### Monthly Tasks:
1. Print monthly summary from Cover Page
2. Review statistics by office
3. Analyze trends by grade level
4. Prepare report for administration
5. Backup Google Sheet

---

## COLOR SCHEME IN USE:

- **Primary Dark Green:** #1e5631 (Headers, titles)
- **Secondary Green:** #2d7a3e (Accents, buttons)
- **Guidance Button:** #4CAF50 (Green)
- **Discipline Button:** #FF6B6B (Red)
- **Child Protection Button:** #FFB81C (Yellow/Gold)
- **Alert Text:** Red for 3+ offenses
- **Background:** White with light green accents

---

## TIPS & BEST PRACTICES:

1. **Regular Backups:**
   - Google Sheets auto-saves, but export monthly backup
   - File > Download > Excel format

2. **Data Consistency:**
   - Use exact spelling for student names
   - Enter LRN in consistent 12-digit format
   - Use approved grade level/section names

3. **Privacy & Security:**
   - Only share with authorized staff
   - Don't print sensitive data unnecessarily
   - Use password protection if downloading

4. **Performance:**
   - Archive old cases to separate sheet (older than 1 year)
   - Keep main sheet to 500-1000 rows for optimal speed
   - Clear test data before production

5. **Customization:**
   - Update misdemeanor list as per DepEd updates
   - Modify action taken options as needed
   - Add school-specific sections/grade levels

---

## TROUBLESHOOTING:

**Q: Dropdowns not appearing?**
A: Make sure you selected correct range (e.g., D2:D1000) before setting validation

**Q: Formulas not calculating?**
A: Check sheet names match exactly (Case Data, not 'Case Data')
   Click File > Settings > Calculation to enable auto-calculate

**Q: Dashboard buttons not opening sheet?**
A: Verify Google Sheet ID is correct in the dashboard.html file
   Check URL is formatted correctly

**Q: 3+ offense alert not working?**
A: Verify LRN format is consistent
   Check formula references correct columns
   Ensure multiple entries exist for test student

---

## SUPPORT & CONTACT:

For technical support:
1. Check this guide's Troubleshooting section
2. Review GOOGLE_SHEETS_SETUP_GUIDE.md for detailed instructions
3. Ensure all data validation is set up correctly
4. Contact your school's IT department

---

## NEXT STEPS:

1. ✅ Create Google Sheet
2. ✅ Set up all tabs and columns
3. ✅ Configure data validation
4. ✅ Create formulas on Cover Page
5. ✅ Add organizational charts
6. ✅ Customize HTML dashboard
7. ✅ Share with staff
8. ✅ Start entering case data
9. ✅ Monitor and maintain system

---

**Ready to use!** Start entering case data and the system will automatically track and report on student discipline and guidance cases.

---

Generated: May 14, 2026
For: Bagong Silang High School
Status: Complete & Ready for Implementation
