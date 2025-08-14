## What do the different ProTrek matching scores signify, and how should they be interpreted?

The ProTrek matching score represents the proximity of two objects in the embedding space.  The protein-text score (including both protein-to-text and text-to-protein directions) measures the semantic relevance between a protein and its functional description. Scores above 15 typically indicate good relevance, scores above 18 suggest strong relevance, while scores below 10 mostly indicate low relevance.  The sequence-sequence score reflects the distance between two proteins on their sequence embedding space, however, even proteins with dissimilar sequences (e.g. <30% sequence identity) may still score highly if they share highly similar structures or functions. This is because the ProTrek's contrastive learning mechanism which forges tight associations among SSF (sequence-structure-function) by converging genuine sample pairs (sequence-structure, structure-function, and sequence-function) while simultaneously diverging negative samples within the latent space. In our experience,  a sequence-sequence score > 45 often indicates a very high relevance, while < 20 usually indicates low relevance (For your reference, the highest score for sequence-to-sequence is about 54, while the lowest score is about 10-15). 

To understand the range and implications of the different scoring types, compare random pairs (used to determine the lower threshold) to true pairs (used to determine the upper threshold). For example, when performing a structure-to-sequence search, you can use known true matches to estimate the highest possible score (our reference value: 27-37)  and use mismatched pairs to understand the minimum baseline score (our reference value: 5-10). This can be done using the "Compute similarity score between two modalities" option at the bottom of the interface.

However, these thresholds are not absolute and may depend on the specific scenarios. We also recommend users to refer to the rankings of the results rather than only the scores.

We provide a way to see how a matching score ranks in the database to judge whether it is good or not.


## First
![393245198-b80f0472-8d8a-41ad-891f-230266a069fb](https://github.com/user-attachments/assets/3e1eb55b-b379-4910-a7be-a88c4d5d3348)

## Then
![abb1b25a93555e08071b1848341fb48](https://github.com/user-attachments/assets/a208d2d2-0777-42be-9a9a-ac3fe6c1c8b6)

