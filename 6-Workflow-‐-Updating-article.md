
# Ensuring Accuracy through User Input and Autonomy

To ensure the highest level of accuracy in article updates, users are given the autonomy to decide which returned articles should be included. While this process could be automated using intelligent agents, time constraints hindered the implementation of such an approach. Moreover, considering the limitations of Large Language Models (LLMs)—such as their tendency to hallucinate—expert user input provides an additional layer of reliability, ensuring trustworthy updates.

In this guide, I'll focus on specific steps that may be unclear, such as how summaries are generated or how the paper can be edited by simply clicking a few buttons.

---

## `/select`

![image](https://github.com/user-attachments/assets/4a2624c3-3b4d-459e-94fc-611bcb37b470)

### **Sentiment**
When chunks from each paper are retrieved, they are scored based on whether they oppose (oppose) or support (support) the query. This scoring determines the sentiment displayed on the page.

### **Summary**
The summary is generated using all chunks of the same sentiment retrieved by the paper's retriever. It evaluates how these chunks relate to the query. Additionally, a relevance score (relevant/irrelevant) is included to filter out irrelevant papers, ensuring only relevant information is displayed.

#### Prompt for Support Sentiment:
```plaintext
You are an expert summarizer and evaluator. Your role is to determine whether a single paper supports a specific statement based on its excerpts.

Instructions:
1. Summarize the key idea of all excerpts and highlight how they support the statement.
2. Include direct quotes from excerpts in square brackets [ ].
3. Provide a relevance assessment: Relevant, Irrelevant, or Oppose.

Output format: Summary followed by the relevance score in brackets.
```

**Prompt Method:** *Few-shot Prompting*  
This method uses examples of correct outputs (e.g., summaries for "Support" or "Oppose") to guide GPT-4o's response generation. By anchoring the model's behavior with detailed instructions and samples, the output aligns closely with the desired structure.

#### Prompt for Oppose Sentiment:
```plaintext
You are an expert summarizer and evaluator. Your role is to determine whether a single paper opposes a specific statement based on its excerpts.

Instructions:
1. Summarize the key idea of all excerpts and highlight how they contradict the statement.
2. Include direct quotes from excerpts in square brackets [ ].
3. Provide a relevance assessment: Relevant, Irrelevant, or Support.

Output format: Summary followed by the relevance score in brackets.
```

**Prompt Method:** *Few-shot Prompting*  
The inclusion of examples and detailed task instructions enables GPT-4o to accurately classify and summarize opposing sentiments.

### **Chunks**
All retrieved chunks are displayed, giving the user visibility into the raw data.

### **Sieved by GPT-4o**
Chunks undergo a filtering process where irrelevant information (noise) is removed, presenting the user with a cleaner, more focused set of data.

---

## `/udecide`

![image](https://github.com/user-attachments/assets/9fd66f1b-0214-4dca-9dea-d33ecb4a1ef2)
For more details, refer to the script [expert_decision.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/expert_decision.py)
### **Using GPT-4o to Edit the Paper**
After the user selects updates (e.g., replace, add, edit) and clicks **Finalize**, the chosen updates, along with the original text, are processed by GPT-4o.

#### Key Steps:
1. **Data Cleaning:**
   Data is cleaned using the `update_references()` function in [[expert_decision.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/expert_decision.py)](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/expert_decision.py). This includes adding/removing references and editing statements based on user choices.

2. **Statement and Citation Cleaning:**
   Cleaned data is used to update statements and citations with prompts tailored for formatting and accuracy.

#### Prompt for Citation Updates:
```plaintext
You are an advanced citation generator tasked with creating structured citations and references. Use the following document as your reference source:

----
{text}
----

The row is formatted as follows:
[Statement with Author and Year pair, Reference article names in a list]

Instructions:
1. If the row already contains the exact same citations and references as the document, repeat the output exactly.
2. If there are differences, generate new citations and references based on the row data.
3. Use the row data exclusively for creating citations and references.

Output format:
['Updated statement with citations', ['Reference 1', 'Reference 2']]
```

**Prompt Method:** *Structured Input-Output Prompting*  
This approach ensures that GPT-4o adheres strictly to the predefined format, maintaining consistent citation styles and accurate outputs.

#### Prompt for Statement Edits:
```plaintext
You are an advanced citation generator tasked with creating structured citations and references. Use the following document only as a style reference for formatting citations and references:

----
{text}
----

The row is formatted as follows:
Edits: A text.
References: A list of article names to be cited for the edits.

Instructions:
1. Use the row data exclusively for generating updated statements and references.
2. Do not extract content from the document.
3. Ensure proper formatting of citations and references.

Output format:
['Updated statement with citations', ['Reference 1', 'Reference 2']]
```

**Prompt Method:** *Structured Input-Output Prompting*  
By defining clear input-output rules, this method ensures that the model generates accurate and stylistically consistent updates.

---

## **Chunking and Updating**

### **Reference List Extraction**
The reference list is extracted using the following prompt:
```plaintext
You are a reference list locator. Extract the heading and all references exactly as they appear in the text.

----
{text}
----
```

**Prompt Method:** *Zero-shot Prompting*  
The task is straightforward, and no examples or additional context are provided to the model.

### **Reference List Editing**
The extracted reference list is updated using the following prompt:
```plaintext
You are a reference list editor. Edit the reference list by:
1. Removing references in the removal list.
2. Adding references in the addition list.

Instructions:
- Maintain the referencing style in the original list.
- Remove duplicates in the final list.
- Add new references to the end of the list if they don't already exist.

Input:
Reference list: {reference_list}
Reference removal list: {remove_list}
References addition list: {add_list}

Output format:
Reference list:
- [Updated references]
```

**Prompt Method:** *Structured Input-Output Prompting*  
This method ensures precise and structured updates to the reference list while adhering to style requirements.

---

## **/fileviewer**

![image](https://github.com/user-attachments/assets/01b70809-cb64-4dcc-9b36-e763f0ee4365)
Finally, the updated content, including references and citations, is delivered to the user in a `.txt` file, ensuring compatibility and ease of access.



