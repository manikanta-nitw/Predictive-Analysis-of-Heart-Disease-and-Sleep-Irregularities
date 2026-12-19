# Heart disease and sleep analysis in KNIME

[Workflow](./IMAGES/Knime-WorkFlow.jpg) · [ROC curve](./IMAGES/ROC-Knime.jpg) · [Scoring output](./IMAGES/Results.jpg)

![KNIME workflow with the preparation, modelling and scoring nodes](./IMAGES/Knime-WorkFlow.jpg)

## Read the workflow from left to right

| Stage | Nodes | Question |
|---|---|---|
| Prepare | CSV Reader, Column Filter, Missing Value | Which fields are available for analysis? |
| Transform | Rule Engine, Partitioning | Which records are reserved for testing? |
| Fit | Random Forest Learner and Predictor | What label does the model assign? |
| Compare | Scorer, Joiner, CSV Writer | Where do predictions differ from recorded labels? |

<details><summary>Inspect the data flow</summary>

![Data flow](./IMAGES/Knime-dataflow.jpg)

</details>

## Results

<table><tr><td width="50%"><img src="./IMAGES/ROC-Knime.jpg" alt="ROC curve from KNIME"/></td><td><img src="./IMAGES/Results.jpg" alt="Scorer output"/></td></tr></table>

The two datasets describe different populations. This exploratory project does not establish a causal relationship between sleep and cardiovascular outcomes or validate a clinical tool.

## References

Sleep & Lifestyle Dataset (Kaggle):
https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset

Heart Disease Dataset (Kaggle):
https://www.kaggle.com/datasets/aasheesh200/framingham-heart-study-dataset

---

[Manikanta Mommileti](https://github.com/manikanta-nitw) · [Project directory](https://github.com/manikanta-nitw#project-directory)
