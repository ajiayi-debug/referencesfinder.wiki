# Finding new references

In order to update the main article, we need to find new references. To do that, we need to be able to scour the relevant sources to obtain new papers. This is where semantic scholar comes into play. 
## What is Semantic Scholar?

**Semantic Scholar** is an AI-powered academic search engine developed by the Allen Institute for AI (AI2). It provides access to millions of scholarly articles across various fields, including computer science, biology, medicine, and social sciences. The platform leverages advanced **natural language processing (NLP)** and **machine learning** techniques to extract relevant insights from research papers.

Unlike traditional search engines, Semantic Scholar offers powerful features such as:

- **Citation analysis**
- **Author influence metrics**
- **Personalized recommendations** based on the user’s research area

These features make it a valuable tool for researchers, students, and professionals seeking precise, impactful academic information.

---

## Why Use the Semantic Scholar API?

The **Semantic Scholar API** provides developers with programmatic access to the platform’s extensive database. This API allows querying for:

- **Papers and metadata**
- **Author information**
- **Citations and references**
- **Related work recommendations**

The API is ideal for automating research tasks such as:

- **Literature reviews**
- **Content updates**
- **Citation tracking**

Using the Semantic Scholar API streamlines workflows by eliminating manual searches, making it an essential tool for managing academic content efficiently.

## Process of searching for new papers

We use the following elements for querying new papers:
- **Reference article name** (name of the existing article)  
- **Reference text in main article** (statement from the article)  
- **Date** (year the existing article was published)

## **1. Generating Keywords**:  
   Using **GPT-4o**, we generate keywords from the reference text with a **Keyword Generator Agent** with this prompt (take note this agent is used in agentic search process):
```
   What are the keywords in terms of topics for the Text? Use the keywords to write keyword searches based on the keywords identified from the Text. Combine keywords if you think they relate to each other. 
   Output the keyword searches as a list of strings ONLY in the format: ['lactase activity restoration', 'lactase activity recovery', ...]
```

### **Prompt Method Used:**  
- **Few-shot Prompting:**  
  This prompt provides both **examples of input and expected output**, guiding the model in generating relevant keyword searches. This approach helps the model generalize the task more effectively to new inputs by learning from the provided example.

- **Structured Instruction Prompting:**  
  The prompt gives **clear instructions** on how to combine keywords and format the output as a list of strings. This ensures that the output is coherent and aligned with the intended use.


## **2. Querying the Semantic Scholar API**:
We pass the generated keywords, the reference article name, and the publication date to the Semantic Scholar API. The search is restricted to papers published in or after the year of the original article to avoid returning the same reference. The API returns metadata for relevant papers.

## **3. Downloading Papers**:
From the returned metadata, we download any papers that are freely accessible for further analysis.

# Choosing new references for updates

To determine if the new papers are suitable for updating the main article, we use a similar approach as with existing references by employing **semantic chunking**. However, given the higher volume of papers to process, I encountered API rate limits and implemented optimizations using parallel API calls via asyncio and threading.

# Chunking of new papers

The chunking process for new papers mirrors that of the existing references, ensuring consistency in data retrieval and storage.

### Issues faced with api
1) **Token Refresh Errors (401)**:

As the Azure OpenAI token refreshes every hour, I often faced token expiration issues during long-running processes. I resolved this by:
* Automatically refreshing the token before the hour mark.
* Pausing processes during token refresh to prevent errors.

2) **Long Processing Times**:

The entire chunking process could take up to six hours, leading to pauses or failures. To mitigate this, I:
* Ran the embedding process in batches.
* Leveraged asyncio for parallel execution to reduce waiting times. Even with these optimizations, this method is still significantly faster than manual human efforts.

3) **Rate Limit Errors (429)**:

Running multiple processes in parallel sometimes triggered rate limit errors. To handle this, I:
* Implemented try-catch blocks to catch exceptions.
* Retried the API calls after the recommended wait time, as indicated by the error message.

# Retrieving, Sieving, classifying and ranking chunks

We use a similar approach as with existing references by employing a **semi-agentic RAG system**. However, I also encountered API rate limits and implemented optimizations using parallel API calls via asyncio and threading due to GPT 4o being extensively used.

## Retriever, Siever, Classifier and Ranker agent (all in one solution through prompt engineering) 

**Retrieving and Sieving:**  All chunks are compared to the statement that cited their reference article and if they support or oppose the statement, they are retrieved (selected) and further sieving is done to remove noise in these chunks

**Classification:** For chunks that are retrieved and sieved, it will be classified based on whether it oppose or support the statement. This is done as there can be contradictory reference papers that can provide valuable insights and it can require statements to be edited

**Ranking:** In order to output the top 5 best retrieved and sieved chunks for each support/oppose classification, we will need to provide a confidence score on how much the retrieved and sieved chunk supports/oppose the statement. We note that citations of the respective papers may contain relevant information and get selected. However, since they will not really be used for referencing, we made sure their ranking is lower.

These steps are all done by **A** agent with the following prompt:
```
Compare the ‘Reference Article Text’ (which is a chunk of the reference article) to the ‘Text Referencing The Reference Article’ (which cites the reference article). Identify which parts of the ‘Reference Article Text’ are being cited, referenced, or opposed by the ‘Text Referencing The Reference Article.’ Additionally, assign a confidence score (0-100) to each comparison and place it in brackets next to ‘Support’ or ‘Oppose’ if any part of the text 'Support' or 'Oppose' the ‘Text Referencing The Reference Article’.

    By ‘citing’ or ‘referencing,’ we mean that the ‘Text Referencing The Reference Article’ refers to, aligns with, or supports the information, facts, or concepts in the ‘Reference Article Text.’ The match can be direct, paraphrased, or conceptually similar.

    By ‘opposing,’ we mean that the ‘Text Referencing The Reference Article’ provides a viewpoint or information that contradicts or challenges the information in the ‘Reference Article Text.’

    Guidelines:

        1.	For cited or referenced parts: Extract ALL relevant parts of the ‘Reference Article Text’ that are referenced. Start with ‘Support ([Confidence Score]):’.
        2.	For opposing parts: Extract ALL relevant parts of the ‘Reference Article Text’ that are opposed. Start with ‘Oppose ([Confidence Score]):’.
        3.	If no match exists, respond with ‘no’.
        4.  If the matched ‘Reference Article Text’ is a citation of the reference article (e.g aba citations, DOI, etc...), no matter the classification, give it a score lower than 70

    Example Outputs with Confidence Scores:

    Supporting Example:
    Input:
    'Reference Article Text: Bacterial fermentation of lactose produces gases like hydrogen, methane, and CO2, impacting GI function.'
    'Text Referencing The Reference Article: Fermentation of lactose in the gut leads to gas production, causing bloating.'
    Output:
    'Support (90): Bacterial fermentation of lactose produces gases like hydrogen, methane, and CO2, impacting GI function.'

    Supporting Example but is citation of the reference article:

    Input:  
    'Reference Article Text:Citation: Marabotto, E.; Ferone, D.;Sheijani, A.D.; Vera, L.; Ziola, S.;Savarino, E.; Bodini, G.; Furnari, M.;Zentilin, P.; Savarino, V.; et al.Prevalence of Lactose Intolerance inPatients with Hashimoto Thyroiditisand Impact on LT4 ReplacementDose.Nutrients 2022, 14, 3017.https://doi.org/10.3390/nu14153017Academic Editors:Elena Grasselliand Ilaria DemoriReceived: 31 May 2022Accepted: 15 July 2022Published: 22 July 2022Publisher’s Note:  
    'Text Referencing The Reference Article: A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.’

    Output:  
    'Support (60): Prevalence of Lactose Intolerance inPatients with Hashimoto Thyroiditisand Impact on LT4 ReplacementDose.'

    Opposing Example:
    Input:
    'Reference Article Text: “Lactose intolerance affects around 70 percent of the population.'
    'Text Referencing The Reference Article: “Recent studies indicate lactose intolerance affects a small proportion of the population.'
    Output:
    'Oppose (85): Lactose intolerance affects around 70 percent of the population.'

    Opposing Example but is citation of the reference article:

    Input:  
    'Reference Article Text: Nutr. 2015, 60, 131–141. [CrossRef] [PubMed]' 
    'Text Referencing The Reference Article: A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.'

    Output:  
    'Support (60): Nutr. 2015, 60, 131–141. [CrossRef] [PubMed].'

    Non-Matching Case:
    
    Input:
    'Reference Article Text: “Lactase persistence is common among Northern Europeans.'
    'Text Referencing The Reference Article: “Fermentation of lactose produces gas.'
    Output:
    'no'

    Output ONLY the extraction. (the quoted texts after Output: in examples shown).
```


#### **Prompt Method Used:**  
- **Few-shot Prompting**:  
  The prompt provides **examples** for both matching (support and oppose) and non-matching cases. This helps the model understand how to handle different situations.

- **In-context Learning**:  
  The model learns from the **examples and structure** provided, allowing it to generalize to new inputs with similar patterns of support or opposition.

---

### **How API Issues Were Solved for the Retriever-Siever-Classifier-Ranker Step**

#### **Overview of the Problem**  
The **retriever, siever, classifier, and ranker** operations were designed to function as **one integrated step** within a single prompt. This step performs chunk retrieval, filtering, classification (support/oppose), and ranking with **one API call** for each execution. However, intermittent API issues caused **401 authentication errors, timeouts, and occasional data inconsistencies**, impacting the workflow’s stability and accuracy.

Below are the challenges faced and the solutions implemented to ensure smooth execution for the **entire integrated step**.

---

#### **Challenges and Solutions**

##### **1. Handling Authentication Errors and Token Expiry Issues**  
**Issue:**  
- **401 errors** occurred inconsistently, even after refreshing tokens, causing the entire step to fail mid-process.

**Solution:**  
- **Automated Token Refresh Logic:** Implemented a mechanism to **refresh tokens proactively** before expiry. This ensures that each API call within the integrated step uses a valid token, avoiding mid-process authentication failures.
- **Backoff with Retry Mechanism:** Added an **exponential backoff and retry system** to manage rate limits gracefully. If the API returns a 401 or timeout, the system retries after a progressively longer delay, minimizing disruptions.

---

##### **2. Mitigating API Timeouts and Ensuring Step Completion**  
**Issue:**  
- Long-running requests caused **timeouts**, interrupting the integrated step and preventing complete processing.

**Solution:**  
- **Optimized Request Payload:** Reduced the size of input data sent in the API call to minimize processing time and lower the risk of timeouts.  
- **Non-blocking Retry Mechanism:** Implemented **non-blocking retries** to allow the step to continue smoothly in case of an API failure, without restarting the entire workflow.
- **Cache Integration for Resilience:** Introduced a **local cache** to store intermediate results from previous calls. If an API timeout occurs, the cached data is used to proceed without re-calling the API, ensuring the process completes successfully.

# Presentation
The final output will present the top 5 chunks of each support and oppose classification based on the confidence score given by the Retriever, Siever, Classifier and Ranker agent.

---
## Diagram of workflow

![image](https://github.com/user-attachments/assets/d4515711-cabb-4a10-b1d7-34388d299634)

