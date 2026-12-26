# Customer Segmentation Analysis

This repository contains the completion of the Customer Segmentation Analysis task for the Oasis Infobyte Data Analytics Internship. The project uses RFM (Recency, Frequency, Monetary) metrics combined with K-Means clustering to group customers into distinct behavioral segments for targeted marketing strategies.

### Methodology & Workflow
1. **Data Preprocessing:** Cleaned transactional data to calculate Recency (days since last purchase), Frequency (total number of transactions), and Monetary value (total spend) for each customer.
2. **Feature Scaling:** Applied standard scaling to normalize the RFM metrics before clustering.
3. **Segmentation:** Executed K-Means clustering to categorize customers into four distinct segments.
4. **Export:** Saved the segmented customer data to `customer_segmentation_kmeans.csv`.

### Customer Segment Profiles & Insights
The analysis revealed four distinct customer groups with the following average characteristics:

* **Cluster 3: Champions (1,171 customers)**
  * *Profile:* Lowest recency (~15 days), highest frequency (~10 transactions), and highest monetary spend (~$5,568). Your most valuable bedrock customers.
* **Cluster 1: Potential Loyalists (979 customers)**
  * *Profile:* Moderate recency (~80 days) with high frequency (~3.6 transactions) and strong monetary value (~$1,532).
* **Cluster 0: Recent Customers (693 customers)**
  * *Profile:* Low recency (~22 days) indicating recent activity, but lower frequency (~1.6 transactions) and spend (~$388).
* **Cluster 2: Lost Customers (1,495 customers)**
  * *Profile:* Highest recency (~193 days), lowest frequency (~1.3 transactions), and lowest monetary score (~$416). Dormant accounts.

### Strategic Marketing Recommendations

**For Champions (Cluster 3):**
* Enroll them in a VIP exclusive loyalty program.
* Provide early access to new product releases.
* Encourage brand advocacy through referral reward incentives.

**For Potential Loyalists (Cluster 1):**
* Implement automated replenishment reminders.
* Cross-sell complementary products based on past purchases.
* Deploy personalized lifecycle nurture campaigns.

**For Recent Customers (Cluster 0):**
* Send targeted onboarding email sequences.
* Offer a limited-time incentive for a second purchase to build habit.
* Gather feedback to ensure initial satisfaction.

**For Lost Customers (Cluster 2):**
* Execute a final, high-value win-back re-engagement campaign.
* If unresponsive, suppress from regular promotional sends to optimize marketing ROI.

### Repository Structure
* `Untitled.ipynb`: Jupyter Notebook containing the complete data cleaning, exploration, clustering, and visualization code.
* `customer_segmentation_kmeans.csv`: The final processed dataset containing assigned cluster labels and RFM scores for each customer.
