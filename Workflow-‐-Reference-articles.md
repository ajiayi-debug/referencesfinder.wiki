**Reference checking**

In order to determine if a reference used for citation is valid, we will need to fact check if the text that cites the reference truly represents the reference in the cited article. To do this, we will need retrieve the texts in the reference article that are semantically similar to the text in the main article that cited the reference article and compare the text in the reference article and the text in the main article that cited the reference article. Multiple experimentation was done and a final workflow was chosen (RAG with semantic chunking)

The reference articles are to be provided by the user (in future, will try to have a way to find the reference articles from the web using AI) due to pay walls.

**Embedding**

In order to store multiple reference articles, the reference articles had to be embedded and stored in a vector database. The embedding was done using text embedding 3 large was it is one of the SOTA embedding models by open ai and is compatible with open ai models. In order to embed articles, chunking was required as some articles exceed the token length that text embedding 3 large can handle. 
The following experiments was done with the chunking size.

**Experiment 1: Chunking only when the article text exceeds token size**
To 
 