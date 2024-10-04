Welcome to the nf-cascade wiki!

See [the guided example for how to get started](Guided-Example-‐-Nf‐core-style-workflow)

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