# Agentic Search Agent

To improve the **accuracy of keyword search and relevance of returned papers**, I developed an **agentic search agent** that autonomously refines keyword searches based on iterative feedback, ensuring more precise and relevant results.

---

## What is Agentic AI?

**Agentic AI** refers to systems capable of **independent decision-making** and **goal-directed actions** based on real-time feedback. Unlike traditional AI that relies on predefined instructions, **agentic AI adapts dynamically to improve performance with minimal human intervention**.

### Core Attributes of Agentic AI:

1. **Autonomous Decision-Making:** Acts independently, adjusting actions based on observed outcomes.
2. **Goal-Driven Behavior:** Continuously refines processes (e.g., keyword searches) to meet objectives.
3. **Adaptability and Self-Improvement:** Learns from errors, iteratively improving task performance.
4. **Collaborative Agents:** Works alongside other agents to streamline complex workflows.
5. **Minimal Human Involvement:** Operates independently, involving humans only for critical decisions.

---

## How the Agentic Search Agent Works  

This system uses three core components:  
1. **Evaluator Agent**  
2. **Keyword Generator Agent**  
3. **Searching for new papers (same workflow as previous step)
The **Evaluator Agent** assesses the relevance of retrieved papers, based on their alignment with a given query. If results are unsatisfactory, it signals the **Keyword Generator Agent** to revise the search terms, improving accuracy iteratively.

### Diagram of agent interactions

![image](https://github.com/user-attachments/assets/1d07ebb2-ff8a-40a0-a931-22c0e73a207f)


### Workflow of agent interactions

1. **Threshold Check:**  

When the **Retriever-Siever-Classifier-Ranker agent** retrieves papers, it assigns a **confidence score** to each based on relevance based on sentiment (positive/negative). These confidence scores are then used to get the top 5 sieved chunks for each statement for each paper for each sentiment. If no results exceed a set threshold (e.g., 70/100) for "Support" classification for all papers of a statement or if no relevant papers are found for a statement, the **Evaluator Agent** is triggered.

2. **Prompt Refinement by Evaluator Agent:**  

The Evaluator refines the **Keyword Generator’s prompt** to produce more precise keywords. It outputs a new, optimized prompt that instructs the Keyword Generator to generate more relevant search terms.

### Evaluator Agent’s Prompt for Keyword Generator

```
You are an advanced prompt-tuning agent. Your task is to craft a new, improved prompt to extract precise and meaningful keywords from text-based statements. Below is the old prompt I used, which did not perform well:
OLD_PROMPT:
{old_prompt}
Your new prompt should outperform the old one by being clearer, more specific, and more aligned with the task objective. Focus on improving the clarity and specificity, reducing ambiguity, and ensuring that the extracted keywords are concise and representative of the key concepts. Include any necessary constraints, instructions, or formatting rules to improve the output.

Here are guidelines for the new prompt:

1.	Goal: The new prompt should ensure keywords capture the essence of the statements, focusing on nouns, named entities, and concepts central to the 
        meaning.
2.	Style/Tone: Make it precise and instruction-driven.
3.	Constraints: If helpful, specify the number of keywords, exclude generic words, and ensure uniqueness in the results.
4.	Output Format: Ensure the keywords are listed or returned in a readable and structured format.

Your task: Generate the new improved prompt with these improvements in mind. The new prompt should replace or build upon the old one. ONLY OUTPUT THE NEWLY GENERATED PROMPT AND NOTHING ELSE
```




