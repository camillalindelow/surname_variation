The code files in this repo was developed for investigating researchers changing or adding surnames, and how this is visible in bibliographic databases.

The files are numbered because files from one code form the input for the next code.

The first file collects possible candidates for surname variation from the Swedish data source DiVA. Input file/s for this code has to be collected manually, more info in the file. 
After the code is executed, the names have to be investigated manually for name changes (there are a lot of false positives). The code also produce a sample of researchers with no indication
of name change. This file also has to be vetted for possible candidates. When this work has resulted in csv-file/s with the column headings :

first_name string
name_gender m/f/u, (based on first name)
name_variation string, (s=single, a=added surname, c=changed surname)
localid string
authorityid string
include y/n, (whether to include or not, for example if it turns out the publs of the chosen author have many authors making it difficult tot track that particular author)
orcid_alt_names y/n, (based on orcid-data, added manually later)
wos_researcher_id string, (added manually based on Web of Science searches)
comments string, (comments, like why the researcher is eventually excluded)

The selected researchers authorityid is used to collect their publications with another DiVA search string (in code file 2). All these files (one per author) makes up the input for code file 2.
This file summarises publication statistics for the researchers as well as preparing files for OpenAlex, WoS and ORCID API calls.

Code files numbered 3-5 collects data from OpenAlex (API key needed), Web of Science (subscription and API key needed) and ORCID. The files collected from OpenAlex and Web of Science needs a check
whether the DiVA author position is the correct. This is done manually in the files produced by code files 6-7.

Code file 8 prepare the collected and sometimes manually corrected files produced by the other files into one file.

Finally, code file 9 prepares data for the article, including figures.
