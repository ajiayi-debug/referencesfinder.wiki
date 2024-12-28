## **Finding Text (statements) that Cites References and Reference Titles in the Main Article**

To update the article’s references, it is essential to locate both the **cited text** within the main article and the **corresponding reference titles**. This is achieved by parsing the document into a **Large Language Model (LLM)**, prompting it to identify the text that cites the references and extract the relevant reference details. We used this method instead of RAG as the current RAG methods leads to loss in continuity in documents and may not accurately associate the cited text with the corresponding reference titles. The issue arises because Retrieval-Augmented Generation (RAG) typically focuses on fetching relevant chunks of information without maintaining the document's narrative flow or its intricate relationships between citations and references. This limitation is particularly problematic in structured documents, such as academic articles, where precise correspondence between in-text citations and references is critical. Moreover, as most articles written were rather short (maximum of 10 pages), context length will not exceed for their use case.

### **Large Language Model Used and Rationale**
We used **GPT-4o** due to its:
- **State-of-the-art capabilities**.
- **Lower token cost** compared to previous GPT-4 versions.
- **Ease of deployment** for real-world applications.

### **Experiments in Retrieving Citations and Text**

As the main article is provided in PDF format, **pre-processing** was required to convert the text to a `.txt` file. Images were not saved, as each was accompanied by a descriptive caption, rendering storage unnecessary (though **future support for images** may be added). Since the articles are typically short, **chunking and embedding** were not needed, as they fall within GPT-4o's context length.

#### **Experiment 1: Normal extraction**

**Initial Tests** with prompt engineering demonstrated GPT-4o’s effectiveness in extracting citations and identifying referencing issues (e.g., unused citations and grammar mistakes). An example prompt used during testing:

````
You are in charge of updating PDFs for the company. In the following text, what are the references in the text? List out the full references. Then, list out the full texts that references these references according to page number. Make sure to state any mistakes in the referencing such as duplicate referencing or unused referencing.
````

This prompt successfully extracted both **citations and statements** and identified errors, validating GPT-4o as a capable tool for text identification.

To automate this process, a refined prompt was created to ensure **consistent and code-friendly outputs**. The following prompt (as of 23/10/2024) was used:

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````

**Prompt Method Used:**  
**Zero-shot Prompting:**  
This prompt provides a clear, single instruction without examples, asking GPT 4o to extract specific details (full texts, article names, publication years, and authors) from the given text and structure the output in the specified format.

This format provides a **structured list of lists**, containing:
1. **Statements** citing the references.
2. **Reference article titles**.
3. **Year of publication**.
4. **Authors** of the reference articles.

This structured output enables further processing by:
- **Locating and chunking reference articles** for comparison with the cited **statements**.
- **Using GPT-4o** as a retriever and siever to identify matching text chunks and remove irrelevant content.
- **Retrieving publication years and authors** to search for new papers beyond the **publication year** of the existing references.
- **Cross-referencing corrections or retractions** for any cited reference articles using extracted **statements**

**However**, I discovered that multiple iterations of the workflow leads to one statement and citation missing in the extraction in certain cases despite setting the temperature to 0. To tackle this, I worked on the next few experiment in a bid to increase accuracy of extractions.

### **Experiment 2: Agentic extraction**

Inspired by my **Agentic Search** system, I tried to create a similar workflow for extraction. In short, the system iteratively improves the **extractor agent** prompt in a bid to get better extraction outputs till we get a final, correct output.

#### **Diagram of workflow**

![image](https://github.com/user-attachments/assets/96888a9d-85e2-4bc9-b1f0-98e4bf592f08)

 
1) An **evaluator agent** will check if the extraction (extraction of statements, citations and references) was accurate with the initial prompt in the **extractor agent**. If it is, the system will return the extracted statements, citations and references and the **loop ends**. Else, it will trigger the **prompt agent**. Firstly, it will check the **prompt database** for previous effective prompts. If there are, it will choose the best effective prompt in reference to the prompt used by the **extractor agent** to output the poor results. Else, it will **generate** a new prompt in reference to the prompt used by the **extractor agent** to output the poor results. This prompt (either chosen from **prompt database** or **generated**) will then become the **new prompt**

**Extractor agent initial prompt:**

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````

**Evaluator agent prompt:**

````
Your task is to validate whether the provided output meets the requirements for extracting references from the given text. The goal is to ensure that all full texts of each reference (can be multiple sentences), the name of the referenced article, the year of publication, and the author(s) of the articles are accurately included in the output.
    1.Completeness:

        A reference must be included in the output only if all four components are present:
            - The full text referencing the citation in the text.
            - The title of the referenced article.
            - The year of publication.
            - The author(s) of the article.
        If any of these components is missing, exclude the reference from the output.
        Specific Scenarios:
            - If a reference is mentioned in the text but no associated full text is found, it is acceptable to exclude it from the output.
            - If a full text cites a reference but the reference is not included in the reference list, it is acceptable to exclude it from the output.
    2. Handling Multiple Citations:

        If a full text cites multiple references, it must be repeated in the output for each citation.
        If the same reference is cited in multiple places in the text, it must appear in the output once per occurrence.
    3. Format:

        The output must strictly follow this format:
        [['Full text referencing the citation.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...]
    4. Exclusions:

        Exclude references missing any of the required components.
        Exclude unused references (i.e., those not explicitly cited in the text).
        Exclude references that are incomplete in the reference list.
    
    Expected Validation Output:
        Y: If both completeness and format requirements are met.
        N: If something is not met

    ONLY OUTPUT 'Y' OR 'N'

    **Output:**  
    {output}  

    **Text:**  
    {text}  
````

**Prompt Method Used:**
**Validation Prompting:**
This prompt provides explicit criteria for evaluating the completeness and correctness of an output against specific requirements. It uses GPT-4o to validate extracted references and produce a binary result ("Y" or "N") without relying on examples.

**Prompt agent prompt(s):**

Choosing best effective prompt:
````
You are a specialized evaluator agent tasked with selecting the best prompt for extracting Fall full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles from a text. Your job is to review a list of prompts and choose the one most aligned with the following criteria:

    Here are guidelines for the selecting the best prompt:

        1. **Clarity and Specificity:** The prompt should clearly instruct the model to extract relevant statements, citations and references. Look for any elements that remove ambiguity and make the instructions straightforward.
        
        2. **Accurate statement, citation and reference Focus:** Ensure the prompt guides the model to accurately extract all statements, citations and references accurately.

        3. **Constraints and Instructions:** The prompt should, where useful, include constraints on extraction accuracy and depth, discourage excessive extraction.

        4. **Format Requirements:** The selected prompt should direct the output to be structured in a clear, readable format.

    Only output the best prompt from the list that excels in these criteria, ensuring it achieves the stated objective effectively.
    List of prompts: {list_of_prompts}
````

**Prompt Method Used:**  
**Few-shot Prompting (Evaluative):**  
This prompt provides specific evaluation criteria and tasks the model with selecting the best prompt from a provided list. It uses GPT-4o to assess multiple examples and choose the most suitable one based on clarity, focus, constraints, and format requirements, ensuring alignment with the extraction task's objectives.

Generate better prompt:

````
You are an advanced prompt-tuning agent tasked with improving a prompt for extracting all full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles from the provided text. Your goal is to refine the existing prompt so it delivers precise, comprehensive, and accurate instructions for performing the extraction. The improvements must focus on enhancing clarity, specificity, and alignment with the desired output format.
    The following text shows a case of one of the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles that the OLD PROMPT missed out on, with your goal to improve on the OLD PROMPT such that this case does not happen: {failure_reason}

**Guidelines for Improving the Prompt:**
1. Ensure the improved prompt clearly defines the task and its components:
    Full Text: The complete set of sentences or paragraphs in the text associated with a specific reference.
    Title: The name of the referenced article.
    Year: The year the article was published.
    Author(s): The name(s) of the authors associated with the referenced article.

2. Specify the expected **Output Format**:
   - Results must be a list of lists in the format:
     `[['Full Text referencing the citation.','Title of the cited work','Publication year','Author(s)'], ...]`

3. Address potential **Edge Cases**:
   - Incomplete Citations: Exclude references where any of the four components (full text, title, year, or author(s)) are missing.
   - Multiple Statements for a Single Citation: Include all statements associated with the citation as separate entries with identical citation details.
   - Multiple Citations in a Single Full Text: Duplicate the full text for each citation.

4. **Instructions** in the prompt should:
   - Be structured in a step-by-step manner to minimize ambiguity.
   - Emphasize extracting all relevant information without omissions.
   - Include examples to demonstrate the task clearly.

5. Avoid overly general instructions. Instead, make the prompt precise and task-oriented, ensuring no room for misinterpretation.

6. Highlight constraints:
   - No paraphrasing or alteration of the statement text.
   - Missing citation details should be excluded from the output
   - Irrelevant or unsupported text should not be included in the extraction.
   - Unused references should be excluded from the output

7. Include a sample input-output pair in the improved prompt to clarify expectations.

**Objective:**  
Refine the old prompt based on the above guidelines to ensure it delivers superior performance in extracting all statements, citations, and references. The revised prompt should address any shortcomings in the old one, aligning it with the task’s goals and the desired output format. Below are the details for your reference:

**OLD_PROMPT:**  
{prompt}  

**TEXT:**  
{text}  

**EXTRACTION:**  
{output}

OUTPUT THE IMPROVED PROMPT ONLY
````

**Prompt Method Used:**  
**Refinement Prompting:**  
This prompt instructs GPT-4o to improve an existing prompt by addressing specific shortcomings. It emphasizes enhancing clarity, specificity, and alignment with the desired output format, using detailed guidelines and examples to ensure the revised prompt resolves identified issues effectively.



2) The **new prompt** will then be inserted into the **extractor agent** and the **extractor agent** will generate a **new output** with the **new prompt** and the same input (text of the article).
3) Repeat steps 1 and 2 until **loop ends** or until maximum iterations reached.

Based on my testing, the system always resulted in maximum iterations (10) with not many successful runs (meaning a statement or so is missing). As time and accuracy was of essence, this method could not work. The system also led to hallucination (instead of extracting it explains the extraction results). This could be due to the fact that the document is larger than the usual prompts and as when provided with extensive text, a Large Language Model (LLM) (in this case GPT 4o) may struggle to parse and focus on the task-specific elements due to the lack of clear segmentation or prioritization in the input. Moreover, the prompt methods used could be ineffective. 

With this in mind, I moved on to the next experiment

### **Experiment 3: Add on corrected mistakes**

Instead of getting GPT 4o to re-extract all data with a new prompt, I thought of an algorithm whereby a **corrector agent** detects mistakes in the output and edits the mistakes, essentially correcting the output. 

#### **Diagram of workflow**

![image](https://github.com/user-attachments/assets/c4823f02-f5c0-42d0-8b94-7ca8e7dcd9ff)


1) **Extractor agent** generates an output.
**Extractor agent prompt:**

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````
2) **Corrector agent** detects the mistakes with reference to the output and the text itself (input) and outputs the corrected output. If no mistakes detected, the **loop ends**.
**Corrector agent prompt(s):**

Correction of mistakes
````
Your task is to validate whether the provided output meets the requirements for extracting references from the given text. The goal is to ensure that all full texts of each reference (can be multiple sentences), the name of the referenced article, the year of publication, and the author(s) of the articles are accurately included in the output based on the requirements:
    1.Completeness:

        A reference must be included in the output only if all four components are present:
            - The full text referencing the citation in the text with NO CITATION. e.g The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.
            - The title of the referenced article. e.g Lactose intolerance in infants, children, and adolescents
            - The year of publication. e.g 2006
            - The author(s) of the article in the same citation style as in the text. e.g Heyman M.B
        
        If any of these components is missing, exclude the reference from the output.
        Specific Scenarios:
            - If a reference is mentioned in the reference list but no full text is found to cite it, it is okay to exclude it from the output.
            - If a full text cites a reference but the reference is not included in the reference list, it is acceptable to exclude it from the output.
    2. Handling Multiple Citations:

        If a full text cites multiple references, it must be repeated in the output for each citation.
        If the same reference is cited in multiple places in the text, it must appear in the output once per occurrence.
    3. Format:

        The output must strictly follow this format:
        [['Full text referencing the citation WITH NO CITATION JUST THE TEXT.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...]
        e.g [['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
    4. Exclusions:

        Exclude references missing any of the required components.
        Exclude unused references (i.e., those not explicitly cited in the text).
        Exclude references that are incomplete in the reference list.
    
    Expected Validation Output:
        Y: If both completeness and format requirements are met.
        Reason for failure: If either completeness or format requirements are not met, provide a concise explanation detailing:
        1. Missing references or citations. (NOTE if the reference has no full text that cites it or a full text cited reference does not exist in the reference list, it is CORRECT to leave it out of the output)
        2. Any other format or content issues.
        3. Output the corrected output accounting for mistakes in [['Full text referencing the citation WITH NO CITATION INCLUDED JUST THE TEXT.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...] format after explanation.
   

    ONLY OUTPUT 'Y' (With NO explanation on why its valid) when valid OR REASON FOR FAILURE when invalid

    **Output:**  
    {output}  

    **Text:**  
    {text}  
````
**Prompt Method Used:**  
**Validation with Conditional Correction Prompting:**  
This prompt asks GPT 4o to validate an output against a set of detailed requirements and, if invalid, provide reasons for failure along with a corrected version of the output. It includes explicit criteria for validation, handling specific scenarios, and formatting, while also specifying conditional behavior (binary output or correction with explanation).


Extracting corrections
````
Your task is to extract the corrected output from the following text in the form of [['Full text referencing the citation.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...] only with NONE of the explanation. 
    ONLY OUTPUT THE LIST OF LIST and NOTHING ELSE
    **Errors:**
    {mistakes}  
````

**Prompt Method Used:**  
**Zero-shot Correction Prompting:**  
This prompt directly instructs GPT 4o to generate a corrected output based on identified mistakes, without providing any explanation or additional context. It is a focused, single-task prompt with clear constraints and formatting requirements.


3) Repeat step 2 until **loop ends** or maximum iterations

Based on experimentation, the loop always reached maximum iterations. However, I noticed that at the second iteration, all extractions will be done accurately and the **corrector agent** accurately corrected the mistakes. However, the loop did not terminate at that point. This could be due to poor prompt engineering and also due to the fact that the document is larger than the usual prompts and as when provided with extensive text, a Large Language Model (LLM) (in this case GPT 4o) may struggle to parse and focus on the task-specific elements due to the lack of clear segmentation or prioritization in the input. This leads me to the next experiment.

### **Experiment 4: Correct mistakes once**

This method is similar to experiment 3 but correction is only done once. 

#### **Diagram of workflow**

![image](https://github.com/user-attachments/assets/ff67bf5e-be3b-4b36-a766-67292cd927cc)


1) **Extractor agent** generates an output.
**Extractor agent prompt:**

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````
2) **Corrector agent** detects the mistakes with reference to the output and the text itself (input) and outputs the corrected output. 
**Corrector agent prompt(s):**

Correction of mistakes
````
Your task is to validate whether the provided output meets the requirements for extracting references from the given text. The goal is to ensure that all full texts of each reference (can be multiple sentences), the name of the referenced article, the year of publication, and the author(s) of the articles are accurately included in the output based on the requirements:
    1.Completeness:

        A reference must be included in the output only if all four components are present:
            - The full text referencing the citation in the text with NO CITATION. e.g The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.
            - The title of the referenced article. e.g Lactose intolerance in infants, children, and adolescents
            - The year of publication. e.g 2006
            - The author(s) of the article in the same citation style as in the text. e.g Heyman M.B
        
        If any of these components is missing, exclude the reference from the output.
        Specific Scenarios:
            - If a reference is mentioned in the reference list but no full text is found to cite it, it is okay to exclude it from the output.
            - If a full text cites a reference but the reference is not included in the reference list, it is acceptable to exclude it from the output.
    2. Handling Multiple Citations:

        If a full text cites multiple references, it must be repeated in the output for each citation.
        If the same reference is cited in multiple places in the text, it must appear in the output once per occurrence.
    3. Format:

        The output must strictly follow this format:
        [['Full text referencing the citation WITH NO CITATION JUST THE TEXT.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...]
        e.g [['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
    4. Exclusions:

        Exclude references missing any of the required components.
        Exclude unused references (i.e., those not explicitly cited in the text).
        Exclude references that are incomplete in the reference list.
    
    Expected Validation Output:
        Y: If both completeness and format requirements are met.
        Reason for failure: If either completeness or format requirements are not met, provide a concise explanation detailing:
        1. Missing references or citations. (NOTE if the reference has no full text that cites it or a full text cited reference does not exist in the reference list, it is CORRECT to leave it out of the output)
        2. Any other format or content issues.
        3. Output the corrected output accounting for mistakes in [['Full text referencing the citation WITH NO CITATION INCLUDED JUST THE TEXT.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...] format after explanation.
   

    ONLY OUTPUT 'Y' (With NO explanation on why its valid) when valid OR REASON FOR FAILURE when invalid

    **Output:**  
    {output}  

    **Text:**  
    {text}  
````

Extracting corrections
````
Your task is to extract the corrected output from the following text in the form of [['Full text referencing the citation.', 'Title of the cited work', 'Publication year', 'Author(s)'], ...] only with NONE of the explanation. 
    ONLY OUTPUT THE LIST OF LIST and NOTHING ELSE
    **Errors:**
    {mistakes}  
````

**Loop ends**

I found that this method was the most effective among all other experiments and used it for my final workflow. This ensures better accuracy in extraction. In my front end, I also allowed users to check and edit the extractions for ensured quality as the first step, which is extracting statements, citations and references, is the most important as it determines which new papers are returned and which references actually have a chance of being updated, essentially affecting quality of updates. 

## **Final Workflow:**

In conclusion, I utilized experiment 4's method in my official workflow with added accuracy compared to experiment 1. For details on the code, refer to [agentic_initial_check.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/agentic_initial_check.py)
