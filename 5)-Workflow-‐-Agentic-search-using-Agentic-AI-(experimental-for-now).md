# **Agentic Search Agent (Experimental for Now)**

As the number of useful papers returned depends heavily on the **accuracy of the keyword search**, I proposed an **agentic search agent** (currently in progress). 

---

## **What is Agentic AI?**

**Agentic AI** refers to artificial intelligence systems that can **autonomously act and make decisions** based on goals, contexts, and feedback from their environment. Unlike traditional AI models that rely on direct instructions from users or predefined rules, **agentic AI systems are capable of adapting, learning, and executing tasks independently** with minimal human intervention.

### **Key Characteristics of Agentic AI:**

1. **Autonomous Decision-Making:**  
   - Agentic AI systems can decide what actions to take based on the **current context** and **observed outcomes**, rather than waiting for step-by-step instructions from humans.

2. **Goal-Driven Behavior:**  
   - They are designed to **pursue specific objectives**, such as retrieving relevant information, refining searches, or optimizing results. The system continuously works toward improving outcomes aligned with these goals.

3. **Adaptability and Self-Improvement:**  
   - Agentic AI learns from feedback, errors, or failed attempts, and **adjusts its actions dynamically** to improve performance in future iterations (e.g., refining keyword searches after evaluating poor results).

4. **Collaboration Between Multiple Agents:**  
   - In complex workflows, multiple agents can **communicate and delegate tasks** to each other, ensuring efficient task completion through division of labor (e.g., one agent generates keywords, another evaluates search results).

5. **Minimal Human Intervention:**  
   - These systems operate **independently** and only require human involvement when absolutely necessary (e.g., resolving edge cases or handling ambiguous scenarios).

---

## **How the Agentic Search System Works**  
In this system, there are two core components:  
1. **Evaluator Agent (GPT-4o)**  
2. **Keyword Generator Agent (GPT-4o)**  

The **Evaluator Agent** monitors the performance of the search by evaluating the **relevance of retrieved papers**. If the keywords used in the search are found to be ineffective (based on the output confidence scores), the **Evaluator Agent** triggers the **Keyword Generator Agent** to **reformulate the keywords** for a better search in the next iteration. 

This iterative process ensures that more **accurate and relevant papers** are retrieved over time by continuously **refining the keyword searches**.

---

## **Evaluator and Keyword Generator Workflow**

1) **Threshold Check for Retriever-Siever-Classifier-Ranker Agent:**  
   - If the **top output** from the **Retriever, Siever, Classifier, and Ranker agent** has a **confidence score below 70 out of 100** (this threshold is adjustable) for the **'Support' classification** across all retrieved papers for a given statement:  
     - This means **none of the chunks** from the retrieved papers achieved a **support confidence score above 70**, indicating that the **papers selected were poorly matched** to the statement due to **ineffective keyword searches**.  
   **OR**  
   - If **no relevant papers** were found for the statement,  

   the **Evaluator Agent** is triggered.

2) **Evaluator Agent Re-formulating the Keyword Generator Prompt:**  
   - The **Evaluator Agent** takes the original prompt used by the **Keyword Generator agent** and **re-formulates it** to generate **more accurate and precise keywords**.  
   - These **new keywords** improve the quality of the search, leading to the retrieval of **better-matched papers** in the next iteration.

