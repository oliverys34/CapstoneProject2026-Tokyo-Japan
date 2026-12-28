# 1.Cleaning the raw, AI-generated data
I wanted to keep the AI-generated data as close to the original as possible, especially for the steps required later for the semantic signature. I decided to do this cleaning process with ChatGPT 6.2 with the following prompt:
“Please take the following excel file. Ignore the sheet “diccionary”. For all the other sheets, on each of them there is a column called “description”. In the column, there are texts which represent each perspective. Please do the following for the texts without actually changing the sentence structures and any words:
1.	Cut off all incomplete sentences at the end of the descriptions.
2.	Resolve all the Markdown formatting (such as **word** for example).
3.	Resolve all the LateX formatting.”

# 2.Place name extraction
I needed to extract the place names and the named entities. In order to keep everything in the same file, I created two additional columns called “place names” and “named entities” to the right-hand side of the column “description”. For this step, I chose the suggested option of using an LLM to extract them from the individual descriptions using a prompt, mainly because the other options just didn’t work. The following prompt was used together with the excel file resulting from the prior step:
"Take this excel file and for each sheet besides “diccionary” add four new columns on the right-hand side of the column “description”. The first one is called “place names (all)”. The second one is called "place names (unique)" The third one is called “named entities (all)”. The fourth one is called "named entities (unique).
Extract all place names inside the “description” columns, and for each cell put each and every place name inside the new column “place names (all)” on its right. That includes duplicates of the place names inside the same description. Then afterwards put the unique place names in the column "place names (unique)" without the duplicates.
Extract all named entities excluding geographic place entities inside the column “description”, and for each cell put the all the named entities inside the new column “named entities (all)” on its right. That includes duplicates of the named entities inside the same description. Then afterwards put the unique named entities in the column "named entities (unique)" without the duplicates."
Afterwards I went through the new excel file in order to find some anomalies. I did find some which I then removed.





# 3.Name normalization (for spatial signature)
For the exclusion of the selected city and country, I used the following prompt together with the last output: 
“Please take the following excel file and in the columns “place names (all)”, “place names (unique), “named entities (all)”, and “name entities (unique)” remove any mentions of Tokyo and Japan whenever it’s alone and not part of a compound place name or named entity.”
Afterwards, I still needed to standardize the extracted place names and named entities. I achieved this with the following prompt in combination with the other output: 
“Please take the output and standardize the entries in “place names (all)”, “place names (unique)”, “named entities (all)” and “named entities (unique)”. That means if there are terms which are the same thing, e.g. “Tokyo Museum” and “The Tokyo Museum”, please standardize them to one term across all terms in the columns “place names” and “named entities”.”
