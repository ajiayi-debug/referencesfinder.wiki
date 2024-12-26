## **Reference Checking**

To validate a reference used in a citation, we must confirm that the statement (cited text) accurately represents the content (all/part of) of the referenced article. This requires retrieving semantically similar sections from the reference article and comparing them with the text in the citing article. After extensive experimentation, we identified a final workflow: **semi-agentic RAG (Retrieval Augmented Generation) with semantic chunking (Experiment 6)**. This method improves upon basic RAG by using a singular GPT 4o agent to retrieve and generate based on the decisions it makes based on the comparison between the statement and the retrieved chunks, making the retrieval process more context aware (compared to using cosine similarity) as well as save costs (using **a** agent instead of multiple agents to retrieve and generate).

Currently, users must provide reference articles (due to paywall restrictions), but we aim to explore AI-based retrieval solutions for future iterations.

---

## **Embedding**

To store multiple reference articles, their content must be embedded and stored in a vector database. We used **text-embedding-003-large** , a state-of-the-art embedding model from OpenAI known for its compatibility with other OpenAI tools. Chunking was required for embedding, as some articles exceeded the model’s token limit. 

The following experiments were conducted to determine the optimal chunking strategy.

---

## **Experiment 1: Chunking Only When Article Text Exceeds Token Limits**

In this approach, chunking was applied only when an article exceeded the token limit of **text-embedding-ada-003-large**, following guidelines from the [Azure OpenAI embedding tutorial](https://learn.microsoft.com/en-us/azure/ai-services/openai/tutorials/embeddings?tabs=python-new%2Ccommand-line&pivots=programming-language-python). (original embedding model used in the tutorial was **text-embedding-ada-002**

However, this method failed for the following reasons:
1. **Low Cosine Similarity:** The similarity scores between individual chunks and the corresponding statements were low, (<0.5) indicating that the chunks contained too much irrelevant information (noise). This is because a chunk will most likely have texts that are differing in semantic meaning since it is large (around 8190 tokens).
2. **Inaccurate Top Results:** Even the highest-scoring chunks did not match the semantic meaning of the statement (e.g., retrieving citation pages with no relevant content).
3. **Summarization Limitation:** Azure's tutorial relied on summaries for embedding, which is not suitable for our use case, as we need detailed comparisons between the main text and reference article.

Given these limitations, this workflow was deemed unsuitable.


## **Experiment 2: No Chunking or Embedding – Direct Processing with GPT-4o**

Given GPT-4o’s proficiency in extracting text, this experiment involved submitting the entire reference article along with the corresponding citation statement. The objective was for GPT-4o to identify sentences within the reference article that are most semantically similar to the text in the citing article.

The following prompt was used:

```
You are a reference fact checker. You check if the text contents can be found in the PDF. If yes, you highlight the information in the PDF.​
```

#### **Prompt Method Used:**  
- **Zero-shot Prompting**:  
  This prompt offers clear instructions to perform **fact checking on PDFs** without examples. It requires GPT-4o to identify and highlight relevant content directly within the PDF.



The results were promising, with GPT-4o accurately identifying semantically similar text. However, after expert review, some shortcomings emerged:
1. **Missed Information:** GPT-4o occasionally missed important details, limiting the completeness of the retrieved content.
2. **Context Limit Issue:** While GPT-4o can handle large inputs (up to approximately 300 pages), longer articles may still exceed its context limit. This indicates the need for chunking to manage large texts more effectively.

Thus, although this workflow showed potential, it requires further refinement to handle longer articles comprehensively. Moreover, this is an outdated workflow especially with the creation of RAG.

---

## **Experiment 3: Semantic Chunking and Retrieval Augmented Generation (RAG) with Cosine Similarity Retrieval**

To ensure meaningful retrieval, the chunks must be semantically cohesive—each chunk should convey a single idea. This was achieved using **semantic chunking**, which ensures higher accuracy in cosine similarity scoring between chunks and the corresponding statements. 

### **Semantic Chunking Methods Explored**
1. **[LangChain Semantic Chunker](https://python.langchain.com/v0.2/docs/how_to/semantic-chunker/#split-text):** Uses statistical methods for chunking based on token distribution.
2. **AI-based Chunking Tools:** These tools are not open-source.
3. **[Aurelio Labs Semantic Chunker](https://github.com/aurelio-labs/semantic-chunkers?tab=readme-ov-file):** An open-source, statistically-driven chunker that splits text based on cosine similarity thresholds between consecutive sentences.

As the second chunker was not available to me, I experimented with chunker 1 and 3 and decided to use chunker 3. 
**Note: I actually did write a script to test the two chunkers but I have since lost the script and will have to re-write it again in the near future if I have time. However, the results of the test did favour Aurelio Lab’s semantic chunker.**

#### **Why Aurelio Labs' Statistical Chunker Was Chosen**

After testing both **LangChain's Semantic Chunker (chunker 1)** and **Aurelio Labs' Statistical Chunker (chunker 3)**, the decision was made to proceed with **Aurelio Labs' Statistical Chunker** for the following reasons:

##### **1. Better Adaptability to Complex Research Papers**
- Research papers often contain **heterogeneous sections** (e.g., abstract, methods, results, discussions) with fragmented content.
- Aurelio's chunker dynamically adjusts **chunk boundaries** based on local similarity patterns, making it more effective at handling non-linear and diverse sections.

##### **2. Improved Performance for Statement Matching**
- Aurelio’s chunker produced **more practically relevant chunks** for matching statements in research papers.
- Its **threshold-based splitting** ensured higher precision in identifying the correct sections, especially in papers with complex or technical content.

##### **3. Robust Handling of Topic Shifts**
- LangChain’s chunker relies on **adjacency-based merging** of semantically similar sentences, which works best when content flows smoothly.
- Aurelio's chunker, however, handles **abrupt topic changes** better by adjusting chunk boundaries dynamically, making it ideal for scientific documents.

##### **4. Flexibility and Ease of Use**
- Aurelio Labs' statistical chunker required **minimal manual tuning**. It automatically determined optimal thresholds, reducing the need for customization and making the workflow more efficient.

##### **Conclusion**
While both LangChain and Aurelio Labs offer powerful chunking tools, the **statistical chunker from Aurelio Labs** proved to be more practical for the specific task of **chunking research papers** and **finding relevant sections that support statements**. Its ability to **handle content variability** and **adapt dynamically** made it the preferred choice for this project.


### **Challenges with Cosine Similarity Retrieval**
While cosine similarity was effective at filtering out irrelevant chunks, it fell short in ranking the relevant ones. Higher-ranked chunks did not always align best with the citation statement. For example:
- A chunk ranked higher based on cosine similarity might be less semantically relevant than a lower-ranked chunk.
<img width="800" alt="Screenshot 2024-10-24 at 2 31 05 PM" src="https://github.com/user-attachments/assets/9a5ec58a-e855-465b-a77d-a91d8d17fab0">
<img width="877" alt="Screenshot 2024-10-24 at 2 33 20 PM" src="https://github.com/user-attachments/assets/6ad6b11c-1218-4c01-95c1-f80e7326399e">
The rows of text chunks (chunked text from the reference article) of the above image are ranked descendingly based on how semantically similar it is to the text (statement that cites the reference article of these chunks). However, the cosine similarity scores do not follow the descending ranking.

This highlighted the need for **improvements in chunk ranking**. Despite these challenges, using cosine similarity as a filtering mechanism remains an effective strategy, but it should be combined with additional ranking techniques to enhance the workflow.

## **Experiment 4: Semantic Chunking and RAG with Cosine Similarity Retrieval and GPT-4o Re-Ranking**

**Script:**  
[cossim_retrieve_sieve.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/cossim_retrieve_sieve.py)

### **Overview**
Ranking chunks accurately is crucial to identify the top 3 most semantically relevant chunks for each citation statement. Cosine similarity alone is insufficient for ranking, as chunks with higher scores are not always the most meaningful. Therefore, we integrated **GPT-4o** to re-rank the retrieved chunks based on their semantic similarity to the citation statement. 

### **Experiment Findings**
After testing, we found that **GPT-4o’s re-ranking closely aligned with human evaluations**, significantly improving the ranking results. The following prompt was used for re-ranking:

```
You are a semantic ranker. You rank the list according to how semantically similar the text in the list is to the text for comparison. You output the rank of the list as a list of indexes ONLY like [0,2,3,4,5,1]. Make sure your max index is length of list - 1.
```
#### **Prompt Method Used:**  
- **Zero-shot Prompting**:  
  This is a **task-specific prompt without examples**. It directly instructs the model on what to do (rank by similarity and output the list of indexes). The model must infer the ranking logic based solely on the instructions.

- **Structured Instruction Prompting**:  
  The use of clear, structured instructions ensures the model understands how to process the input, avoiding ambiguity. 


GPT-4o also identified and down-ranked chunks that were not semantically relevant, even when their cosine similarity scores were deceptively high (due to repeated patterns in the text). After re-ranking, we selected the **top 3 most semantically similar chunks** for each citation statement, which were validated by expert review as a reliable workflow (currently under final vetting).

---

### **Experimental Workflow Overview**

<img width="629" alt="Screenshot 2024-10-25 at 12 37 46 PM" src="https://github.com/user-attachments/assets/9b8c6743-36c1-41c4-b995-c681f43f32ac">



1. **Semantic Chunking:** 
   - The reference article is divided into meaningful chunks, with each chunk consisting of text that are semantically coherent.
   
2. **Cosine Similarity Retrieval:** 
   - Cosine similarity between each chunk and the citation statement is calculated using **text-embedding-ada-003-large**. 
   - Chunks with similarity scores above 0.5 are selected (up to 10 chunks if available).

3. **GPT-4o Re-Ranking:** 
   - The retrieved chunks are re-ranked using GPT-4o based on their semantic similarity to the citation statement.

4. **Top 3 Chunks Selection:** 
   - After re-ranking, the top 3 most semantically similar chunks are selected for each citation statement.

5. **Output Compilation:** 
   - A final table is generated that includes the following:
     - **Reference article name**  
     - **Citation text from the main article**  
     - **Selected chunks**  
     - **Cosine similarity scores**  

This approach ensures that only the most relevant and semantically accurate content from the reference article is highlighted for potential updates or improvements to the main article.

## **Sample Output**

![Sample Output](https://github.com/user-attachments/assets/117624e5-f32c-46ff-b48b-65132a477c28)

### **Explanation of the Output**

The **`Reference identified by GPT-4o in chunk`** column was generated using the following prompt:

```
Extract the sentence or sentences in the abstract that is most semantically similiar to the reference.
```
#### **Prompt Method Used:**  
- **Zero-shot Prompting**:  
  This prompt gives clear, simple instructions with **no examples** provided. It relies on GPT-4o’s ability to understand the task without prior contextual input.


This column was intended to further refine the chunks by extracting specific sentences closely aligned with the citation statement, making the response more concise. However, we found that this pruning method caused important contextual details to be excluded from the final output, reducing the completeness of the answer. 

---

### **Purpose and Use of the Column**

1. **Double-Checking Semantic Similarity:**  
   - The column provided a summary of each chunk, helping to verify whether it was semantically aligned with the citation statement.  
   - If no semantically relevant information was found, it indicated a mismatch, revealing **discrepancies in cosine similarity ranking**.

2. **Filtering Non-Semantically Relevant Chunks:**  
   - Chunks identified as irrelevant (even if cosine similarity was >0.5) were typically ranked lower by GPT-4o during re-ranking. 
   - These chunks are **excluded from the final output** (only the top 3 ranked chunks are included).

---

### **Current Status of the Column**

Although useful for validation, the **`Reference identified by GPT-4o in chunk`** column was deemed unnecessary for the final workflow. It is **hidden in the final output** to avoid clutter. However, if you run the workflow yourself, this column will still be generated internally for quality control purposes.

## **Experiment 5: Subdocument Chunking and RAG with Cosine Similarity Retrieval and GPT-4o Re-Ranking**

**Script:**  
[subdocument_test.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/subdocument_test.py)

### **What is Subdocument Chunking?**
Subdocument chunking involves breaking down large texts, such as articles or reports, into smaller, more manageable segments. The summaries of these segments are generated, and only those summaries that are relevant to the query are retrieved, which only the chunks of these pages of these summaries are retrieved. This approach aims to improve retrieval accuracy while reducing computational overhead by eliminating redundant content.

<img width="660" alt="Screenshot 2024-10-24 at 3 52 13 PM" src="https://github.com/user-attachments/assets/3e6a9620-9156-44e0-801b-214dd221e040">
<img width="387" alt="Screenshot 2024-10-24 at 3 52 26 PM" src="https://github.com/user-attachments/assets/666e9a4a-2765-4ccc-8061-438d5ca46dd6">

---

### **Implementation**
For this experiment:
1. **Page-Level Splitting:**  
   - The reference articles were split by pages, assuming that paragraphs on a single page are semantically cohesive. A summary is then generated for each page.
   
2. **Semantic Chunking by Page:**  
   - Each page was processed using the **semantic chunking workflow** from Experiment 4.

3. **Cosine Similarity Retrieval and GPT-4o Re-Ranking:**  
   - After semantic chunking, gpt 4o selects the summary that has information that supports the statement. Then, cosine similarity retrieval and GPT-4o re-ranking were applied to each page-based chunk, following the same steps as in Experiment 4.

---

### **Findings**
To save time, this experiment was conducted with a **sample statement and a sample reference article**. The results showed **no significant improvement in accuracy** compared to the standard semantic chunking approach used in Experiment 4. Key observations include:
- **No Benefit in Accuracy:**  
  The page-level splitting did not enhance the retrieval process.
- **Minimal Computational Overhead:**  
  Running the workflow without subdocument chunking was not resource-intensive, as cosine similarity comparisons were computationally manageable.
- **Redundancy in Process:**  
  The additional step of subdocument chunking did not yield better results and added unnecessary complexity.
<img width="853" alt="Screenshot 2024-10-24 at 3 54 24 PM" src="https://github.com/user-attachments/assets/0d8c3f30-c4d1-4b9a-923c-fe0143a07034">

---

### **Conclusion**
Subdocument chunking, while theoretically useful, proved to be **unnecessary** for this workflow. There was no improvement in the workflow as discussed in experiment 4 in terms of accuracy and time.

(As of 12/12/2024, I would like to say the conclusion is inconclusive as the the text splitting could have been tuned for better accuracy in terms of splitting by paragraph instead of page (More detailed summary, though this could lead to context loss due to connection between paragraphs disappearing.) However, due to a lack of time, I was unable to run more experiments on this method.)

## **Experiment 6: Semantic Chunking with Semi-Agentic RAG and Ranking (Current workflow)**

Follow the steps in the [README](https://github.com/ajiayi-debug/referencesfinder) to implement this method (with a built in frontend).

---

### **What is Agentic RAG?**
**Agentic Retrieval-Augmented Generation (RAG)** refers to an enhanced version of RAG systems capable of autonomous operation. These systems can:
- Retrieve information dynamically
- Interact with APIs
- Refine responses iteratively based on user needs

In contrast to **traditional RAG**, which retrieves static chunks to enhance responses, **agentic RAG systems** incorporate decision-making capabilities, allowing the model to adaptively manage retrieval processes.

---

### **Method Exploration**
I explored the implementation of **Langchain Agentic RAG** using this [tutorial](https://langchain-ai.github.io/langgraph/tutorials/rag/langgraph_agentic_rag/#graph) and converted the example from `.ipynb` to `.py` [here](https://github.com/ajiayi-debug/agentic_RAG_langchain_python). This approach was ultimately unsuitable for our use case, as it relied on query rewriting, which conflicted with our requirement for the statement to remain exact. Query rewriting risked altering the original phrasing and potentially introducing subtle changes in meaning, which was unacceptable given the importance of preserving the precise intent and wording of the statement. Additionally, our fine-tuned prompt was designed specifically to retrieve relevant passages without modification (though we further modify by removing noise, we still need an exact initial match); introducing query rewriting risked ‘prompt drift,’ which could reduce retrieval effectiveness. To address this, we chose a semi-agentic setup that retains the original prompt, focusing purely on fetching reference content in its closest form. This approach ensures that the retrieval remains consistent with the citation statements, preserving alignment and meeting the exact retrieval goals of our project.

---

### **Custom Semi-Agentic RAG Architecture**
To meet the specific needs of this project, I developed a **custom semi-agentic architecture**. 

1. **Agent Components:**
   - **Retriever:** Gathers relevant chunks based on semantic similarity.
   - **Siever:** Filters out noisy chunks that do not support or align with the citation statement.
   - **Ranker:** Ranks the relevant chunks using confidence scoring to ensure the top 5 are returned.

2. **Decision-Making Abilities:**  
   - The agent decides which chunks meet the criteria to be retained (i.e., retrieving chunks that contain relevant information).
   - While the system lacks iterative response refinement (unnecessary for our use case), it provides **accurate retrieval and classification** of chunks based on their alignment with the original statements.

3. **Noise Removal:**  
   - The agent **removes noise** by filtering out chunks that do not add value in supporting or opposing the statement, ensuring that only relevant information is returned.

4. **Confidence Scoring:**
   - The agent ranks the chunks using a **confidence score**, with specific attention paid to citations of the respective papers to ensure their scoring is lower to prevent outputs of citations

---

### **Why Use a Semi-Agentic Approach?**
The **semi-agentic RAG** fulfills the decision-making aspect of agentic systems without unnecessary complexity. It provides:
- **Focused retrieval:** Retrieves chunks relevant to each statement without modifying queries.
- **Efficient ranking:** Ensures ranking metrics is fixed for consistent results
- **Avoidance of off-track responses:** By using a fixed prompt, it ensures that established parameters (instructions) remain unchanged, preventing the LLM from producing undesirable outputs that can result from prompt adjustments in a feedback loop.

This custom workflow aligns with the needs of the project by preserving the integrity of original statements and improving retrieval precision.

The prompt used:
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
    'Text Referencing The Reference Article: A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not 
    reliable indices for the diagnosis of lactose intolerance.'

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
  This prompt provides **examples** (matching and non-matching cases) to demonstrate expected behavior to the model. It helps GPT-4o generalize to new scenarios by learning the task’s complexity from those examples.

- **In-context Learning**:  
  The model learns the pattern of **semantic comparison and extraction** based on examples provided in the prompt. This enables better performance in matching citations to references based on conceptual similarity.



### Findings

Given GPT-4’s superior contextual understanding compared to cosine similarity, the retrieved chunks are of significantly higher quality in terms of semantic alignment with the statements. Additionally, the ranking process yields more accurate results, as demonstrated in previous experiments. Thus, I have chosen to adopt this method.

### Conclusion

While this semi-agentic approach is more computationally demanding, it offers notably higher accuracy by effectively distinguishing between noise and text that supports each statement. This leads to improved retrieval quality and relevance.

### Diagram of workflow 
![image](https://github.com/user-attachments/assets/9c5bfcef-7fec-4a52-8457-1a2e177552e8)

## **Checking Existing Reference Articles for Retractions or Corrections**

Since articles may be retracted or corrected after publication, it is essential to verify the status of references used. We use the **Crossref API** to automate this process, ensuring that all references remain valid and up-to-date.

---
### What is Crossref API?

The **Crossref API** is a service provided by Crossref, a nonprofit organization that collects and maintains metadata for scholarly publications, including **Digital Object Identifiers (DOIs)**. This API allows users to retrieve detailed metadata about research articles, such as:

- **DOI information**
- **Publication dates**
- **Authors and affiliations**
- **Journal information**

---

### Why Use the Crossref API?

In our workflow, the **Crossref API** plays a critical role by ensuring that all references in our content remain **accurate and up-to-date**. It allows us to:

- **Verify existing DOIs** to check if referenced papers have been corrected, retracted, or updated.  
- **Ensure reference quality** by cross-checking metadata directly from the source.  

By using the Crossref API, we ensure that the articles we update are **scientifically reliable**, which reduces the time and cost of manual reference checks and aligns with FrieslandCampina’s standards of accuracy.

### **How the Crossref API Works**
The **Crossref API** provides detailed metadata about academic publications, including:
- **Retraction notices**  
- **Correction updates**  
- **DOI metadata**

By querying this API, we can determine if any referenced articles have been retracted or corrected.

---

### **Implementation Steps**
1. **Extract DOI from Reference List:**  
   Each reference must have a DOI (Digital Object Identifier) to query the Crossref API. 

2. **API Query:**  
   For each DOI, the following request is made:


```
https://api.crossref.org/works/{DOI}
```


3. **Check for Retractions or Corrections:**  
- **Retracted:** The API response will indicate if the article is retracted.
- **Corrected:** Any updates or corrections will be listed in the metadata.

4. **Automated Alerts:**  
- If a reference is flagged as retracted or corrected, it is recorded in a **CSV output** for further review.  
- The flag is only critical if no new references are found in the next stage of the workflow to replace the affected reference.  
- If replacement references are unavailable, **manual effort** will be required to adjust the associated statement in the final step of the workflow.

---

### **Handling Missing or Non-DOI References**
If a reference lacks a DOI, the **Crossref API** cannot provide results. In such cases:
- **The reference is skipped**, and the user must manually search for retraction or correction notices.  
- Manual intervention is rarely needed, as most academic references include DOIs.

---

### **Benefits of Automated Reference Checks**
- **Time-saving:** Automates the detection of retracted or corrected references, reducing manual checks.
- **Accuracy:** Ensures that only valid, up-to-date references are used.
- **Proactive Alerts:** Flags invalid references, allowing timely replacements or edits.

By integrating the Crossref API, we streamline the reference validation process and minimize the risk of citing retracted or corrected sources.
