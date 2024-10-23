**Reference checking**

In order to determine if a reference used for citation is valid, we will need to fact check if the text that cites the reference truly represents the reference in the cited article. To do this, we will need retrieve the texts in the reference article that are semantically similar to the text in the main article that cited the reference article and compare the text in the reference article and the text in the main article that cited the reference article. Multiple experimentation was done and a final workflow was chosen (RAG with semantic chunking). This workflow can also be used to check and compare which new references can be used to update the article.

The reference articles are to be provided by the user (in future, will try to have a way to find the reference articles from the web using AI) due to pay walls.

**Embedding**

In order to store multiple reference articles, the reference articles had to be embedded and stored in a vector database. The embedding was done using text embedding 3 large was it is one of the SOTA embedding models by open ai and is compatible with open ai models. In order to embed articles, chunking was required as some articles exceeded the token length that text embedding 3 large can handle. 
The following experiments was done with the chunking size.

**Experiment 1: Chunking only when the article text exceeds token size**

To ensure that documents can fit within token limit of text embedding 3 large, we chunk documents only when size exceeds token limits of the model. This was inspired by [embedding tutorial by azure openai](https://learn.microsoft.com/en-us/azure/ai-services/openai/tutorials/embeddings?tabs=python-new%2Ccommand-line&pivots=programming-language-python). However, this workflow failed as the cosine similarity between each chunk and statement (the text in the main article that cites the reference article) was very low, which means that they are not semantically similar at all potentially due to too much noise (irrelevant information to the statement) in each chunk. Moreover, the top cosine similarity gave inaccurate results, with the top answer not matching the statement in terms of semantic meaning (e.g citation page of the reference article which does not contain information that is semantically similar to the main text in the article). Moreover, the tutorial given by Azure used summaries for the embedding, making the method of chunking unsuitable for my use case. Hence, this workflow cannot be used.

**Experiment 2: No chunking or embedding, just send whole reference articles through gpt 4o**

Since gpt 4o has proved to be good at extracting text, I decided to just insert the whole reference article and the statement referencing the reference article and prompt gpt 4o to search for the sentence(s) that is most semantically similar to the main text referencing the reference article. The results proved to be promising, with selected text being semantically similar to the text in the main article. 

The prompt used to look for text in the reference article that is similar to text in main article was:

```
You are a reference fact checker. You check if the text contents can be found in the PDF. If yes, you highlight the information in the PDF.​
```

However, after reviewing the output with an expert on the example topic, he found that gpt 4o misses out on information. Moreover, there could be a case where reference article text could exceed the context length of gpt 4o (even though gpt 4o can read up to around 300 pages) and chunking should be implemented to avoid this issue. Hence, this workflow can be improved upon. 

**Experiment 3: Semantic chunking and Retrieval Augmented Generation (RAG) with cos sim retrieval**

To ensure that cosine similarity is accurate, We have to ensure that the words within the chunks are of similar meaning and hence the chunk has a singular meaning. This can be done with [semantic chunking](https://github.com/aurelio-labs/semantic-chunkers?tab=readme-ov-file). I have looked at a few semantic chunkers such as [langchain semantic chunker](https://python.langchain.com/v0.2/docs/how_to/semantic-chunker/#split-text), which uses statistical methods to split the text, and using AI to perform semantic chunking (not open source) and have found the semantic chunker by aurelio labs one of the most accurate (and open source). The semantic chunker works by statistically splitting the text based on threshold (of their cosine similarity with each other). This makes sure the chunks' meaning are singularly semantically similar and cosine similarity between the statement and each chunk will be more accurate. This provided results of chunks that provided texts that had more details of what the statement is citing, making it an improvement from experiment 2. However, we discovered that cosine similarity is only good at sieving out chunks that are not semantically similar to the statement and not good at ranking chunks (our output outputs chunks of cosine similarity > 0.5, max 10 chunks (though never hits 10) and ranks them descendingly) as a chunk ranked higher may actually be less semantically similar than another chunk ranked lower. This makes using cosine similarity as the sieve for semantic chunking a good method for retrieving semantically similar chunks and can be used in the workflow, but requires improving in terms of ranking.

**Experiment 4: Semantic chunking and RAG with cos sim retrieval and with gpt 4o re-ranking outputs**

script to run:
[cossim_retrieve_sieve.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/RAG/cossim_retrieve_sieve.py)

Ranking the chunks is important as we only want to get the top 3 most semantically similar chunks to the statement. Hence, we need to solve the issue of poor ranking by cosine similarity. I ran some experiments with gpt 4o and discovered that the ranking by gpt 4o coincides with human ranking of chunks in terms of semantic meaning of chunks with text in main article. 

The prompt used to re-rank the chunks was:

```
You are a semantic ranker. You rank the list according to how semantically similar the text in the list is to the text for comparison. You output the rank of the list as a list of indexes ONLY like [0,2,3,4,5,1]. Make sure your max index is length of list - 1.
```

gpt 4o was also able to detect if the chunks are not semantically similar to statement (even though cosine similarity is >0.5 due to certain texts that repeats in the chunk that causes cosine similarity to increase, though the chunk is overall not semantically similar to statement). These chunks are usually ranked lower after the re-ranking. Hence, after re-ranking by gpt 4o, we prune the chunks to get the top 3 chunks most semantically similar to each text in the main article, which after human checking seems to be a valid workflow (currently sent to an expert in the topic to vet).  
***


Experimental workflow:

![image](https://github.com/user-attachments/assets/60599a52-28b4-42c6-9e34-806deeeeab94)


This workflow describes the process of identifying and ranking relevant text chunks from a reference article based on their semantic similarity to specific sections of a main article. The reference article is first divided into cohesive chunks, where each chunk consists of sentences with high cosine similarity to surrounding sentences. These chunks are then compared to reference sections in the main article, with the cosine similarity calculated for each pair after embedding with text embedding 3 large. Chunks with a similarity score above 0.5 are selected, with a maximum of 10 chunks chosen if more meet this criterion. gpt 4o is then used to rank these chunks by their semantic similarity to the statement citing that reference article. Finally, the top three most relevant chunks are selected for each statement in the main article and compiled into a final table, which includes the reference article name, the reference text in the main article (statement), the chosen chunks, and their respective cosine similarity scores. This approach ensures that the most pertinent content from the reference article is highlighted for potential updates or enhancements to the main article.

**Sample Output**

![image](https://github.com/user-attachments/assets/117624e5-f32c-46ff-b48b-65132a477c28)


Take note that the column 

```Reference identified by gpt4o in chunk```

Was created using the prompt on gpt 4o

```
Extract the sentence or sentences in the abstract that is most semantically similiar to the reference.
```

To further prune the chunks into sentences that are semantically similar to statement citing that chunk's reference article to make the answer more concise. However, this made the answer miss out on details and hence this column was deemed unnecessary to the workflow. Nevertheless, it acts as a good summary for the chunks and it was also used to double check if the chunk is semantically similar to the statement (outputs no semantic information found if not semantically similar), which helped us detect the discrepancies in cosine similarity ranking. These non-semantically similar chunks are pruned from the final output as they are ranked one of the lowest (beyond top 3 position in rank) and users will not see it in the final output. This column will be hidden (though if you run the whole workflow by yourself, it will still be produced)
***
**Experiment 5: Subdocument chunking and RAG with cos sim retrieval and gpt 4o re-ranking**

script to run: [subdocument_test.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/RAG/subdocument_test.py)

What is subdocument chunking? Subdocument chunking is the process of breaking down larger texts, such as articles or reports, into smaller, more manageable segments and then summarizing these chunks. Then, only chunks where the summaries are related to the query are retrieved, making the retrieval process more accurate and less resources wasted on retrieving redundant chunks.

For our case, I decided to split the reference articles according to pages as usually a paragraph will be semantically whole in meaning. Then, I semantically chunk the reference articles according to pages then run through the same workflow as experiment 4 from semantic chunking onwards. In this experiment, I worked on only a sample statement and a sample reference article in order to cut down waiting times. The results were similar to not performing subdocument chunking, which shows that it is an unnecessary step, especially since it uses cos sim to compare each statement with each chunk, which is not very computationally expensive and there was no improvement in accuracy. 

**Experiment 6: Semantic chunking with semi-agentic RAG and ranking (CURRENT WORKFLOW):**

Follow the steps in the README to perform this method.

What is Agentic RAG? Agentic Retrieval-Augmented Generation (RAG) refers to an advanced version of RAG systems that can operate autonomously, performing tasks such as retrieving information, interacting with APIs, and iteratively refining responses. Unlike traditional RAG, where models retrieve relevant chunks from static datasets to enhance the generation of responses, agentic RAG systems integrate decision-making abilities—allowing the model to dynamically choose actions and actively manage retrieval based on user needs.

For this method, I explored [langchain agentic RAG](https://langchain-ai.github.io/langgraph/tutorials/rag/langgraph_agentic_rag/#graph) and has also converted the .ipynb example to a .py script [here](https://github.com/ajiayi-debug/agentic_RAG_langchain_python). However, this method involves re-writing queries. As our queries are statements from the main paper and should NOT be re-written as we want to directly compare the statements with the chunks and retrieve the chunks that support the statements, I decided to write my own agentic architecture that is more in tuned to my needs. 

Semi-agentic agent: Retriever and siever and ranker agent 
For our case, I created an agent that retrieves, sieves, classify and rank chunks, giving it the ability to make decisions based on whether the conditions are met, which fulfils the decision making aspect of agentic rag but not the iterative refinement of responses (which is not necessary as we just want to get back sieved chunks (sieved meaning we remove the noise in the chunks that are not useful in supporting/opposing the statement)). Besides retrieving and sieving, I also added the ability to classify if the sieved text from the chunk supports or oppose the statement