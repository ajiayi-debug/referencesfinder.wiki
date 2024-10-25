# Agentic search agent (experimental for now)
As the number of useful papers returned depends on how accurate the keyword search is, I suggested an agentic search agent (in progress). In this system, there will be an evaluator (GPT 4o) and a Keyword Generator (GPT 4o). 

## **How it Works**

1) **Threshold Check for Retriever-Siever-Classifier-Ranker Agent:**  
   - If the **top output** from the **Retriever, Siever, Classifier, and Ranker agent** has a **confidence score below 70 out of 100** (you can tune this) for the **'Support' classification** across all retrieved papers for a given statement:  
     - This means **none of the chunks** from the retrieved papers achieved a **support confidence score above 70** (you can tune this), indicating that the **papers selected were poorly matched** to the statement due to **ineffective keyword searches**.  
   **OR**  
   - If **no relevant papers** were found for the statement,  

   the **Evaluator Agent** is triggered.

2) **Evaluator Agent Re-formulating the Keyword Generator Prompt:**  
   - The **Evaluator Agent** takes the original prompt used by the **Keyword Generator agent** and **re-formulates it** to generate **more accurate and precise keywords**.  
   - These **new keywords** improve the quality of the search, leading to the retrieval of **better-matched papers** in the next iteration.