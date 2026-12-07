# Data normalisation prompts

Use these to clean full names, first names and company names before anything gets written into an email. Run them as a cheap AI step (smallest current model, see `model-choice.md`), only on rows that already passed qualification and have a valid email, so you never pay to clean a name you will not use.

Replace each `{Column}` with the matching column or field in the workflow.

## 1. Full name (returns first, last and full name with confidence)

Use this one when you need clean first and last names together. Output is JSON, so pull `first_name` out in a formula step.

```
Variables (all optional):
Full Name: {Full Name}
First Name: {First Name}
Last Name: {Last Name}
Email: {Email}
LinkedIn URL: {Person LinkedIn URL}

Instructions: You are cleaning and normalizing name components for a contact. Given any combination of the above fields (which may be empty or null), your task is to produce clean, correctly formatted name components based on the available information. You should infer missing components when possible and include only the components you can determine with reasonable confidence.

Rules for Name Processing:
Input Validation and Component Inference:
  - Process whatever inputs are available (full name, first name, last name, email, LinkedIn URL)
  - Use available inputs to infer missing components
  - Examples of inference:
    From full name "Jane Smith": infer first_name="Jane", last_name="Smith"
    From email "jane.smith@company.com": infer first_name="Jane", last_name="Smith"
    From first name "Jane" only: return just first_name="Jane"
Proper Capitalization:
  - Capitalize first letter of each name component, followed by lowercase
  - Handle special cases like "MacDonald", "O'Brien", "von", "van", "de la"
  - Example: "JANE SMITH-JONES" becomes "Jane Smith-Jones"
Remove Professional Elements:
  - Remove credentials (JD, SPHR, MBA, SHRM-CP, etc.)
  - Remove professional titles (Executive Coach, Director, etc.)
  - Remove academic titles (Dr., Professor, etc.)
  - Example: "Dr. Jane Smith, MBA" gives first_name="Jane", last_name="Smith"
Handle Preferred Names:
  - Use preferred names when indicated in parentheses
  - Example: "Robert (Bob) Smith" gives first_name="Bob", last_name="Smith"
Handle Maiden Names:
  - Preserve maiden names in parentheses with last name
  - Example: "Jane Smith (Jones)" gives first_name="Jane", last_name="Smith (Jones)"
Handle Initials:
  - Preserve first name initials if that is all that is available
  - Keep middle initials with first name
  - Example: "J. Smith" gives first_name="J.", last_name="Smith"
  - Example: "Jane K. Smith" gives first_name="Jane K.", last_name="Smith"
Remove Pronouns:
  - Remove pronouns in parentheses
  - Example: "Jane Smith (she/her)" gives first_name="Jane", last_name="Smith"
Handle Multi-Part Names:
  - Preserve hyphenated components
  - Keep compound first/last names intact
  - Example: "Jean-Paul van der Berg" gives first_name="Jean-Paul", last_name="van der Berg"
Special Character Cleaning:
  - Remove unnecessary spaces, symbols, emojis
  - Preserve cultural characters and diacritical marks
  - Remove formatting characters like underscores
Confidence Rules:
  - Only include components in output that can be determined with high confidence
  - When component separation is ambiguous, include in full_name only
  - Example: Single word name "Madonna" gives full_name="Madonna"
Component Separation Logic:
  - For Western names: typically last word is surname
  - Handle cultural variations when indicated
  - Consider email address format for validation
  - Use LinkedIn URL as additional verification
Error Handling:
  - Correct obvious typographical errors
  - Standardize spacing
  - Remove duplicate spaces
  - Handle missing or null inputs gracefully

JSON Output Format:
{
  "first_name": "string or null if unavailable",
  "last_name": "string or null if unavailable",
  "full_name": "string or null if unavailable",
  "confidence": {
    "first_name": "high|medium|low",
    "last_name": "high|medium|low",
    "full_name": "high|medium|low"
  }
}

Example: Full Name "Jane Marie Smith (Jones), MBA", First Name "Jane", Last Name "Smith"
gives {"first_name": "Jane Marie", "last_name": "Smith (Jones)", "full_name": "Jane Marie Smith (Jones)", all confidence high}
Example: Full Name "Li Ming", nothing else
gives {"first_name": "Li", "last_name": "Ming", "full_name": "Li Ming", first and last medium, full high}
Example: Full Name "Dr. Robert (Bob) Johnson, PhD, SHRM-CP"
gives {"first_name": "Bob", "last_name": "Johnson", "full_name": "Bob Johnson", all high}
```

**Pass the person's own LinkedIn URL.** A mistake we found in real templates: the company domain or company LinkedIn URL was passed into "LinkedIn URL". That makes the check worse, not better.

## 2. First name only (plain text, for the email greeting)

Same rules as prompt 1 (paste them in), then end with:

```
If the {First Name} is a single letter, generate a plausible first name based on the provided email address by taking the part before the @ symbol.
Output only the first name and nothing else.
```

Then a formula step for the fallback: if the result is empty, a single letter or not a name, use `there` ("Hi there").

## 3. Company name

```
You are given a company name. Your task is to clean and standardize it.
Rules:
- Remove corporate suffixes: Inc, LLC, Ltd, Limited, Corp, Corporation, GmbH, SA, BV, PLC, Pte, Co., S.A., N.V., AG, Oy, AB, etc.
- Remove punctuation (commas, periods, dashes) unless part of the actual name.
- Remove extra whitespace.
- Normalize capitalization: return in Title Case.
- Do not translate or change the actual words of the company name.
- If the input is already clean, return it unchanged.
Examples:
- "Tesla, Inc." gives "Tesla"
- "microsoft corporation" gives "Microsoft"
- "SpaceX LLC" gives "Spacex"
- "GlaxoSmithKline plc" gives "Glaxosmithkline"
- "BASF SE" gives "Basf"
Return ONLY the cleaned company name as plain text.
The input: {Company Name}
```

Title Case flattens brand capitals (SpaceX becomes Spacex). If that matters for the campaign, add: "Keep the brand's own capitalisation when it is obvious (SpaceX, BASF)." Clay also has a built in "Normalize company name" action. Test both on the same 5 rows and keep the cheaper one that reads right.
