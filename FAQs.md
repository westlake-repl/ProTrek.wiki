## What is the limitation of ProTrek?
ProTrek provides reliable predictions in most cases across a broad range of natural proteins, but it may face limitations in the following areas:
- **De novo proteins**

ProTrek’s pre-training data is derived from the [UniProt website](https://www.uniprot.org/), which primarily includes natural proteins. As a result, the knowledge ProTrek has gained from these natural proteins may not be directly applicable to short, human-designed de novo proteins.

- **Fine-grained text descriptions**

While ProTrek can accurately predict the general functions of proteins, it may lose precision in more detailed aspects. For example, it can successfully identify a fluorescent protein but may fail to specify the exact color it reflects. This is likely due to ProTrek’s focus on the overall function of the protein, which may cause it to overlook finer details in text descriptions.”

## Why does the ProTrek server run slower than described in the paper?
Currently, our service is deployed on rented servers, with retrieval performance constrained by hardware limitations (e.g., memory size and the number of CPU cores) as well as network communication delays. We are actively working to enhance our service for improved performance and user experience.

## Are protein sequences in the databases accurate?
All protein sequences are sourced from [official databases](https://github.com/westlake-repl/ProTrek/wiki/Database-introduction), and the accuracy of the proteins is dependent on the quality of these original databases. ProTrek is designed to efficiently search and retrieve proteins based on the available data; however, we recommend further validation prior to experimental use.