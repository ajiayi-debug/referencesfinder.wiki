# **Frontend incompletes**

## **Matching between extracted text and table of text in /**

In a bit to make it easier for the user to check for errors in the extracted output (GPT 4o output) (May hallucinate), I tried to highlight matching text between the output and the extracted text. However, due to a lack of time, I was unable to fix the issues of the matching between the extracted text and the table of text in the second page of /.
![image](https://github.com/user-attachments/assets/3b359cfa-9b97-40cd-89ad-cb3465ce818a)
It only manages to partially match some words. The code is in [match.py](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/match.py). I also suspect that it is due to how the frontend represents the extracted text, which is something you can look at if you intend to improve on my code :.)

## **Email notifications**

To provide users with notifications on errors or completed processes, due to the long nature of the processes in /processing, I attempted to create a notification system. However, due to the company's firewalls, I was unable to get it up in time (SSL certificate issues). Some ways I tried to set it up include using SMTP, outlook's version of SMTP and using external services like SendGrid.  
![image](https://github.com/user-attachments/assets/796f3e42-010b-4b01-bf34-2abbcd71b9bd)
However, it still requires a valid email format in order to start the processing, so you can always include a dummy email (r@email.com) to start the processes. 

# **RAG potentials**

## **Retriever**

1) **Finetuning a LLM specific to topic**

Include a step in the workflow to use human-labelled data from the paper to fine-tune a LLM that is used for retrieval (GPT 4o or smaller models) to ensure accuracy related to the topic

2) **Using other LLMs for retriever**

To save cost, you can use open source models like BERT, etc...

## **RAG system**

**Knowledge Graph RAG for searching new papers**

Given that authors often publish multiple papers, we can leverage a knowledge graph to map authors and their related works. This approach allows us to search for new papers by identifying authors who revisit topics they’ve previously written about—either to refine, expand, or challenge earlier findings. [Knowledge Graphs](https://arxiv.org/abs/2303.13948)

