# Prompt Engineering for Structured Data Extraction

## Objective

To use prompt engineering to semi-automate a real-world task by extracting structured information from unstructured text.

---

# Designed Prompt

Extract the following information from the given text and present it in JSON format:

* Name
* Age
* Email
* Phone Number
* City

If any information is missing, use "Not Available".

Output only valid JSON.

---

# Example 1

## Input

My name is Rahul Sharma. I am 20 years old and live in Chennai. You can contact me at [rahul@gmail.com](mailto:rahul@gmail.com) or 9876543210.

## Output

```json
{
  "Name": "Rahul Sharma",
  "Age": 20,
  "Email": "rahul@gmail.com",
  "Phone Number": "9876543210",
  "City": "Chennai"
}
```

---

# Example 2

## Input

Priya Verma lives in Bengaluru. Her email address is [priya.verma@yahoo.com](mailto:priya.verma@yahoo.com).

## Output

```json
{
  "Name": "Priya Verma",
  "Age": "Not Available",
  "Email": "priya.verma@yahoo.com",
  "Phone Number": "Not Available",
  "City": "Bengaluru"
}
```

---

# Example 3

## Input

Arun Kumar, aged 22, can be reached at 9123456789. He currently resides in Coimbatore.

## Output

```json
{
  "Name": "Arun Kumar",
  "Age": 22,
  "Email": "Not Available",
  "Phone Number": "9123456789",
  "City": "Coimbatore"
}
```

---

# Reflection on Prompt Iteration and Debugging

Initially, the prompt only asked the model to extract information from the text. This resulted in inconsistent outputs, sometimes using paragraphs or bullet points instead of a structured format.

The prompt was improved by:

1. Clearly specifying the required fields.
2. Requesting output in JSON format.
3. Defining how missing values should be handled using "Not Available".
4. Instructing the model to output only valid JSON.

These improvements made the responses more consistent, structured, and reliable across different inputs.
