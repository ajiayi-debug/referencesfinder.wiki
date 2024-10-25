# **Agentic Search Agent (Experimental for Now)**

As the number of useful papers returned depends heavily on the **accuracy of the keyword search**, I proposed an **agentic search agent** (currently in progress). 

### **How the Agentic Search System Works**  
In this system, there are two core components:  
1. **Evaluator Agent (GPT-4o)**  
2. **Keyword Generator Agent (GPT-4o)**  

The **Evaluator Agent** monitors the performance of the search by evaluating the **relevance of all retrieved papers for each statement**. If the keywords used in the search are found to be ineffective (based on the output confidence scores), the **Evaluator Agent** triggers the **Keyword Generator Agent** to **reformulate the keywords** for a better search in the next iteration. 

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