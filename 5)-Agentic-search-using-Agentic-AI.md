# Agentic search agent
As the number of useful papers returned depends on how accurate the keyword search is, I suggested an agentic search agent (in progress). In this system, there will be an evaluator (GPT 4o) and a Keyword Generator (GPT 4o). 

## **How it works**

1) If top output of the Retriever, Siever, Classifier and Ranker agent confidence score is below a certain threshold (<70) for the 'Support' classification for all papers for that statement OR there were no papers found for that statement, the evaluator agent will take in the prompt of the Keyword Generator agent and re-formulate the prompt such that the keyword generator will produce more accurate keywords for better papers to be retrieved
