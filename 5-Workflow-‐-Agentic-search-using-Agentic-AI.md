# Agentic Search Agent

To improve the **accuracy of keyword search and relevance of returned papers**, I developed an **agentic search agent** that autonomously refines keyword searches based on iterative feedback, ensuring more precise and relevant results.

---

## What is Agentic AI?

**Agentic AI** refers to systems capable of **independent decision-making** and **goal-directed actions** based on real-time feedback. Unlike traditional AI that relies on predefined instructions, **agentic AI adapts dynamically to improve performance with minimal human intervention**.

### Core Attributes of Agentic AI

1. **Autonomous Decision-Making**: Acts independently, adjusting actions based on observed outcomes.
2. **Goal-Driven Behavior**: Continuously refines processes (e.g., keyword searches) to meet objectives.
3. **Adaptability and Self-Improvement**: Learns from errors, iteratively improving task performance.
4. **Collaborative Agents**: Works alongside other agents to streamline complex workflows.
5. **Minimal Human Involvement**: Operates independently, involving humans only for critical decisions.

---

## How the Agentic Search System Works  

This system uses four core components:  
1. **Evaluator Agent**  
2. **Keyword Generator Agent**  
3. **Paper Search and Evaluation**: Searches for new papers and assesses them, following the workflow [outlined here](https://github.com/ajiayi-debug/referencesfinder/wiki/4-Workflow-%E2%80%90-Finding-and-choosing-new-references-for-updates).
4. **Iterative Refinement Loop**: Repeats steps 1-3 if new papers found are unsatisfactory (limited to 3 loops to prevent infinite cycles).

---

## Agentic Search Agents (Steps 1 and 2)

The **Evaluator Agent** assesses the relevance of retrieved papers based on their alignment with a given query. If results are unsatisfactory, it signals the **Keyword Generator Agent** to revise the search terms, improving accuracy iteratively.

### Diagram of Agent Interactions

![Diagram of Agent Interactions](https://github.com/user-attachments/assets/1d07ebb2-ff8a-40a0-a931-22c0e73a207f)

### Workflow of Agent Interactions

1. **Threshold Check**  
   - The **Retriever-Siever-Classifier-Ranker agent** retrieves papers and assigns a **confidence score** to each based on relevance and sentiment (positive/negative). Top 5 chunks for each statement and sentiment are selected. If no chunk within the "Support" classification for **a statement** exceeds the threshold (pre-set to 70/100, but is adjustable by the user), or if no relevant papers are found, or if all papers found have negative sentiments (not a single chunk with positive sentiment), the **Evaluator Agent** is triggered.

2. **Prompt Refinement by Evaluator Agent**  
   - The Evaluator refines the **Keyword Generator’s prompt** to produce more precise keywords. It outputs a new, optimized prompt that instructs the Keyword Generator to generate more relevant search terms.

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

#### **Prompt Method Used:**  
- **Meta-Prompting (Self-Reflective Prompting):**  
  This prompt method involves directing the AI to **evaluate and improve upon a previous prompt**. By providing the old prompt and asking the model to enhance it, the AI reflects on areas that need improvement, such as clarity, specificity, and alignment with the task’s objective, leading to a refined and more effective prompt.

- **Goal-Driven Optimization Prompting:**  
  The prompt includes **specific goals and guidelines** that the new prompt should achieve, such as focusing on nouns and central concepts. These instructions ensure that the output aligns closely with the task’s objectives and captures the essence of the statements effectively.

- **Structured Instruction Prompting:**  
  The prompt offers **detailed, step-by-step guidance** for creating the new prompt, such as excluding generic words, ensuring uniqueness, and structuring keywords in a readable format. This structured approach helps the AI produce output that is both precise and aligned with the desired format and tone.

## Paper Search, Evaluation, and Iterative Loop (Steps 3 and 4)

This step follows the same [workflow](https://github.com/ajiayi-debug/referencesfinder/wiki/4-Workflow-%E2%80%90-Finding-and-choosing-new-references-for-updates) but applies only to newly found papers (not all existing papers). The relevant data from these new papers—specifically, the top 5 sieved chunks for each statement—is added to the database of top sieved chunks. The **Evaluator Agent** then assesses the combined results (from both new and initial papers).

If the evaluation confirms that sieved chunks meet the relevance threshold for all statements, the loop ends. If not, the process repeats, with a maximum of three iterations to prevent infinite loops and to account for cases where certain statements may not have updatable references.


# **Overall Workflow (Agentic Loop)**

![Overall Workflow (Agentic Loop)](https://github.com/user-attachments/assets/233603ac-8a25-4e1b-b445-75a2e3ca71f3)







