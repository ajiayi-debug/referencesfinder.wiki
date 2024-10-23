## **Finding Text that Cites References and Reference Titles in the Main Article**

To update the article’s references, it is essential to locate both the **cited text** within the main article and the **corresponding reference titles**. This is achieved by parsing the document into a **Large Language Model (LLM)**, prompting it to identify the text that cites the references and extract the relevant reference details.

### **Large Language Model Used and Rationale**
We used **GPT-4o** due to its:
- **State-of-the-art capabilities**.
- **Lower token cost** compared to previous GPT-4 versions.
- **Ease of deployment** for real-world applications.

### **Experiments in Retrieving Citations and Text**
As the main article is provided in PDF format, **pre-processing** was required to convert the text to a `.txt` file. Images were not saved, as each was accompanied by a descriptive caption, rendering storage unnecessary (though **future support for images** may be added). Since the articles are typically short, **chunking and embedding** were not needed, as they fall within GPT-4o's context length.

**Initial Tests** with prompt engineering demonstrated GPT-4o’s effectiveness in extracting citations and identifying referencing issues (e.g., unused citations and grammar mistakes). An example prompt used during testing:


````
You are in charge of updating PDFs for the company. In the following text, what are the references in the text? List out the full references. Then, list out the full texts that references these references according to page number. Make sure to state any mistakes in the referencing such as duplicate referencing or unused referencing.
````

This prompt successfully extracted both **citations and referenced text** and identified errors, validating GPT-4o as a capable tool for text identification.

---

### **Workflow for Obtaining Text and Reference Titles**
To automate this process, a refined prompt was created to ensure **consistent and code-friendly outputs**. The following prompt (as of 23/10/2024) was used:

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````

This format provides a **structured list of lists**, containing:
1. **Statements** citing the references.
2. **Reference article titles**.
3. **Year of publication**.
4. **Authors** of the reference articles.

This structured output enables further processing by:
- **Locating and chunking reference articles** for comparison with the cited statements.
- **Using GPT-4o** as a retriever and siever to identify matching text chunks and remove irrelevant content.
- **Retrieving publication years and authors** to search for new papers beyond the publication year of the existing references.
- **Cross-referencing corrections or retractions** for any cited reference articles.
