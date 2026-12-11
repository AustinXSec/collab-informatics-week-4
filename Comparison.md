**# Week 4: XML vs JSON comparison**

Team members: Austin Tucker 6610660 , Sithu Shein 6611258

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

**## 1. Identifiers and status**

How does each format store a patient's `id` and `status`?

- XML: As attributes inside the opening patient tag, e.g. `<patient id="P-101" status="critical">`.
- JSON: As key-value pairs inside each patient object, e.g. `"id": "P-101"` and `"status": "critical"`.

**## 2. Lists**

How does each format store Amina Noor's list of allergies?

- XML: Using multiple `<allergy>` child elements inside an `<allergies>` parent element.
- JSON: Using an array of strings inside the `"allergies"` key, e.g. `["penicillin", "latex"]`.

**## 3. Size**

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 943 characters
- patients.json minified: 589 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

The indented JSON file is bigger because it has extra spaces and line breaks to make it easier to read. Most web APIs would send minified JSON because it's smaller and faster to transfer.

**## 4. Special characters**

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON can write the ampersand (`&`) directly without encoding it as `&amp;`. Inside a JSON string, quotation marks (`"`), backslashes (`\`), and control characters such as newlines and tabs must be escaped.

**## 5. Each student explains one nested value**

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Austin Tucker | `clinic.patients[0].contact.phone` | `"555-0142"` |
| Sithu Shein | `clinic.patients[1].contact.preferredLanguage` | `"English"` |


**## 6. Which format would you choose?**

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We would choose JSON for most web applications and APIs because it's simple, lightweight, and easy to work with. However, we would still use XML when dealing with systems that require a more detailed structure or when working with older applications that still rely on it.