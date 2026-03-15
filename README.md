# LLM Evaluation for QA Test Case Generation

This project explores how QA engineers can **evaluate AI-generated test cases** using **Promptfoo**.

Instead of manually reviewing LLM outputs, this experiment demonstrates how test engineers can define **assertions and automated evaluation rules** for generated test scenarios.

The example evaluates test cases generated for the **SauceDemo application**.

---

# Problem

LLMs can easily generate test cases from feature descriptions.

However, a key challenge is:

* How do we **verify the quality** of generated test cases?
* How do we **detect missing scenarios automatically?**
* How do we **treat AI output like testable artifacts?**

This project explores using **Promptfoo** as an evaluation framework to validate AI-generated outputs.

---

# Example System Under Test

The evaluation uses the public demo application:

https://www.saucedemo.com/

The LLM is asked to generate test cases for common workflows such as:

* Login validation
* Invalid credentials
* UI behavior verification

The generated outputs are then evaluated using Promptfoo assertions.

---

# Evaluation Approach

The experiment uses:

* Prompt templates
* Structured test inputs
* Assertion-based validation

Example checks include:

* Presence of expected scenarios
* Output structure validation
* LLM-based quality evaluation

This allows QA engineers to **automatically validate LLM responses instead of manually reviewing them**.

---

# Tech Stack

* Promptfoo
* Google Gemini API
* Node.js
* YAML configuration

---

# Project Structure

```
llm-evals
│
├── promptfooconfig.yaml   # Promptfoo evaluation configuration
└── README.md              # Project documentation
```

---

# Running the Evaluation

## 1. Install Promptfoo

```
npm install -g promptfoo
```

## 2. Set API key

```
export GOOGLE_API_KEY=your_api_key
```

## 3. Run evaluation

```
promptfoo eval
```

## 4. View results

```
promptfoo view
```

This opens a local dashboard showing:

* model responses
* evaluation results
* assertion outcomes

---

# Why This Matters for QA

LLM adoption is increasing in testing workflows such as:

* test case generation
* bug report summarization
* exploratory testing assistance

However, **evaluation of AI outputs remains a major challenge**.

Tools like Promptfoo allow QA engineers to apply **test engineering principles to LLM outputs**.

---

# Future Experiments

Possible extensions:

* evaluating AI-generated Playwright test scripts
* testing RAG-based QA assistants
* comparing multiple LLM providers
* validating structured JSON outputs

---

# References

Promptfoo documentation
https://promptfoo.dev/docs/configuration/guide
