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

Using 'Reference article name' (name of existing reference article), 'Reference text in main article' (statement) and 'Date' (year existing reference article released), we find new papers.

1) We form keywords using GPT 4o from 'Reference text in main article' (statement) using the following prompt:
```
What are the keywords in terms of topics for the Text? Use the keywords to write keyword searches based on the keywords identified from the Text. Combine keywords if you think they relate to each other. 
    Output the keyword searches as a list of strings ONLY in the format: ['lactase activity restoration', 'lactase activity recovery', ...]
```
2) We provide the semantic scholar api with the keywords, 'Reference article name' (name of the existing reference article) and 'Date' (year existing reference article released) in order to look for new papers that are released the same or beyond the year the existing reference article is related as well as to ensure the existing reference article is not returned. The api will then return the meta data of the new found papers

3) Using the meta data, we download the papers that can be downloaded 

# Choosing new references for updates

In order to determine if the new papers found can be used to update the main article, we need to go through a similar process as chef