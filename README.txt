Credit Card Fraud Detection using Generative Ai
Goal:
The goal is to use generative ai to help detect possible card fraud based on customer spending patterns.
Flow:
First, a customer would make a credit card transaction.
Next, the system would collect basic transaction details such as amount of purchase,time, location, and the customers previous purchasing behavior.
Then, the ai model would review the transaction by comparing it to customers spending habit and look for unsual patterns.
Example: The ai may notice the price of purchase being extremely higher than usual, location being unfamiliar, or multiple purchases being done in short time.
After reviewing the info, the ai would give a fraud risk level (low, medium, high)
If low risk, the transaction can be approved.
if medium or high risk, the transaction will be sent to another fraud detection model or human review for more checking.
Purpose:
The primary purpose of this project is to reduce the number of transactions that need fraud verification as it is expensive and time consumimg while still reviewing suspicious purchases.
Final Goal:
This project should show how Generative AI can act as a smart first layer in credit card fraud detection by identifying suspicious transactions, explaining its reasoning, and helping banks save time and money.
Traditional Systems vs AI Systems

Traditional systems rely on fixed rules created by developers. These systems only do what they are programmed to do.

Key Points:

* Follow predefined rules.
* Easy to understand and predict.
* Require manual updates when fraud patterns change.
* May miss fraud that doesn’t match existing rules.

Example:

* If a transaction is over $2,000, flag it.
* If a transaction occurs in another country, flag it.
AI systems analyze patterns and behavior rather than only following fixed rules.

Key Points:

* Learn from data and patterns.
* Can adapt to more complex situations.
* Better at identifying unusual behavior.
* Still require human oversight.
Large Language Models (LLMs)

LLMs are AI models trained on very large amounts of text.

Examples:

* ChatGPT
* Gemini
* Claude
* Llama

Key Points:
* Generate responses based on patterns learned during training.
* Can summarize, classify, explain, and answer questions.
* Work best when given good context.
One concept discussed was:
Response = Context + Question + Instructions
The better the context, the better the response tends to be.
Importance of Context

One of the biggest things I learned is that context is critical for LLM performance.

Without context:

* The model has limited information.
* Responses may be generic.

With context:

* The model can make more informed decisions.
* Responses become more specific and relevant.
For fraud detection, useful context could include:
* Previous transactions
* Spending habits
* Purchase locations
* Merchant categories
* Average transaction amount
Example:
Context:
Customer normally spends between $20 and $150.
Question:
Is a $4,000 watch purchase suspicious?
The model can compare the transaction against the customer’s normal behavior before making a decision.
Business Value of AI in Fraud Detection

AI can provide value beyond just detecting fraud.

Benefits:

* Reduces operating costs.
* Reduces manual workload.
* Improves efficiency.
* Provides explanations that help investigators.
Instructions and Parameters

Instructions tell the model what task to perform and how to respond.

Examples:

* Be concise
* Explain your reasoning
* Classify as fraud or not fraud
* Provide a confidence level

Clear instructions generally lead to better outputs.

⸻

Limitations of AI

* Can produce incorrect answers.
* Depends on high-quality data.
* May incorrectly flag legitimate transactions (false positives).
* May miss fraudulent transactions (false negatives).
* Human oversight is still important for high-risk decisions.
Implementation Flow:
Stage 1-
Insert card statements into the VDB
Stage 2-
Ask the question of fraud or not
Stage 3-
Question will be run against VDB and relevant card transactions for that customer will be retreived
Stage 4-
Combine cards transactions with the user question sent to ollama + llama3- get intelligent response
Stage 5-
Conclude whether this is fraud or not

## Current Status

- Environment setup completed.
- PDF extraction completed.
- ChromaDB integration completed.
- Transaction retrieval completed.
- Llama 3 integration completed.
- Initial end-to-end prototype successfully tested.

## Future Improvements

- Support multiple customers.
- Improve fraud scoring.
- Test additional bank statement formats.
- Evaluate model accuracy.
