Welcome to the nf-cascade wiki!

Difficulty: Intermediate
: [Guided example for nf-core style pipelines](Guided-Example-‐-Nf‐core-style-workflow)

Difficulty: Advanced
: [Guided Example for general pipelines](Guided-Example-%E2%80%90-General-pipeline)

Technical details
: [The tricks behind the implementation](Technical-details)

## General principle

```mermaid
graph TD
    copyModule[Copy Module Code] --> include[Include module in workflow]
    include --> supplyInputs[Supply channel inputs]
    supplyInputs --> test[Test the first process]
    test --> nextModule[Include the next module]
    nextModule --> extractSamplesheet[Extract the samplesheet]
    nextModule --> makeSamplesheet[Make the samplesheet]
```