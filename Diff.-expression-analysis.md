<p float="left">
  <img src="https://user-images.githubusercontent.com/82644958/168262971-9ca5261d-7fdf-49e9-a62b-1e670eb40add.png" width="400" />
  <img src="https://user-images.githubusercontent.com/82644958/168262963-be96de7e-0fec-4cc3-b1e7-0810f62532d2.png" width="400" /> 
</p>

The process is made by analyzing the condition of mineral vs continuous and through this, the log2 fold change is computed as log2(mineral/continuous). This means that a positive value indicates that the feature is expressed more in the **mineral** culture and a negative indicates that the feature is expressed more in the **continuous** culture.

![plot_counts](https://user-images.githubusercontent.com/82644958/168262970-4f3b16b1-f6c5-4eb3-896d-7eb140944c24.png)

- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?