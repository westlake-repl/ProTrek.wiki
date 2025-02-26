## What is the limitation of ProTrek?
ProTrek gives reasonable predictions in most cases for a broad range of natural proteins, but it may fail in:
- **De novo proteins**

ProTrek's pre-training data derived from the [UniProt website](https://www.uniprot.org/), which contains most natural proteins. Therefore the knowledge that ProTrek has learnt from the natural proteins may not be applicable to the short human-crafted de novo proteins.

- **Fine-grained text descriptions**

ProTrek can give accurate predictions of proteins' functions but may lose accuracy in fine-grained areas. For instance, it can predict a 

asdasd

## Why does the ProTrek server run slower than described in the paper?
Currently, our service is deployed on rented servers, with retrieval performance constrained by hardware limitations (e.g., memory size and the number of CPU cores) as well as network communication delays. We are actively working to enhance our service for improved performance and user experience.

## Are protein sequences in the databases accurate?
Please note that the protein sequences retrieved from the metagenomic databases (OMG_prot50, GOPC) may not always be fully accurate. This is due to inherent limitations in metagenomic sequencing and annotation such as sequencing and assembly errors. ProTrek is designed to efficiently search and retrieve proteins based on available data, so we recommend further validation before experimental use.