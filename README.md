# CapstoneProject2026-Tokyo-Japan



# 1. Overview

Capstone Project 2026 for the city of Tokyo, Japan. It uses methods such as AI-generation of perspectives, Named Entity Recognition, Geocoding, Kernel Density Estimation, Jaccard Index, and Cosine Similarity. In the course of this project, the AI-generated perspectives and collected human sources constitute the main focus of the work. 

# 2. Study Area
The study area for this particular project, Tokyo, Japan, was chosen from a list of cities provided to the students by the lecturers of this course. There weren't any instructions on what constitutes Tokyo, and because of that, there was a certain degree of ambiguity in the decision to choose what the exact boundaries should be. 

After visualizing all the places from the AI-generated and human data inside ArcGIS and seeing that there are points outside of the 23 special wards, the decision was made to use the boundaries of Tokyo as a prefecture. This includes what one usually associates with Tokyo, the aforementioned 23 special wards in the East of the prefecture, and Western Tokyo, also known as the Tama area.

# 3. Data and File Description
There are mainly two different types of data utilized in the course of this project: AI-generated descriptions and human data, collected from different sources. 

The data in its raw form is available in the folder ["raw data"](https://github.com/oliverys34/CapstoneProject2026-Tokyo-Japan/tree/main/data/raw%20data). For the spatial and semantic signature tasks, there are different datasets which differ slightly in the way the extracted place names and named entities were handled. 

For the KDE maps, for example, the mentions of Tokyo, Japan, and any places outside of the study area were removed (folder: ["data for spatial signature"](https://github.com/oliverys34/CapstoneProject2026-Tokyo-Japan/tree/main/data/data%20for%20spatial%20signature)). 

Since these mentions are important for the semantic signature, they were retained in a separate dataset for the semantic tasks (folder: ["data for semantic signature"](https://github.com/oliverys34/CapstoneProject2026-Tokyo-Japan/tree/main/data/data%20for%20semantic%20signature)). 

The processing of the raw excel file for the AI-generated perspectives is written down in the document ["Notes for the data cleaning process of the AI-generated perspectives"](https://github.com/oliverys34/CapstoneProject2026-Tokyo-Japan/blob/main/Notes%20for%20the%20data%20cleaning%20process%20of%20the%20AI-generated%20perspectives.md).

The folder structure looks as following:
```text
.
├── data/
│   ├── data for semantic signature/
│   │   ├── human/
│   │   └── llm/
│   ├── data for spatial signature/
│   │   ├── human/
│   │   └── llm/
│   └── raw data/
│       ├── raw human data/
│       └── raw llm data/
├── results/
│   ├── semantic signature/
│   │   ├── human/
│   │   ├── human_human/
│   │   ├── llm/
│   │   │   ├── cross_configuration_cosine similarity/
│   │   │   ├── cross_perspective_cosine similarity/
│   │   │   └── cross_perspective_jaccard_index/
│   │   └── llm_human/
│   │       ├── cosine_similarity/
│   │       └── jaccard_index/
│   │           ├── AI-Human Jaccard Index named entities/
│   │           └── AI-Human Jaccard Index places/
│   └── spatial signature/
│       ├── human/
│       └── llm/
├── Notes for the data cleaning process of the AI-generated perspectives.md
└── README.md
```

# 4. Methods and Procedures
This project utilizes methods such as AI-generation of perspectives, Named Entity Recognition, Geocoding, Kernel Density Estimation, Jaccard Index, and Cosine Similarity. AI was used in several of the steps, such as creating code and preprocessing, for example. The AI usage can be seen here in the data preprocessing:

# a) Data Collection (LLM-generation of the perspectives and collection of the human data):

The perspectives were generated using the u:ai API key in combination with a code provided to us by the lecturers. To fit the purposes of this project and automize the process, the code was modified to generate the perspectives in batches of 5.

The human data was collected by manually searching online for interesting sources.

# b) Data Cleaning:

The perspectives were cleaned, mainly cutting off unfinished sentences and resolving some weird formatting. The content of the perspectives were NOT changed in that process.

For the human data, the relevant texts were copied from their respective websites and forums. Tags, user names, and similar things were manually removed without changing the contents of the texts.

# c) Place Name and Named Entity Extraction:

This was done by utilizing GPT-6.2. The lecturers recommended using GPT-5.5 in the slides, but since it wasn't available at the time of the extraction, and there wasn't any credit left on the API key, GPT-6.2 was utilized. The prompts can be found in the document ["Notes for the data cleaning process of the AI-generated perspectives"](https://github.com/oliverys34/CapstoneProject2026-Tokyo-Japan/blob/main/Notes%20for%20the%20data%20cleaning%20process%20of%20the%20AI-generated%20perspectives.md).

# d) Removal of Tokyo, Japan, and Other Places Outside of the Study Area:

This was done by utilizing GPT-6.2 again. This resulted in a excel file useable for the Spatial Signature.

# e) Name Normalization of the Place Names and Named entities:

GPT-6.2 was given several examples on how to normalize the terms in the prompt. After it did the task, the file was manually checked for some obvious mistakes. 


# 5. License and Usage Conditions
All original datasets, visualizations, and analytical outputs created as part of this Capstone Project are made available under the Creative Commons Attribution 4.0 International License (CC BY 4.0), insofar as the author holds the relevant rights.

Descriptions generated entirely by artificial intelligence are provided without any claim to exclusive copyright by the author.

Descriptions obtained from human-written sources, as well as any other third-party content, are not covered by the project's license. Such materials remain subject to their original copyright provisions, licensing agreements and terms of use.

# 6. Related Sources
Britannica: https://www.britannica.com

Reddit: https://www.reddit.com/

Tripadvisor: https://www.tripadvisor.at/

Wikipedia: https://en.wikipedia.org/

Wikitravel: https://wikitravel.org/en

For the boundaries used in the KDE maps: https://data.humdata.org/dataset/cod-xa-jpn#data-and-resources 
