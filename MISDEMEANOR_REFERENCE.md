# DepEd Misdemeanor Classification Reference

## COMPLETE LIST OF MISDEMEANORS FOR DATA VALIDATION

Copy these directly into Google Sheets Data Validation for Column I (Case/Misdemeanor):

---

## LEVEL 1 - MINOR OFFENSES (Guidance Intervention)

1. Tardiness/Cutting Classes
2. Incomplete Uniform/Grooming Violation
3. Using Mobile Phone in Class
4. Failure to Submit Requirements
5. Not Bringing School Supplies
6. Sleeping in Class
7. Disruptive Behavior
8. Noise Making During Class
9. Eating in Classroom
10. Chewing Gum in Class

---

## LEVEL 2 - MODERATE OFFENSES (Discipline Notice)

1. Disrespect to School Properties
2. Forgery/Document Falsification
3. Insubordination (Minor)
4. Absenteeism (1-3 days)
5. Gambling - Minor
6. Unauthorized Leaving of Campus
7. Loitering in Campus
8. Violation of School Policies
9. Improper Conduct in Assemblies
10. Unauthorized Use of School Facilities

---

## LEVEL 3 - SERIOUS OFFENSES (Disciplinary Action Required)

1. Bullying/Harassment
2. Physical Altercation/Fighting
3. Vandalism of School Property
4. Cheating/Academic Dishonesty
5. Bringing Prohibited Items (Non-Weapon)
6. Gambling - Serious
7. Gang-Related Activities
8. Cyberbullying/Online Harassment
9. Sexual Harassment
10. Threat to School Safety
11. Use of Profanity/Vulgar Language
12. Incitement to Disorder

---

## LEVEL 4 - GRAVE OFFENSES (Expulsion/Police Referral)

1. Substance Abuse/Possession/Drug Use
2. Sexual Misconduct/Abuse
3. Theft/Robbery
4. Weapons/Dangerous Objects Possession
5. Threats/Violence Against Others
6. Arson/Fire Hazard
7. Attempted Murder/Homicide
8. Human Trafficking
9. Child Abuse
10. Organized Crime Involvement

---

## SPECIAL CATEGORIES

### Child Protection Advocate Priority Cases:
- Child Abuse/Neglect
- Sexual Abuse/Harassment
- Exploitation
- Endangerment
- Self-Harm Indicators
- Suicidal Ideation
- Family Violence Impact

### Guidance Office Focus Areas:
- Behavioral Concerns
- Academic Performance Issues
- Social/Emotional Problems
- Career/Subject Counseling
- School Adjustment Issues
- Attendance Problems (Initial)

### Discipline Office Focus Areas:
- Rule Violations
- Conduct Issues
- Insubordination
- Property Damage
- Altercations
- Safety Violations

---

## HOW TO USE IN GOOGLE SHEETS:

### Step 1: Go to Case Data Sheet
1. Click on Column I header (Case/Misdemeanor)
2. Select data range for all rows (e.g., I2:I1000)

### Step 2: Set Data Validation
1. Click Data > Validity (or Data > Validation)
2. Choose "List of items"
3. Paste the list below

### Step 3: Format the List
Include all items separated by commas or each on a new line:

```
Tardiness/Cutting Classes, Incomplete Uniform/Grooming Violation, Using Mobile Phone in Class, Failure to Submit Requirements, Not Bringing School Supplies, Sleeping in Class, Disruptive Behavior, Noise Making During Class, Eating in Classroom, Chewing Gum in Class, Disrespect to School Properties, Forgery/Document Falsification, Insubordination (Minor), Absenteeism (1-3 days), Gambling - Minor, Unauthorized Leaving of Campus, Loitering in Campus, Violation of School Policies, Improper Conduct in Assemblies, Unauthorized Use of School Facilities, Bullying/Harassment, Physical Altercation/Fighting, Vandalism of School Property, Cheating/Academic Dishonesty, Bringing Prohibited Items, Gambling - Serious, Gang-Related Activities, Cyberbullying/Online Harassment, Sexual Harassment, Threat to School Safety, Use of Profanity/Vulgar Language, Incitement to Disorder, Substance Abuse/Possession, Sexual Misconduct/Abuse, Theft/Robbery, Weapons/Dangerous Objects Possession, Threats/Violence Against Others, Arson/Fire Hazard, Attempted Murder, Human Trafficking, Child Abuse/Neglect
```

---

## COLOR CODING SUGGESTION FOR MISDEMEANOR LEVELS:

In Case Data sheet, use conditional formatting:
- **Level 1 (Minor):** Light Green background
- **Level 2 (Moderate):** Light Yellow background
- **Level 3 (Serious):** Light Orange background
- **Level 4 (Grave):** Light Red background

Formula Example (for Column I):
```
=IF(OR(I1="Tardiness/Cutting Classes",I1="Incomplete Uniform/Grooming Violation"),"#c8e6c9","white")
```

---

## NOTES:

1. Schools may customize this list based on school policies
2. Ensure alignment with current DepEd guidelines
3. Review annually for updates
4. Include in staff orientation/training
5. Reference in student handbook
6. Document case classifications for consistency

---

## PRINTABLE VERSION FOR STAFF:

You can print this document or create a separate "Reference" sheet in the Google Sheet with this information for staff reference.

---

Generated: May 14, 2026
For: Bagong Silang High School
Reference: DepEd Student Discipline Guidelines
