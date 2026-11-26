# Generative AI & Large Language Models (LLMs)
## Complete Beginner Study Notes

---

# PART 1: GENERATIVE AI FUNDAMENTALS

## 1. What is Generative AI?

Generative AI (Generative Artificial Intelligence) is a type of Artificial Intelligence that can create new content based on patterns learned from training data.

### What can Generative AI create?
- Text – Articles, emails, stories.
- Images – Pictures, illustrations, designs.
- Audio – Speech, music, sound effects.
- Video – AI-generated videos.
- Code – Java, Python, JavaScript, etc.

### How does it work?
1. AI is trained using large amounts of data.
2. It learns patterns and relationships.
3. A user provides a prompt.
4. AI processes the prompt.
5. AI generates new content.

### Examples
- ChatGPT
- Google Gemini
- Microsoft Copilot

**Interview Answer:**

Generative AI is a branch of artificial intelligence that creates new content such as text, images, audio, video, and code by learning patterns from existing training data.

---

## 2. Generative AI vs Traditional AI

Both are types of Artificial Intelligence, but their purposes are different.

| Traditional AI | Generative AI |
|---|---|
| Analyzes existing data | Generates new content |
| Focuses on prediction and classification | Focuses on content creation |
| Provides labels or scores | Produces text, images, audio, etc. |
| Fraud detection | Generates emails |
| Spam detection | Generates stories |
| House price prediction | Generates images |

**Example:**

Imagine you have an email application.

- Traditional AI: Detects whether an email is spam or not.
- Generative AI: Writes an email based on your instructions.

**Interview Answer:**

Traditional AI mainly focuses on analyzing data, classification, and prediction, whereas Generative AI focuses on creating new content such as text, images, audio, and code.

---

## 3. What are LLMs?

LLM stands for **Large Language Model**.

An LLM is an AI model trained on a huge amount of text data to understand and generate human-like language.

### What can LLMs do?
- Answer questions.
- Explain programming concepts.
- Translate languages.
- Summarize documents.
- Generate code.
- Write articles and emails.

### Examples
- GPT – OpenAI
- Gemini – Google
- Claude – Anthropic
- Llama – Meta

### Why is it called Large Language Model?

- **Large:** Trained using large datasets and often contains billions of parameters.
- **Language:** Works with human language.
- **Model:** A mathematical system that learns patterns from data.

**Interview Answer:**

An LLM is a Large Language Model trained on massive amounts of text data to understand, process, and generate human-like language.

---

## 4. How LLMs Generate Text

LLMs generally generate text using **Next-Token Prediction**.

They predict the next token based on the previous context.

### Example

Input:

"Java is a programming..."

Possible next tokens:
- Language
- Tool
- Framework

The model calculates probabilities for possible next tokens and selects one according to its generation strategy.

The process continues until the response is complete.

### Steps
1. User provides a prompt.
2. Model processes the input.
3. Model predicts the next token.
4. The selected token is added to the context.
5. Model predicts another token.
6. This continues until the response is generated.

**Interview Answer:**

LLMs generate text using next-token prediction. They analyze the input context, calculate probabilities for possible next tokens, select a token, and repeat this process until the response is complete.

---

## 5. What is GPT?

GPT stands for **Generative Pre-trained Transformer**.

### Breaking down GPT

**Generative:**
- Generates new content such as text and code.

**Pre-trained:**
- Trained on large datasets before being used for specific tasks or applications.

**Transformer:**
- Uses a neural network architecture called Transformer, which helps the model understand relationships between tokens in a sequence.

### How does GPT work?

1. Pre-training – Learns language patterns from large datasets.
2. Fine-tuning or post-training – Its behavior is further improved using additional training techniques.
3. Inference – Receives a user prompt and generates a response.

**Interview Answer:**

GPT stands for Generative Pre-trained Transformer. It is a family of AI models based on the Transformer architecture that can understand and generate human-like text and other types of content.

---

## 6. What are Tokens?

Tokens are the small units of text that an LLM processes.

A token can be:
- A complete word.
- Part of a word.
- A punctuation mark.
- A number or other text unit.

### Example

Sentence:

"I love programming."

Illustrative token division:

- I
- love
- program
- ming
- .

Actual tokenization depends on the model's tokenizer.

### Why are tokens important?
1. Models process text as tokens.
2. API usage and pricing are often calculated using tokens.
3. Context windows have token limits.
4. Longer prompts generally require more tokens.

**Interview Answer:**

Tokens are the basic units of text processed by an LLM. They can represent complete words, parts of words, punctuation, or other text elements.

---

## 7. What is a Context Window?

A context window is the maximum amount of information, measured in tokens, that an AI model can process within a particular interaction.

In simple words, it is the model's working space for handling information.

### Example

Imagine an AI model has a context window of 10,000 tokens.

- Instructions: 2,000 tokens.
- Conversation: 5,000 tokens.
- Additional information: 3,000 tokens.

Total = 10,000 tokens.

### Why is it important?
- Helps AI process long conversations.
- Allows it to analyze large documents.
- Supports longer code inputs.
- Determines how much information can fit into one model request.

**Important:**

Context window is not the same as permanent memory.

**Interview Answer:**

A context window is the maximum number of tokens an LLM can process in a single interaction, including relevant input, conversation history, and generated output, depending on the model's architecture and limits.

---

## 8. What is a Multimodal AI Model?

A multimodal AI model is an AI model that can understand or process multiple types of data rather than only text.

### Different modalities
- Text
- Images
- Audio
- Video

### Example

Suppose you upload a picture of a Java programming question and ask:

"Explain this code."

A multimodal AI model can:
1. Process your image.
2. Recognize the code.
3. Understand your question.
4. Generate a text explanation.

### Examples
- GPT-4o
- Gemini
- Claude

**Interview Answer:**

A multimodal AI model is a model that can process and understand multiple types of data, such as text, images, audio, and video, and may generate outputs in multiple modalities.

---

## 9. Hallucinations in AI

AI hallucination happens when an AI model generates incorrect, misleading, or fabricated information while presenting it as if it were correct.

### Example

Question:

"Which Java method converts an integer into a String?"

Correct answer:

```java
String.valueOf(100);
```

Imagine AI responds:

```java
Integer.toStringValue(100);
```

This is an incorrect method presented as a valid answer.

That is an example of hallucination.

### Why do hallucinations happen?
1. Model may not have enough relevant information.
2. It predicts likely text rather than directly verifying every fact.
3. Prompt may be unclear.
4. Model may misunderstand the question.
5. Training data may contain incorrect information.

### How can we reduce hallucinations?
- Give clear and specific prompts.
- Verify important information.
- Use trusted sources.
- Ask for references.
- Test generated code before using it.

**Interview Answer:**

AI hallucination occurs when an AI model generates false, inaccurate, or fabricated information that may appear convincing. It can be reduced through better prompting, external verification, and reliable data sources.

---

## 10. Limitations of Generative AI

Generative AI is powerful, but it has several limitations.

| Limitation | Explanation |
|---|---|
| Hallucinations | Can generate incorrect information. |
| Bias | Can reflect biases present in training data. |
| Lack of real understanding | Produces outputs from learned patterns, not human-like understanding. |
| Outdated information | May not know recent events without updated information. |
| Privacy concerns | Sensitive information may be exposed if handled improperly. |
| Security risks | Can be misused to generate harmful content. |
| Inconsistency | May give different answers to the same question. |
| Dependence on data | Output quality depends partly on training and input data. |

### Real-world example

Imagine you use Generative AI to develop a Java application.

It might:
- Generate incorrect Java code.
- Suggest outdated libraries.
- Produce insecure code.
- Misunderstand your requirements.

Therefore, developers should always review and test AI-generated code.

**Interview Answer:**

The major limitations of Generative AI include hallucinations, bias, privacy concerns, outdated information, security risks, inconsistent outputs, and dependence on training data.

---

# PART 2: LARGE LANGUAGE MODEL (LLM) CONCEPTS

## 1. What is an LLM?

LLM stands for **Large Language Model**.

An LLM is an Artificial Intelligence model trained on a large amount of text data so that it can understand and generate human-like language.

### What can an LLM do?
- Answer questions.
- Generate text.
- Write programming code.
- Translate languages.
- Summarize documents.
- Explain technical concepts.

### Examples
- GPT – OpenAI
- Gemini – Google
- Claude – Anthropic
- Llama – Meta

**Interview Answer:**

An LLM is a Large Language Model trained on massive amounts of text data to understand, process, and generate human-like language.

---

## 2. How LLMs Are Trained (High-Level)

Training an LLM means teaching an AI model to recognize patterns in data so that it can generate useful responses.

### Main stages

1. Data Collection and Preparation
2. Model Training
3. Fine-tuning and Improvement
4. Deployment

### Step 1: Data Collection

The model is trained using large datasets containing text, code, books, articles, and other suitable information.

### Step 2: Data Preparation

The collected data is cleaned, filtered, and converted into tokens.

### Step 3: Model Training

The model learns patterns and relationships between tokens.

### Step 4: Fine-tuning

The model can receive additional training to improve its ability to follow instructions and perform particular tasks.

### Step 5: Deployment

The trained model is made available through applications such as ChatGPT.

**Interview Answer:**

LLMs are trained using large datasets. The data is prepared and tokenized, and the model learns language patterns during pre-training. It can then be fine-tuned to improve its performance before deployment.

---

## 3. Pre-training

Pre-training is the initial major training stage of an LLM.

During this stage, the model learns general language patterns from a huge amount of data.

### What does it learn?
- Grammar.
- Vocabulary.
- Sentence structure.
- Relationships between words.
- General knowledge patterns.
- Programming language patterns, if code is included in the training data.

### Example

Consider this sentence:

"Java is a popular programming ____."

The model learns that words such as "language" are likely to complete this sentence.

This is a simplified example of next-token prediction.

**Important:**

Pre-training does not mean the model memorizes every sentence. It learns statistical patterns and relationships from training data.

**Interview Answer:**

Pre-training is the initial training phase in which an LLM learns general language patterns, knowledge, and relationships from large amounts of data, commonly using next-token prediction.

---

## 4. Fine-tuning

Fine-tuning is the process of training an already pre-trained model further using additional, more specific data.

Its purpose is to improve the model's behavior for particular tasks or requirements.

### Example

Imagine you have a pre-trained LLM.

You want to use it for customer support.

You can fine-tune it using suitable customer-support examples so that it becomes better at:
- Answering customer questions.
- Following support guidelines.
- Responding professionally.
- Handling common customer issues.

### Pre-training vs Fine-tuning

| Pre-training | Fine-tuning |
|---|---|
| Initial training stage | Additional training stage |
| Uses large and broad datasets | Uses more specific datasets |
| Learns general patterns | Adapts behavior for specific tasks |
| Builds general capabilities | Improves specialized performance |

**Interview Answer:**

Fine-tuning is the process of further training a pre-trained model using a specific dataset to improve its performance on particular tasks or domains.

---

## 5. Inference

Inference means using an already-trained AI model to generate predictions or responses.

In simple words:

**Training = Teaching the model.**

**Inference = Using the trained model.**

### Example

You ask ChatGPT:

"What is polymorphism in Java?"

The model:
1. Receives your question.
2. Processes the input tokens.
3. Uses its learned parameters.
4. Predicts the next tokens.
5. Generates an answer.

This process of generating the answer is called inference.

### Training vs Inference

| Training | Inference |
|---|---|
| Teaches the model | Uses the trained model |
| Learns parameters | Uses learned parameters |
| Requires training data | Receives new input |
| Happens during model development | Happens when users interact with the model |

**Interview Answer:**

Inference is the process of using a trained AI model to generate predictions or outputs based on new input data.

---

## 6. Temperature

Temperature is a setting that controls how predictable or creative an LLM's responses are.

- Low temperature = More predictable answers.
- High temperature = More varied and creative answers.

Temperature commonly ranges from 0 to 2 in many LLM APIs, although supported ranges depend on the model.

### Example

Prompt:

"Suggest a name for my film production company."

**Low Temperature (0.2):**
- Film Studio
- Creative Films
- Motion Pictures

**High Temperature (1.5):**
- DreamFrame Studios
- Cinemagic Universe
- StoryVerse Productions

### When should we use it?

| Temperature | Suitable for |
|---|---|
| Low | Technical answers, factual tasks, code generation |
| Medium | General conversations |
| High | Creative writing, brainstorming, storytelling |

**Important:**

High temperature does not automatically mean better answers. It increases randomness, not intelligence or factual accuracy.

**Interview Answer:**

Temperature is a parameter that controls the randomness of an LLM's output. Lower values produce more predictable responses, while higher values produce more diverse and creative responses.

---

## 7. Top-P

Top-P is a sampling technique used to control which tokens an LLM can select when generating text.

It is also called **Nucleus Sampling**.

### Example

Suppose the model predicts the following next-token probabilities:

| Possible token | Probability |
|---|---:|
| Language | 50% |
| Framework | 25% |
| Platform | 15% |
| Software | 7% |
| Database | 3% |

Suppose Top-P = 0.75.

The model considers the smallest group of highest-probability tokens whose cumulative probability reaches at least 75%.

- Language = 50%
- Framework = 25%
- Total = 75%

So, the candidate group contains Language and Framework.

The model samples from that group after adjusting the probabilities.

### Temperature vs Top-P

| Temperature | Top-P |
|---|---|
| Controls randomness | Controls candidate token selection |
| Changes probability distribution | Filters tokens using cumulative probability |
| Lower value means more predictable | Lower value means a smaller candidate pool |

**Interview Answer:**

Top-P, also called nucleus sampling, is a text-generation technique that selects tokens from the smallest group of candidates whose cumulative probability reaches a specified threshold.

---

## 8. Context Window

A context window is the maximum number of tokens an LLM can process during an interaction.

It includes relevant information such as:
- System instructions.
- User prompts.
- Conversation history.
- Other supplied context.
- Space for generated responses.

### Example

Imagine a model has a context window of 100,000 tokens.

You provide:
- Instructions: 10,000 tokens.
- Conversation: 40,000 tokens.
- Documents: 30,000 tokens.

Total input = 80,000 tokens.

The remaining capacity must accommodate the generated response and any other context required by the model.

### Why is it important?
- Analyze longer documents.
- Process larger codebases.
- Handle longer conversations.
- Work with more reference information at once.

**Interview Answer:**

A context window is the maximum amount of token-based information an LLM can process in a particular interaction, including input and generated output.

---

## 9. System Prompt

A system prompt is an instruction that establishes how an AI assistant should behave and respond.

It defines:
- Role.
- Behavior.
- Rules.
- Response style.
- Restrictions.

### Example

Imagine you are developing an AI application for Java learners.

Your system prompt might be:

```text
You are a Java programming teacher.

Explain Java concepts in simple English.

Always provide examples and code when appropriate.

Focus on beginner-friendly explanations.
```

Now, whenever users ask questions, the AI should follow these instructions.

### Real-world applications

| AI Assistant | System Instruction |
|---|---|
| Java tutor | Teach Java programming |
| Customer support bot | Help customers resolve issues |
| Interview assistant | Conduct mock interviews |
| Writing assistant | Improve grammar and writing |

**Interview Answer:**

A system prompt is an instruction that defines an AI assistant's role, behavior, guidelines, and response style.

---

## 10. User Prompt

A user prompt is the input or instruction provided by the user to an AI model.

It tells the model what the user wants.

### Examples
- Explain Java inheritance.
- Write a Java program to reverse a string.
- Generate a professional email.
- Explain Spring Boot architecture.
- Summarize this document.

### Good Prompt vs Bad Prompt

| Bad Prompt | Good Prompt |
|---|---|
| Explain Java | Explain Java OOP concepts with examples |
| Write code | Write Java code to reverse a string |
| Teach me AI | Explain LLMs in simple English with examples |

A clear and specific prompt generally helps the model produce a more relevant response.

**Interview Answer:**

A user prompt is the input, question, or instruction provided by a user to an AI model to obtain a particular response or perform a task.

---

## 11. Assistant Response

An assistant response is the output generated by an AI assistant after processing the input and applicable instructions.

### Example

**User:**

Explain inheritance in Java.

**Assistant:**

Inheritance is an OOP concept in Java where one class acquires the properties and methods of another class.

It is implemented using the `extends` keyword.

### How does it happen?
1. User sends a prompt.
2. Model receives the input and applicable instructions.
3. Model processes the information.
4. It generates tokens.
5. Generated content becomes the assistant's response.

**Interview Answer:**

An assistant response is the content generated by an AI model in response to a user prompt while following applicable instructions and context.

---

## 12. Model Parameters

Model parameters are numerical values that an AI model learns during training.

These parameters help the model recognize patterns and relationships in data and generate predictions.

In simple words:

**Parameters are learned numerical values that help an AI model work.**

### What do they help the model learn?
- Relationships between words.
- Grammar.
- Sentence structures.
- Context.
- Language patterns.

These learned relationships are represented through numerical parameters.

### Examples
- 7 billion parameters.
- 70 billion parameters.
- Hundreds of billions of parameters.

A billion means 1,000 million.

Generally, a larger parameter count means the model has more learned numerical values, but it does not automatically mean it is better. Architecture, training data, and training quality also matter.

### Model Parameters vs API Parameters

| Model Parameters | API Parameters |
|---|---|
| Learned numerical values inside the model | Settings used to control model behavior |
| Learned during training | Supplied when configuring a request |
| Example: Model weights | Example: Temperature, Top-P, maximum output tokens |

**Interview Answer:**

Model parameters are the numerical values, such as weights and biases, learned during training that determine how an AI model processes input and generates output.

---

# PART 3: QUICK REVISION

## Generative AI – 10 Important Topics

| No. | Topic | Remember This |
|---:|---|---|
| 1 | Generative AI | Creates new content |
| 2 | Generative AI vs Traditional AI | Creation vs Prediction |
| 3 | LLMs | Large Language Models |
| 4 | How LLMs Generate Text | Next-token prediction |
| 5 | GPT | Generative Pre-trained Transformer |
| 6 | Tokens | Basic text-processing units |
| 7 | Context Window | Maximum token capacity |
| 8 | Multimodal AI | Processes multiple data types |
| 9 | Hallucinations | Generates false information |
| 10 | Limitations | Bias, errors, privacy, etc. |

## LLM Fundamentals – 12 Important Topics

| No. | Topic | Remember This |
|---:|---|---|
| 1 | LLM | Large Language Model |
| 2 | LLM Training | Teaching a model using data |
| 3 | Pre-training | Learning general patterns |
| 4 | Fine-tuning | Improving a trained model for specific tasks |
| 5 | Inference | Using a trained model |
| 6 | Temperature | Controls randomness |
| 7 | Top-P | Controls candidate token selection |
| 8 | Context Window | Maximum token capacity |
| 9 | System Prompt | Defines AI behavior |
| 10 | User Prompt | User's input |
| 11 | Assistant Response | AI's generated output |
| 12 | Model Parameters | Learned numerical values |

---

# PART 4: IMPORTANT DIFFERENCES FOR INTERVIEWS

### 1. Pre-training vs Fine-tuning

- Pre-training: General learning from large datasets.
- Fine-tuning: Additional training for specific tasks.

### 2. Training vs Inference

- Training: Teaching the model.
- Inference: Using the trained model.

### 3. Temperature vs Top-P

- Temperature: Controls randomness.
- Top-P: Controls candidate token selection.

### 4. System Prompt vs User Prompt

- System Prompt: Defines AI behavior.
- User Prompt: Contains the user's question or instruction.

### 5. Model Parameters vs API Parameters

- Model Parameters: Learned numerical weights.
- API Parameters: Configurable generation settings.

### 6. Context Window vs Memory

- Context Window: Current interaction capacity.
- Memory: Information that may be retained for future interactions.

---

# PART 5: WHAT TO LEARN NEXT

After understanding these fundamentals, the next topics to study are:

1. Transformers Architecture
2. Attention Mechanism
3. Self-Attention
4. Embeddings
5. Vector Databases
6. Prompt Engineering
7. RAG (Retrieval-Augmented Generation)
8. Fine-tuning Techniques
9. AI Agents

These concepts will help you move from basic LLM knowledge towards understanding how developers build real-world Generative AI applications.

---

**End of Notes – Generative AI & LLM Fundamentals**