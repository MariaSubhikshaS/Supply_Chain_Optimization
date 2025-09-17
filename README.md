# Supply_Chain_Optimization

Supply chain analytics plays a crucial role in enabling data-driven decisions across industries like manufacturing, retail, healthcare, and logistics. It involves gathering, analyzing, and interpreting data about the flow of goods and services from suppliers to end customers.

Dataset: https://www.kaggle.com/datasets/amirmotefaker/supply-chain-dataset

The dataset collected from a Fashion and Beauty startup. The dataset is based on the supply chain of Makeup products. Below are all the features in the dataset:

Product Type, SKU, Price, Availability, Number of products sold, Revenue generated, Customer demographics, Stock levels, Lead times, Order quantities, Shipping times, Shipping carriers, Shipping costs, Supplier name, Location, Lead time, Production volumes, Manufacturing lead time, Manufacturing costs, Inspection results, Defect rates, Transportation modes, Routes, Costs

Findings:
Features such as Price, Revenue Generated, and Discount are positively skewed, indicating that most items have lower values while a few high-value items dominate revenue

Random Forest model achieved an accuracy: ~85% 

Strong precision and recall for high-value items

Confusion matrix shows the model correctly identifies most high-value products

Higher-priced items with higher revenue dominate the high-value category, providing actionable insights for inventory, pricing, and marketing
