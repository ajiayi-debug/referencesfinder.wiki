**Finding text that cited references as well as reference titles in main article**

In order to update the article's references, we will need to locate the text in the main article that cites the references as well as the reference citation. This can be easily done by parsing the document into a Large Language Model (LLM) and prompting it to locate the text that cites the references as well as the citation and the reference article names. 

**Large Language Model used and why**

Gpt 4o was used as the main LLM due to it's state of the art capabilities, cost (token cost is cheaper than previous version gpt 4) and ease of deployment.

**Experiments in retrieving citations and text**

In order to read pdfs (which was what the main article format was), pre-processing was required to convert all text in the main article pdf to a .txt file. Images were not saved as a description was always given for each figure and image, which made the storage of images redundant. (Though images can be stored in future). As the main article is usually within a few pages, especially since it was used to inform others on an e-learning site, chunking and embedding the main article is not required since it will not exceed gpt 4o context length (though it may be implemented in future). 

Initial tests in prompt engineering showed gpt 4o's capabilities in locating the text and citations in the article. One of the initial prompts used for testing was:
````
You are in charge of updating PDFs for the company. In the following text, what are the references in the text? List out the full references. Then, list out the full texts that references these references according to page number. Make sure to state any mistakes in the referencing such as duplicate referencing or unused referencing.
````
This listed out the text and the citations successfully. Moreover, gpt 4o also managed to detect errors in citations such as unused citations in the article and grammar mistakes, making gpt 4o a decent model in text identification.


**Workflow to obtaining text and citation article title**

In order to store the output of gpt 4o for deployment, prompt engineering was required to ensure the output can be used in code. The following prompt was used (as of 23/10/2024):

````
In the following text, what are the full texts of each reference (can be multiple sentences), the name of the reference articles, the year the articles were published and the author(s) of the articles? Format your response in this manner:[['The lactase activity is usually fully or partially restored during recovery of the intestinal mucosa.','Lactose intolerance in infants, children, and adolescents','2006','Heyman M.B' ],...]
````
This output was a list of list of the statements in the main article (text that cites references), the name of the reference articles, The year the reference articles were published and the authors of the reference articles. We needed to retrieve the statements and the reference article names in order to locate the reference articles inserted into the workflow, chunk them semantically and then compare each chunk with the statement that cite them using a GPT 4o retriever and siever agent to determine which chunk is cited by the statement as well as remove noise (redundant words in the chunk that are not cited by the statement) from the chunk. We also needed to retrieve the year and author of the reference article to allow us to search for new papers beyond the year the current reference article was released as well as to get a better match in papers when checking if the current reference articles has faced any retractions or corrections. 