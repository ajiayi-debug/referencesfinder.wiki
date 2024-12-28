# Ensuring Accuracy through User Input and Autonomy  

To maintain the highest level of accuracy in updating the article, users are empowered to decide which returned articles should be included in the updates. While this process could potentially be automated using agents, time constraints prevented the implementation of such an approach. Additionally, given the current limitations of Large Language Models, such as the risk of hallucinations, incorporating user input—ideally from an expert—provides an added layer of reliability and ensures trustworthy updates.

In this wiki, as most steps are self explanatory, I will just go in depth into the details of certain steps that are unclear such as how the summary is generated, how the paper gets edited just by clicking a few buttons, etc...

## /select
![image](https://github.com/user-attachments/assets/4a2624c3-3b4d-459e-94fc-611bcb37b470)

### **Sentiment**

When the chunks of each paper are retrieved, they also come with a score based on how much the chunk opposes (oppose) or support (support) the statement (query). This determines the sentiment displayed in the page.

### **Summary**
This summary was generated from all the chunks of the same sentiment retrieved by the retriever of that paper in regards to how the chunks are related to the statement (query). The summary also outputs a relevance (irrelevant/relevant) that adds an added layer of checks (irrelevant papers are not displayed). 

Prompt of summary for support sentiment:
````
You are an expert summarizer and evaluator. Your role is to help determine whether a single paper is relevant in terms of providing support for a specific statement based on all its excerpts.
        By  'support' or ‘citing’ or ‘referencing,’ we mean that the ‘Text Referencing The Reference Article’ refers to, aligns with, or supports the information, facts, or concepts in the ‘Reference Article Text.’ The match can be direct, paraphrased, or conceptually similar.

        Instructions:

        Summarize the Key Idea of All Excerpts: Summarize the overall message conveyed by the excerpts in relation to the statement. Focus on how these excerpts support or strengthen the statement’s validity.

        Use Original Text: In the summary, include the EXACT original text from the excerpts in square brackets [ ] for direct reference.

        Provide an Overall Assessment:

        Relevant: The paper is relevant in providing support for the statement.
        Irrelevant: The paper is not relevant in supporting the statement (irrelevance to the statement)
        Oppose: The paper actually opposes the statement, which in this case the sentiments of the extracts are identified wrongly
        Output Format:

        Summarize all excerpts concisely.
        End with the assessment score in brackets () (e.g., (Relevant), (Irrelevant), or (Oppose)).
        Output the summary and the score in brackets () ONLY.

        Example of Oppose (to let you know what constitues as wrong classification)

        Input:
        Statement: 'A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.'
        List of Excerpts that opposes the statement: 
        '['Objective:To assess the clinical characteristics of Lactose intolerance (LI) as well as its relationship with demographic factors among diarrheal children below ïve years of age.Methods:A cross sectional study was conducted enrolling 50 diarrheal patients in equal proportion by gender.The present study was conducted over children suffering from profuse diarrhea admitted to the Pediatrics ward at LUMHS and CIVIL hospital Hyderabad, Pakistan during July 2018 to January 2019.The questionnaire-based analysis was conducted to gather information regarding dietary index and manifestation of symptoms after milk consumption.Clinical analysis was performed using lactose tolerance test, Stool pH and reducing substance respectively.The obtained results were analyzed using SPSS.Results: 20 children were found to be suffering from lactose intolerance.', 'The clinical symptoms observed among individuals affected by LI included loose motion, weight loss, abdominal distention, and the presence of pus cells in stool indicating the signs of infection.T-test showed statistical signiïcance (p-value < 0.05) over physical attributes such as height and number of pus cells among LI patients as compared to lactose tolerant (LT) patients.The ïnding of pus cells in the stool simultaneous to the strong statistical correlation between relieve in symptoms with increasing age also aírmed the existence of secondary type hypo-lactasia.The study also highlighted the demographic aspects contributing to the prevalence of the condition.Conclusions:Secondary lactose intolerance was found with shortened heights of patients and increased number of pus cells in stool.VOL. 05, ISSUE. 06 JUNE 2022Keywords:Lactose Intolerance, Diarrhea, Gut Health, Lactose Tolerance Test, Lactase*Corresponding Author:', 'Clinical Assessment and Demographic Insights of Lactose Intolerance Among Diarrheal Children at Hyderabad, Pakistan:Lactose Intolerance Among Diarrheal Children .Pakistan BioMedical Journal, 7(02). https://doi.org/10.54393/ pbmj.v7i02.1030Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 2:(commonly known as adult lactose intolerance) is characterized as a condition where the patients present normal lactose expression after birth, which gradually declines during growing up.On the other hand, secondary lactose intolerance may develop in a person with a healthy small intestine during episodes of acute illness causing mucosal damage or from medications resulting from certain gastrointestinal disease.This type of lactose intolerance can occur in both infants and adults and is generally reversible [5].A number of methods have been reported to assess the degree of lactose intolerance such as the hydrogen breath test, the milk tolerance test, and diet elimination protocol reducing sugar and stool pH detection test [6-8].', 'The value of n was calculated as 48.98 or ~ 49.Children suffering from any organic disease (chicken pox, measles etc.) were excluded from the study.We also excluded children already taking lactose free diet from our study so as to avoid bias in results of the study.The study was designed based on the data obtained in the form of a questionnaire along with the clinical samples collected over the period of time.The study was conducted with the ethical approval of the ethical committee on 15-10-2018 at the Institute of Biochemistry, University of Sindh (Jamshoro) with a reference number IOB/125/2018.The patients were categorized into two groups Lactose tolerant (LT) and Lactose Intolerant (LI).In both groups the patients suffered from mild to severe diarrhea, however, the patients classiïed in LI group showed recurrence of symptoms after diet elimination protocol and lactose tolerance test.On the contrary, the patients in the LT group showed no such outcome.For lactose tolerance test, patients were allowed to ingest 500 mL approx. of lactose-containing milk followed by the measurement of their blood glucose levels prior to and later to the ingestion [9].', 'PBMJ, Published by Crosslinks International PublishersPBMJ VOL. 7 Issue. 2 February 2024Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 3:Table 1:Comparative analysis of blood glucose levels prior (baseline) and after the ingestion of lactose at different time intervals between LI and LT group. test and the p-values obtained among LI and LT patients after 30 and 60 minutes.The glycemic index (glucose levels) showed signiïcant correlation between two groups LI and LT after the intake of milk in comparison to baseline.This showed that glycemic index can be accounted as a reliable parameter in the assessment of lactose intolerance.Mean ± SDMean ± SDLT (Lactose atdifferent time intervals)Baseline96.5 ± 16.3139.8 ± 26.2134.8 ± 35.492.9 ± 12.40.330.0000170.00005105.8 ± 15.84101.4 ± 12.24Variablesp –valueLI(Lactose intolerant)Mean ± SD30 minutes60 minutesPresence of reducing sugar in stool was tested to categorize patients in two groups i-e lactose tolerant and lactose intolerant.', 'Based on the test results, out of 50 patients, 17 patients were diagnosed as lactose intolerant.However, 03 patients showed negative results despite of the persistent symptoms of LI (Figure 1).Figure 1:Prevalence of lactose intolerance on basis of fecal reducing substance.Upon measurement of the stool pH of ïfty patients, we found that the ones conïrmed as lactose intolerant had a slightly acidic pH (5.5 - 5.9) compared to the lactose tolerant (7.0 – 7.5) patients.Moreover, in our assessment, the most prevalent symptoms observed in the LI case included Loose motion (L/M) with mucus, weight loss, vomiting and abdominal distention.The statistical analysis indicated a signiïcant relationship between the LI condition and the height (L) and the number of pus cells (pc) found in the stool of the affected LI patients in comparison to lactose tolerant patients (Figures 2a-c).The obtained p-values were 0.03, 0.08, and 0.01 for height, body mass and the number of pus cells, respectively.Figure 2:Statistical signiïcance of physiological parameters2a:', 'Length, 2b:Mass and 2c:Presence of pus cells among LI and LT patients, respectively. p-value < 0.05 was considered as signiïcant.42Copyright © 2024.PBMJ, Published by Crosslinks International PublishersPBMJ VOL. 7 Issue. 2 February 2024Fecal reducing testLactose tolerantLactose IntolerantAnomalies30173Boxplot of LI length, LT length 1009080706050DataLILLTL(a)98765432Boxplot of LI Mass, LT MassDataLI MassLT Mass(b)20151050DataBoxplot of PC LI, PC LTpc LIpc LT(c)Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 4:C O N C L U S I O N SThe current study aimed to understand the clinical and demographic attributes among patients suffering from hypo-lactasia.The common symptoms included vomiting, abdominal distension, loose motion, and weight loss accompanied by the release of mucus in the stool of LI patients.The children suffering from such intolerance had shortened height and may present an increased number of pus cells in stool.', 'Catanzaro R, Sciuto M, Marotta F.Lactose intolerance:An update on its pathogenesis, diagnosis, and treatment.Nutrition Research. 2021 May; 89: 23-34. doi: 10.1016/j.nutres.2021.02.003.Robles L and Priefer R.Lactose intolerance:What your breath can tell you.Diagnostics. 2020 Jun; 10(6): 412. doi: 10.3390/diagnostics10060412.Heyman MB.Committee on Nutrition.Lactose intolerance in infants, children, and adolescents.Pediatrics. 2006 Sep; 118(3): 1279-86. doi: 10.1542/ peds.2006-1721.Beyerlein L, Pohl D, Delco F, Stutz B, Fried M, Tutuian R.Correlation between symptoms developed after the oral ingestion of 50 g lactose and results of hydrogen breath testing for lactose intolerance.Alimentary Pharmacology and Therapeutics. 2008 Apr; 27(8): 659-65. doi: 10.1111/j.1365-2036.2008. 03623.x.']'
        Output: 
        'The excerpts collectively highlight the clinical symptoms and diagnostic methods for lactose intolerance, emphasizing the reliability of clinical symptoms and self-reporting in diagnosing the condition. Key points include:

        1. Clinical symptoms such as "loose motion, weight loss, abdominal distention, and the presence of pus cells in stool" are significant indicators of lactose intolerance [The clinical symptoms observed among individuals affected by LI included loose motion, weight loss, abdominal distention, and the presence of pus cells in stool indicating the signs of infection].
        2. The study used various diagnostic methods, including the lactose tolerance test, stool pH, and reducing substance tests, to confirm lactose intolerance [Clinical analysis was performed using lactose tolerance test, Stool pH and reducing substance respectively].
        3. The presence of symptoms like "vomiting, abdominal distension, loose motion, and weight loss" was consistently observed in lactose intolerant patients [The common symptoms included vomiting, abdominal distension, loose motion, and weight loss accompanied by the release of mucus in the stool of LI patients].
        4. The study found a significant correlation between clinical symptoms and lactose intolerance, suggesting that these symptoms are reliable indicators [The statistical analysis indicated a significant relationship between the LI condition and the height (L) and the number of pus cells (pc) found in the stool of the affected LI patients in comparison to lactose tolerant patients].
        (Oppose)'
        Explanation: In this case, the chunks and hence summary oppose the idea of the statement where self reported and clinical diagnosis are unreliable in diagnosis of lactose intolerance and in fact it says they are reliable, which is what the statement is NOT taking about.

        Example of Relevant

        Input:
        Statement: 'A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.'
        List of Excerpts that opposes the statement: 
        '['!The Author 2010.Published by Oxford University Press on behalf of the Association of Physicians.All rights reserved.For Permissions, please email: journals.permissions@oxfordjournals.orgQ J Med 2010; 103:555–572doi:10.1093/qjmed/hcq082Advance Access Publication 3 June 2010 by guest on October 13, 2011qjmed.oxfordjournals.orgDownloaded from Text on page 3:BackgroundLactose malabsorption is the most common type ofcarbohydrate malabsorption and is caused by lowlactase levels.1 Lactase activity is highest at birthand declines after weaning.The age at which thisdecline starts and the proportion of the adult popula-tion with lactase levels low enough to be consideredhaving ‘hypolactasia’ are both strongly related to eth-nicity, with highest rates of lactose malabsorption inAsian populations, Native Americans and AfricanAmericans (60–100%) and lowest rates in people ofnorthern European origin and the US white popula-tion (2–22%).2 When lactose malabsorption gives riseto symptoms, this is called ‘lactose intolerance’.Although lactose intolerance is often bothersome forpatients, once recognized it may be managed bysimple dietary adjustments.Diagnosing lactose intolerance is not straightfor-ward.', 'Rana SV, Mandal AK, Kochhar R, Katyal R, Singh K.Lactoseintolerance in different types of irritable bowel syndrome innorth Indians.Trop Gastroenterol 2001; 22:202–4.35.Sciarretta G, Giacobazzi G, Verri A, Zanirato P, Garuti G,Malaguti P.Hydrogen breath test quantification and clinicalcorrelation of lactose malabsorption in adult irritable bowelsyndrome and ulcerative colitis.Dig Dis Sci 1984; 29:1098–04.36.SzilagyiA,MalolepszyP,YesovitchS,NathwaniU,Vinokuroff C, Cohen A, et al.Inverse dose effect of pretestdietary lactose intake on breath hydrogen results and symp-toms in lactase nonpersistent subjects.Dig Dis Sci 2005;50:2178–82.37.Tolliver BA, Herrera JL, DiPalma JA.', 'When lactose malabsorption gives riseto symptoms, the result is called ‘lactose intoler-ance’.Although lactose intolerance is often bother-some for patients, once recognized it may bemanaged by simple dietary adjustments.However,diagnosing lactose intolerance is not straightfor-ward, especially in primary care.Aim:To summarize available evidence on the diag-nostic performance of gastrointestinal symptoms andself-reported milk (lactose) intolerance in primarycare, and the relationship between lactose malab-sorption and intolerance.Data sources:', 'GermanEnck, 199024316270.33 (0.08–0.70)0.96 (0.82-1.00)0.75 (0.19–0.99)0.18 (0.07–0.36)Ethnicity: caucasian no vs. yesTolliver, 1994371812291020.38 (0.25–0.54)0.90 (0.82–0.94)0.60 (0.41–0.77)0.22 (0.15–0.30)Gender: female vs. maleDiPalma, 1988221145947220.71 (0.63–0.78)0.27 (0.18–0.38)0.66 (0.58–0.73)0.68 (0.56–0.79)Gender: female vs. maleParker, 20013225608290.76 (0.58–0.89)0.33 (0.23–0.43)0.29 (0.20–0.40)0.22 (0.10–0.38)Gender: female vs. maleSzilagyi, 200536373622230.63 (0.49–0.75)0.39 (0.27–0.53)0.51 (0.39–0.63)0.49 (0.34–0.64)Gender: female vs. maleVernia, 1995391105247210.70 (0.62–0.77)0.29 (0.19–0.41)0.68 (0.60–0.75)0.69 (0.57–0.80)Milk intolerance awareness (yes vs. no)MI awarenessBianchi Porro, 19831932713250.71 (0.56–0.84)0.78 (0.60–0.91)0.82 (0.67–0.93)0.34 (0.20–0.51)Awareness of lactose-associated symptomsDiPalma, 1988224829113520.30 (0.23–0.38)0.64 (0.53–0.75)0.62 (0.51–0.73)0.69 (0.61–0.76)Awareness of food intoleranceEnck, 1988238611120.42 (0.20–0.67)0.67 (0.41–0.87)n.a.n.a.Self-reported MIFarup, 2004252301390.67 (0.09–0.99)0.57 (0.44–0.68)0.06 (0.01–0.21)0.03 (0.00–0.13)Self-reported MIGupta, 200726391743130.48 (0.36–0.59)0.43 (0.26–0.63)0.70 (0.56–0.81)0.77 (0.64–0.87)Self-reported MIMetz, 197530426130.40 (0.12–0.74)0.87 (0.60–0.98)0.67 (0.22–0.96)0.32 (0.13–0.57)Self-reported MIVernia, 2004815249138630.52 (0.47–0.58)0.56 (0.47–0.66)0.76 (0.69–0.81)0.69 (0.62–0.75)Daily milk intake <250 vs. >250 mlBozzani, 1986202421130.69 (0.51–0.83)0.60 (0.15–0.95)0.92 (0.75–0.99)0.79 (0.49–0.95)Milk consumption: no vs. yesSciarretta, 1984354042260.65 (0.51–0.76)0.60 (0.26–0.88)0.91 (0.78–0.98)0.79 (0.59–0.92)Milk consumption: no vs. yesBianchi Porro, 1983a,1932241380.71 (0.56–0.84)0.25 (0.12–0.43)0.57 (0.43–0.70)0.62 (0.38–0.82)Symptoms during and after LHBT (yes vs. no)Symptoms during LHBTBernardes-Silva, 2007172883360.90 (0.74–0.98)0.82 (0.67–0.92)0.78 (0.61–0.90)0.08 (0.02–0.21)Symptoms during LHBTBeyerlein, 200818338463382880.90 (0.86–0.93)0.38 (0.35–0.42)0.42 (0.39–0.46)0.12 (0.08–0.16)Symptoms during LHBTCasellas, 20082176662270.97 (0.91–0.99)0.29 (0.20–0.39)0.54 (0.45–0.62)0.07 (0.01–0.23)– Symptom score during LHBT 7Casellas, 2008a,21603018630.77 (0.66–0.86)0.68 (0.57–0.77)0.67 (0.56–0.76)0.22 (0.14–0.33)Symptoms during LHBTDiPalma, 1988221241331680.80 (0.73–0.860.84 (0.74–0.91)0.91 (0.84–0.95)0.31 (0.22–0.41)Symptoms during LHBT and 24 h thereafterFarup, 2004252261440.67 (0.09–0.99)0.63 (0.51–0.74)0.07 (0.01–0.24)0.02 (0.00–0.12)Symptoms during LHBTFernandez, 200641737190.50 (0.23–0.77)0.86 (0.65–0.97)0.70 (0.35–0.93)0.27 (0.12–0.48)Symptoms during LHBTGupta, 200726482041150.54 (0.43–0.65)0.43 (0.26–0.61)0.71 (0.58–0.81)0.73 (0.60–0.84)Symptoms during LHBTHermans, 199727671628720.89 (0.80–0.95)0.31 (0.25–0.37)0.29 (0.24–0.36)0.10 (0.04–0.19)(continued)Lactose malabsorption and intolerance567 by guest on October 13, 2011qjmed.oxfordjournals.orgDownloaded from Text on page 15:ingestion (sensitivity).', 'Vernia P, Di Camillo M, Marinaro V.Lactose malabsorption,irritable bowel syndrome and self-reported milk intolerance.Dig Liver Dis 2001; 33:234–9.41.Fernandez-Banares F, Rosinach M, Esteve M, Forne M,Espinos JC, Maria VJ.Sugar malabsorption in functionalabdominal bloating: a pilot study on the long-term effect ofdietary treatment.Clin Nutr 2006; 25:824–31.42.Lisker R, Solomons NW, Perez BR, Ramirez MM.Lactase andplacebo in the management of the irritable bowel syndrome:a double-blind, cross-over study.Am J Gastroenterol 1989;84:756–62.43.Bohmer CJ, Tuynman HA.The clinical relevance of lactosemalabsorptioninirritablebowelsyndrome.EurJGastroenterol Hepatol 1996; 8:1013–16.44.BohmerCJ,TuynmanHA.Theeffectofalactose-restricted diet in patients with a positive lactose tolerancetest,earlierdiagnosedasirritablebowelsyndrome:a 5-year follow-up study.Eur J Gastroenterol Hepatol 2001;13:941–4.45.']'

        Output: 
        'The excerpts collectively highlight the complexity and challenges in diagnosing lactose intolerance, particularly through clinical symptoms and self-reporting. They emphasize that while lactose intolerance can be managed through dietary adjustments, diagnosing it is not straightforward. For instance, [“Diagnosing lactose intolerance is not straightforward, especially in primary care”] and [“To summarize available evidence on the diagnostic performance of gastrointestinal symptoms and self-reported milk (lactose) intolerance in primary care”] suggest that symptoms and self-reporting are not reliable diagnostic tools. Additionally, the data presented in various studies indicate variability and inconsistency in the diagnostic performance of symptoms and self-reported intolerance, further challenging their reliability. (Relevant)'

        Explanation: In this case, the chunks and hence summary support the idea of the statement where self reported and clinical diagnosis are unreliable in diagnosis of lactose intolerance. Hence it is Relevant with the correct classification.


        Input:

        Statement: {statement}
        List of Excerpts that supports the statement: {list_of_sieved_chunks}
````
Prompt of summary of oppose sentiment:
````
You are an expert summarizer and evaluator. Your role is to help determine whether a single paper is relevant in opposing the statement
        By ‘opposing,’ we mean that the extracts of the paper provides a viewpoint or information that contradicts or challenges the statement's main point.

        Instructions:

        Summarize the Key Idea of All Excerpts: Summarize the overall message conveyed by the excerpts in relation to the statement. Focus on how these excerpts challenge or contradict the statement’s validity.

        Use Original Text: In the summary, include the EXACT original text from the excerpts in square brackets [ ] for direct reference.

        Provide an Overall Assessment:

        Relevant: The paper is relevant in opposing the statement (contradicts or challenges the statement)
        Irrelevant: The paper is not relevant in opposing the statement (irrelevance to the statement)
        Support: The paper actually supports the statement instead, which in this case the sentiment of the extracts are identified wrongly
        Output Format:

        Summarize all excerpts concisely.
        End with the assessment score in brackets () (e.g., (Relevant), (Irrelevant), or (Support)). 
        Output the summary and the score in brackets () ONLY.

        Example of Support (to let you know what constitues as wrong classification)

        Input:
        Statement: 'A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.'
        List of Excerpts that opposes the statement: 
        '['!The Author 2010.Published by Oxford University Press on behalf of the Association of Physicians.All rights reserved.For Permissions, please email: journals.permissions@oxfordjournals.orgQ J Med 2010; 103:555–572doi:10.1093/qjmed/hcq082Advance Access Publication 3 June 2010 by guest on October 13, 2011qjmed.oxfordjournals.orgDownloaded from Text on page 3:BackgroundLactose malabsorption is the most common type ofcarbohydrate malabsorption and is caused by lowlactase levels.1 Lactase activity is highest at birthand declines after weaning.The age at which thisdecline starts and the proportion of the adult popula-tion with lactase levels low enough to be consideredhaving ‘hypolactasia’ are both strongly related to eth-nicity, with highest rates of lactose malabsorption inAsian populations, Native Americans and AfricanAmericans (60–100%) and lowest rates in people ofnorthern European origin and the US white popula-tion (2–22%).2 When lactose malabsorption gives riseto symptoms, this is called ‘lactose intolerance’.Although lactose intolerance is often bothersome forpatients, once recognized it may be managed bysimple dietary adjustments.Diagnosing lactose intolerance is not straightfor-ward.', 'Rana SV, Mandal AK, Kochhar R, Katyal R, Singh K.Lactoseintolerance in different types of irritable bowel syndrome innorth Indians.Trop Gastroenterol 2001; 22:202–4.35.Sciarretta G, Giacobazzi G, Verri A, Zanirato P, Garuti G,Malaguti P.Hydrogen breath test quantification and clinicalcorrelation of lactose malabsorption in adult irritable bowelsyndrome and ulcerative colitis.Dig Dis Sci 1984; 29:1098–04.36.SzilagyiA,MalolepszyP,YesovitchS,NathwaniU,Vinokuroff C, Cohen A, et al.Inverse dose effect of pretestdietary lactose intake on breath hydrogen results and symp-toms in lactase nonpersistent subjects.Dig Dis Sci 2005;50:2178–82.37.Tolliver BA, Herrera JL, DiPalma JA.', 'When lactose malabsorption gives riseto symptoms, the result is called ‘lactose intoler-ance’.Although lactose intolerance is often bother-some for patients, once recognized it may bemanaged by simple dietary adjustments.However,diagnosing lactose intolerance is not straightfor-ward, especially in primary care.Aim:To summarize available evidence on the diag-nostic performance of gastrointestinal symptoms andself-reported milk (lactose) intolerance in primarycare, and the relationship between lactose malab-sorption and intolerance.Data sources:', 'GermanEnck, 199024316270.33 (0.08–0.70)0.96 (0.82-1.00)0.75 (0.19–0.99)0.18 (0.07–0.36)Ethnicity: caucasian no vs. yesTolliver, 1994371812291020.38 (0.25–0.54)0.90 (0.82–0.94)0.60 (0.41–0.77)0.22 (0.15–0.30)Gender: female vs. maleDiPalma, 1988221145947220.71 (0.63–0.78)0.27 (0.18–0.38)0.66 (0.58–0.73)0.68 (0.56–0.79)Gender: female vs. maleParker, 20013225608290.76 (0.58–0.89)0.33 (0.23–0.43)0.29 (0.20–0.40)0.22 (0.10–0.38)Gender: female vs. maleSzilagyi, 200536373622230.63 (0.49–0.75)0.39 (0.27–0.53)0.51 (0.39–0.63)0.49 (0.34–0.64)Gender: female vs. maleVernia, 1995391105247210.70 (0.62–0.77)0.29 (0.19–0.41)0.68 (0.60–0.75)0.69 (0.57–0.80)Milk intolerance awareness (yes vs. no)MI awarenessBianchi Porro, 19831932713250.71 (0.56–0.84)0.78 (0.60–0.91)0.82 (0.67–0.93)0.34 (0.20–0.51)Awareness of lactose-associated symptomsDiPalma, 1988224829113520.30 (0.23–0.38)0.64 (0.53–0.75)0.62 (0.51–0.73)0.69 (0.61–0.76)Awareness of food intoleranceEnck, 1988238611120.42 (0.20–0.67)0.67 (0.41–0.87)n.a.n.a.Self-reported MIFarup, 2004252301390.67 (0.09–0.99)0.57 (0.44–0.68)0.06 (0.01–0.21)0.03 (0.00–0.13)Self-reported MIGupta, 200726391743130.48 (0.36–0.59)0.43 (0.26–0.63)0.70 (0.56–0.81)0.77 (0.64–0.87)Self-reported MIMetz, 197530426130.40 (0.12–0.74)0.87 (0.60–0.98)0.67 (0.22–0.96)0.32 (0.13–0.57)Self-reported MIVernia, 2004815249138630.52 (0.47–0.58)0.56 (0.47–0.66)0.76 (0.69–0.81)0.69 (0.62–0.75)Daily milk intake <250 vs. >250 mlBozzani, 1986202421130.69 (0.51–0.83)0.60 (0.15–0.95)0.92 (0.75–0.99)0.79 (0.49–0.95)Milk consumption: no vs. yesSciarretta, 1984354042260.65 (0.51–0.76)0.60 (0.26–0.88)0.91 (0.78–0.98)0.79 (0.59–0.92)Milk consumption: no vs. yesBianchi Porro, 1983a,1932241380.71 (0.56–0.84)0.25 (0.12–0.43)0.57 (0.43–0.70)0.62 (0.38–0.82)Symptoms during and after LHBT (yes vs. no)Symptoms during LHBTBernardes-Silva, 2007172883360.90 (0.74–0.98)0.82 (0.67–0.92)0.78 (0.61–0.90)0.08 (0.02–0.21)Symptoms during LHBTBeyerlein, 200818338463382880.90 (0.86–0.93)0.38 (0.35–0.42)0.42 (0.39–0.46)0.12 (0.08–0.16)Symptoms during LHBTCasellas, 20082176662270.97 (0.91–0.99)0.29 (0.20–0.39)0.54 (0.45–0.62)0.07 (0.01–0.23)– Symptom score during LHBT 7Casellas, 2008a,21603018630.77 (0.66–0.86)0.68 (0.57–0.77)0.67 (0.56–0.76)0.22 (0.14–0.33)Symptoms during LHBTDiPalma, 1988221241331680.80 (0.73–0.860.84 (0.74–0.91)0.91 (0.84–0.95)0.31 (0.22–0.41)Symptoms during LHBT and 24 h thereafterFarup, 2004252261440.67 (0.09–0.99)0.63 (0.51–0.74)0.07 (0.01–0.24)0.02 (0.00–0.12)Symptoms during LHBTFernandez, 200641737190.50 (0.23–0.77)0.86 (0.65–0.97)0.70 (0.35–0.93)0.27 (0.12–0.48)Symptoms during LHBTGupta, 200726482041150.54 (0.43–0.65)0.43 (0.26–0.61)0.71 (0.58–0.81)0.73 (0.60–0.84)Symptoms during LHBTHermans, 199727671628720.89 (0.80–0.95)0.31 (0.25–0.37)0.29 (0.24–0.36)0.10 (0.04–0.19)(continued)Lactose malabsorption and intolerance567 by guest on October 13, 2011qjmed.oxfordjournals.orgDownloaded from Text on page 15:ingestion (sensitivity).', 'Vernia P, Di Camillo M, Marinaro V.Lactose malabsorption,irritable bowel syndrome and self-reported milk intolerance.Dig Liver Dis 2001; 33:234–9.41.Fernandez-Banares F, Rosinach M, Esteve M, Forne M,Espinos JC, Maria VJ.Sugar malabsorption in functionalabdominal bloating: a pilot study on the long-term effect ofdietary treatment.Clin Nutr 2006; 25:824–31.42.Lisker R, Solomons NW, Perez BR, Ramirez MM.Lactase andplacebo in the management of the irritable bowel syndrome:a double-blind, cross-over study.Am J Gastroenterol 1989;84:756–62.43.Bohmer CJ, Tuynman HA.The clinical relevance of lactosemalabsorptioninirritablebowelsyndrome.EurJGastroenterol Hepatol 1996; 8:1013–16.44.BohmerCJ,TuynmanHA.Theeffectofalactose-restricted diet in patients with a positive lactose tolerancetest,earlierdiagnosedasirritablebowelsyndrome:a 5-year follow-up study.Eur J Gastroenterol Hepatol 2001;13:941–4.45.']'

        Output: 
        'The excerpts collectively highlight the complexity and challenges in diagnosing lactose intolerance, particularly through clinical symptoms and self-reporting. They emphasize that while lactose intolerance can be managed through dietary adjustments, diagnosing it is not straightforward. For instance, [“Diagnosing lactose intolerance is not straightforward, especially in primary care”] and [“To summarize available evidence on the diagnostic performance of gastrointestinal symptoms and self-reported milk (lactose) intolerance in primary care”] suggest that symptoms and self-reporting are not reliable diagnostic tools. Additionally, the data presented in various studies indicate variability and inconsistency in the diagnostic performance of symptoms and self-reported intolerance, further challenging their reliability. (Support)'

        Explanation: In this case, the chunks and hence summary support the idea of the statement where self reported and clinical diagnosis are unreliable in diagnosis of lactose intolerance.

        Example of Relevant 

        Input:
        Statement: 'A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance.'
        List of Excerpts that opposes the statement: 
        '['Objective:To assess the clinical characteristics of Lactose intolerance (LI) as well as its relationship with demographic factors among diarrheal children below ïve years of age.Methods:A cross sectional study was conducted enrolling 50 diarrheal patients in equal proportion by gender.The present study was conducted over children suffering from profuse diarrhea admitted to the Pediatrics ward at LUMHS and CIVIL hospital Hyderabad, Pakistan during July 2018 to January 2019.The questionnaire-based analysis was conducted to gather information regarding dietary index and manifestation of symptoms after milk consumption.Clinical analysis was performed using lactose tolerance test, Stool pH and reducing substance respectively.The obtained results were analyzed using SPSS.Results: 20 children were found to be suffering from lactose intolerance.', 'The clinical symptoms observed among individuals affected by LI included loose motion, weight loss, abdominal distention, and the presence of pus cells in stool indicating the signs of infection.T-test showed statistical signiïcance (p-value < 0.05) over physical attributes such as height and number of pus cells among LI patients as compared to lactose tolerant (LT) patients.The ïnding of pus cells in the stool simultaneous to the strong statistical correlation between relieve in symptoms with increasing age also aírmed the existence of secondary type hypo-lactasia.The study also highlighted the demographic aspects contributing to the prevalence of the condition.Conclusions:Secondary lactose intolerance was found with shortened heights of patients and increased number of pus cells in stool.VOL. 05, ISSUE. 06 JUNE 2022Keywords:Lactose Intolerance, Diarrhea, Gut Health, Lactose Tolerance Test, Lactase*Corresponding Author:', 'Clinical Assessment and Demographic Insights of Lactose Intolerance Among Diarrheal Children at Hyderabad, Pakistan:Lactose Intolerance Among Diarrheal Children .Pakistan BioMedical Journal, 7(02). https://doi.org/10.54393/ pbmj.v7i02.1030Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 2:(commonly known as adult lactose intolerance) is characterized as a condition where the patients present normal lactose expression after birth, which gradually declines during growing up.On the other hand, secondary lactose intolerance may develop in a person with a healthy small intestine during episodes of acute illness causing mucosal damage or from medications resulting from certain gastrointestinal disease.This type of lactose intolerance can occur in both infants and adults and is generally reversible [5].A number of methods have been reported to assess the degree of lactose intolerance such as the hydrogen breath test, the milk tolerance test, and diet elimination protocol reducing sugar and stool pH detection test [6-8].', 'The value of n was calculated as 48.98 or ~ 49.Children suffering from any organic disease (chicken pox, measles etc.) were excluded from the study.We also excluded children already taking lactose free diet from our study so as to avoid bias in results of the study.The study was designed based on the data obtained in the form of a questionnaire along with the clinical samples collected over the period of time.The study was conducted with the ethical approval of the ethical committee on 15-10-2018 at the Institute of Biochemistry, University of Sindh (Jamshoro) with a reference number IOB/125/2018.The patients were categorized into two groups Lactose tolerant (LT) and Lactose Intolerant (LI).In both groups the patients suffered from mild to severe diarrhea, however, the patients classiïed in LI group showed recurrence of symptoms after diet elimination protocol and lactose tolerance test.On the contrary, the patients in the LT group showed no such outcome.For lactose tolerance test, patients were allowed to ingest 500 mL approx. of lactose-containing milk followed by the measurement of their blood glucose levels prior to and later to the ingestion [9].', 'PBMJ, Published by Crosslinks International PublishersPBMJ VOL. 7 Issue. 2 February 2024Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 3:Table 1:Comparative analysis of blood glucose levels prior (baseline) and after the ingestion of lactose at different time intervals between LI and LT group. test and the p-values obtained among LI and LT patients after 30 and 60 minutes.The glycemic index (glucose levels) showed signiïcant correlation between two groups LI and LT after the intake of milk in comparison to baseline.This showed that glycemic index can be accounted as a reliable parameter in the assessment of lactose intolerance.Mean ± SDMean ± SDLT (Lactose atdifferent time intervals)Baseline96.5 ± 16.3139.8 ± 26.2134.8 ± 35.492.9 ± 12.40.330.0000170.00005105.8 ± 15.84101.4 ± 12.24Variablesp –valueLI(Lactose intolerant)Mean ± SD30 minutes60 minutesPresence of reducing sugar in stool was tested to categorize patients in two groups i-e lactose tolerant and lactose intolerant.', 'Based on the test results, out of 50 patients, 17 patients were diagnosed as lactose intolerant.However, 03 patients showed negative results despite of the persistent symptoms of LI (Figure 1).Figure 1:Prevalence of lactose intolerance on basis of fecal reducing substance.Upon measurement of the stool pH of ïfty patients, we found that the ones conïrmed as lactose intolerant had a slightly acidic pH (5.5 - 5.9) compared to the lactose tolerant (7.0 – 7.5) patients.Moreover, in our assessment, the most prevalent symptoms observed in the LI case included Loose motion (L/M) with mucus, weight loss, vomiting and abdominal distention.The statistical analysis indicated a signiïcant relationship between the LI condition and the height (L) and the number of pus cells (pc) found in the stool of the affected LI patients in comparison to lactose tolerant patients (Figures 2a-c).The obtained p-values were 0.03, 0.08, and 0.01 for height, body mass and the number of pus cells, respectively.Figure 2:Statistical signiïcance of physiological parameters2a:', 'Length, 2b:Mass and 2c:Presence of pus cells among LI and LT patients, respectively. p-value < 0.05 was considered as signiïcant.42Copyright © 2024.PBMJ, Published by Crosslinks International PublishersPBMJ VOL. 7 Issue. 2 February 2024Fecal reducing testLactose tolerantLactose IntolerantAnomalies30173Boxplot of LI length, LT length 1009080706050DataLILLTL(a)98765432Boxplot of LI Mass, LT MassDataLI MassLT Mass(b)20151050DataBoxplot of PC LI, PC LTpc LIpc LT(c)Yousuf M et al.,  DOI: https://doi.org/10.54393/pbmj.v7i02.1030Lactose Intolerance Among Diarrheal ChildrenText on page 4:C O N C L U S I O N SThe current study aimed to understand the clinical and demographic attributes among patients suffering from hypo-lactasia.The common symptoms included vomiting, abdominal distension, loose motion, and weight loss accompanied by the release of mucus in the stool of LI patients.The children suffering from such intolerance had shortened height and may present an increased number of pus cells in stool.', 'Catanzaro R, Sciuto M, Marotta F.Lactose intolerance:An update on its pathogenesis, diagnosis, and treatment.Nutrition Research. 2021 May; 89: 23-34. doi: 10.1016/j.nutres.2021.02.003.Robles L and Priefer R.Lactose intolerance:What your breath can tell you.Diagnostics. 2020 Jun; 10(6): 412. doi: 10.3390/diagnostics10060412.Heyman MB.Committee on Nutrition.Lactose intolerance in infants, children, and adolescents.Pediatrics. 2006 Sep; 118(3): 1279-86. doi: 10.1542/ peds.2006-1721.Beyerlein L, Pohl D, Delco F, Stutz B, Fried M, Tutuian R.Correlation between symptoms developed after the oral ingestion of 50 g lactose and results of hydrogen breath testing for lactose intolerance.Alimentary Pharmacology and Therapeutics. 2008 Apr; 27(8): 659-65. doi: 10.1111/j.1365-2036.2008. 03623.x.']'
        Output: 
        'The excerpts collectively highlight the clinical symptoms and diagnostic methods for lactose intolerance, emphasizing the reliability of clinical symptoms and self-reporting in diagnosing the condition. Key points include:

        1. Clinical symptoms such as "loose motion, weight loss, abdominal distention, and the presence of pus cells in stool" are significant indicators of lactose intolerance [The clinical symptoms observed among individuals affected by LI included loose motion, weight loss, abdominal distention, and the presence of pus cells in stool indicating the signs of infection].
        2. The study used various diagnostic methods, including the lactose tolerance test, stool pH, and reducing substance tests, to confirm lactose intolerance [Clinical analysis was performed using lactose tolerance test, Stool pH and reducing substance respectively].
        3. The presence of symptoms like "vomiting, abdominal distension, loose motion, and weight loss" was consistently observed in lactose intolerant patients [The common symptoms included vomiting, abdominal distension, loose motion, and weight loss accompanied by the release of mucus in the stool of LI patients].
        4. The study found a significant correlation between clinical symptoms and lactose intolerance, suggesting that these symptoms are reliable indicators [The statistical analysis indicated a significant relationship between the LI condition and the height (L) and the number of pus cells (pc) found in the stool of the affected LI patients in comparison to lactose tolerant patients].
        (Relevant)'
        Explanation: In this case, the chunks and hence summary oppose the idea of the statement where self reported and clinical diagnosis are unreliable in diagnosis of lactose intolerance and in fact it says they are reliable, which is what the statement is NOT taking about. Hence it opposes the statement and is hence relevant with the correct classification.

        Input:

        Statement: {statement}
        List of Excerpts that opposes the statement: {list_of_sieved_chunks}
````
### **Chunks**

The chunks retrieved by the retriever are displayed.

### **Sieved by GPT 4o**

The chunks whereby the noise are removed (irrelevant information) are displayed.

## **/udecide**

### **Using GPT 4o to edit the paper**
After the user chooses whatever updates they will like (replace, add, edit) by clicking **Finalize**, the chosen updates are sent to GPT 4o as well as the original text.


1) **Data cleaning with pandas**
I cleaned the data received using the function update_references() in [expert_decision](https://github.com/ajiayi-debug/referencesfinder/blob/main/backend/expert_decision.py). The function adds and removes references as well as add edits to the initially generated statement and citation extractions based on the user's choice. 

2) **Statement and citation cleaning**
Based on the clean data, I inserted the respective statements and references into GPT 4o with the following prompt to generate statements with their edited citations:

````
You are an advanced citation generator tasked with creating structured citations and references. Use the following document as your reference source:

    ----
    {text}
    ----
    The row is formatted as follows:
    [Statement with Author and year pair, Reference article names in a list]

    Based on the data provided in the row, generate citations and references in the same format as those in the document. If the row already contains the exact same citations and references as the document, simply repeat the same output. Otherwise, use the row's information to create new citations and references.
    For example: 
    In document;
    Statement with citation: ' A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance (Jellema et al., 2010).'
    Reference: 'Jellema P. et al. (2010). Lactose malabsorption and intolerance: a systematic review on the diagnostic value of gastrointestinal symptoms and self-reported milk intolerance. Q J Med; 103:555-572.'


    Your input from the row:
    ['A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhoea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance. (Salah M Bakry, Ziad Banoun, Ammar Abdulfattah, Fawaz M Alkhatib, Mussad Almhmadi, Mohammed Alharbi, Adel A Alluhaybi, M. O. Krenshi, Fahad Alharthi, S. Ekram (2023); Julia Leszkowicz, K. Plata-Nazar, A. Szlagatys-Sidorkiewicz (2022); Muhammad Yousuf, Beenish Khanzada, Mehvish Jabeen Channa, Autif Hussain Mangi, Fahim Ullah Khan (2024); Julia Leszkowicz, K. Plata-Nazar, A. Szlagatys-Sidorkiewicz (2022); Julia Leszkowicz, K. Plata-Nazar, A. Szlagatys-Sidorkiewicz (2022); Muhammad Yousuf, Beenish Khanzada, Mehvish Jabeen Channa, Autif Hussain Mangi, Fahim Ullah Khan (2024))',['Comparison of Knowledge of Lactose Intolerance and Cow’s Milk Allergy Among the Medical Students at Two Universities in Saudi Arabia', 'Can Lactose Intolerance Be a Cause of Constipation? A Narrative Review', 'Clinical Assessment and Demographic Insights of Lactose Intolerance Among Diarrheal Children at Hyderabad, Pakistan', 'Can Lactose Intolerance Be a Cause of Constipation? A Narrative Review', 'Can Lactose Intolerance Be a Cause of Constipation? A Narrative Review', 'Clinical Assessment and Demographic Insights of Lactose Intolerance Among Diarrheal Children at Hyderabad, Pakistan']]
    Your output:

    ['A meta-analysis reveals that clinical symptoms (abdominal pain, diarrhea) or self-reporting are not reliable indices for the diagnosis of lactose intolerance (Bakry et al., 2023; Leszkowicz et al., 2022; Yousuf et al., 2024).',['(Salah M Bakry et al., 2023). Comparison of Knowledge of Lactose Intolerance and Cow’s Milk Allergy Among the Medical Students at Two Universities in Saudi Arabia']].

    Take note that you replace the original references and citations with whatever is in the row. WHatever is in the row can include old and new references or just new references. Just follow suit.
    Row data:
    {row}

    **Output format**:
    ['Statement(citation)',['Reference 1',...]]
    Take note that even if single reference, still need quotation around it in a list

    Ensure the output strictly follows the format above, with accurate citations and references aligned to the style in the document.
````

For statements with edits, I used the following prompt to update the statements:
````
You are an advanced citation generator tasked with creating structured citations and references. Use the following document only as a style reference for formatting citations and references:
    ----
    {text}
    ----
    The row is formatted as:

    Edits: A text.
    References: A list of article names to be cited for the edits.

    Rules:
    1. Do Not Use Content from the Document:

        The document serves only as a style guide for formatting citations and references.
        Do not extract or infer content (statements or references) from the document unless explicitly specified.
    2. Use the Row Data Exclusively:

        Generate the updated statement and references using only the data provided in the row (Edits and References).
    3. Check for Proper Formatting:

        Ensure citations in the Edits follow the citation style in the document (e.g., "Author et al., Year").
        Ensure references in the References are formatted to match the style in the document.
    Output Requirements:

    Create the Edits with formatted citations. USE THE CONTENT IN THE EDIT ONLY FOR THE EDIT AND THE REFERENCE FOR THE CITATION
    Return the updated statement and reference list in the following format:
    Sample output:
    ['Edits (citations)', ['Reference 1', 'Reference 2']]

    Even if there is only one reference, it must be enclosed in a list.
    Ensure all citations and references strictly follow the format and style of the document   

    Input:
    {row}
````
3) **Chunking and updating**
The text is divided into two parts: the reference list and the main content. This segmentation helps ensure that GPT-4o does not hallucinate, as processing a large body of text in one go can lead to inaccuracies and loss of focus. 

**Updating the reference list:**

The text and the changes are sent into GPT 4o with the following prompts:

To extract the reference list:
````
You are a reference list locator. You locate the reference list and output the heading of the reference list as well as all references as it is. Make sure it is the exact wording.
    ----
    The text is:
    {text}
    ----
````
Edit the reference list:

````
You are a reference list editor. Edit the Reference list by:
    1. Removing references found in the Reference removal list.
    2. Adding references found in the Reference addition list.

    ### Instructions:
    - Make sure edits to the reference list follows the referencing style in the reference list
    - Remove duplicates in the final list
    - Ignore references in the removal list that do not exist in the Reference list.
    - Ignore references in the addition list that already exists in the Reference list.
    - Add new references at the end of the Reference list if they are not already present.

    ### Example:

    #### Input:
    Reference list:
    - Smith, J. (2020). Title of Reference 1.
    - Doe, J. (2019). Title of Reference 2.
    - Brown, A. (2018). Title of Reference 3.

    Reference removal list:
    - Doe, J. (2019). Title of Reference 2.

    References addition list:
    - White, B. (2021). Title of Reference 4.
    - Brown, A. (2018). Title of Reference 3.

    #### Output:
    Reference list:
    - Smith, J. (2020). Title of Reference 1.
    - Brown, A. (2018). Title of Reference 3.
    - White, B. (2021). Title of Reference 4.

    ---

    ### Input:
    Reference list:
    {reference_list}

    Reference removal list:
    {remove_list}

    References addition list:
    {add_list}

    ---

    ### Output:
    Reference list:
````

Finally, the edited reference list replaces the reference list in the text.

**Updating the text content**
For replacement and additions:
The text and the full list of the statement and citations (with all updates) are inserted into GPT 4o with the following prompt:
````
You are a text editor. You edit the following text:
    {text}
    Your input: [Statement(citation),...]

    Your task:
    1. Locate the statement in the text
    2. Replace the statement and it's citation in the text with the statement and it's citation in the list
    3. Output the text with the inserted edits

    Input: {new_statements}
    Output:
````
For edits:
The text and the full list of the statement and citations (with all updates) are inserted into GPT 4o with the following prompt:
````
You are a text editor. You edit the following text:
    {text}
    Your input: [[Statement to place edit behind (put behind it's citation as well),edit (with citation), reference],...]

    Your task:
    1. Locate the statement in the text
    2. Insert the edit with it's citation behind the statement and the statement's citation
    3. Output the text with the inserted edits

    Input: {list}
    Output:
````

And finally, the user receives the updated output in the form of a .txt file.

