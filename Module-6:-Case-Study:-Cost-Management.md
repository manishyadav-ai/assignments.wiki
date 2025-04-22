**Problem Statement**:
ABC Corp. is a medium-sized company that uses AWS cloud services extensively for its operations. As the company grows, it becomes crucial to manage its AWS spending efficiently. ABC Corp. wants to set up AWS Budgets to monitor and control its AWS spending across different departments and projects.

**Objective**:
To set up AWS Budgets to monitor and control AWS spending effectively, ensuring that ABC Corp. stays within its budgeted limits and can identify and address any cost overruns promptly.

**Requirements**:
  * Set a budget that alerts you when you exceed (or are forecasted to exceed) your budgeted cost amount.
  * Also, set a budget that alerts you when you are forecasted to exceed your budgeted usage amount

**Solution**

1. Create a Cost Budget (Based on Cost Amount)
    * Go to the AWS Budgets console:
      * AWS Console > Billing > Budgets > Create budget
    * Select Budget Type:
      * Choose Cost budget.
      * Click Next.
   * Set Budget Details:
      * Name: Monthly-DeptA-Cost-Budget
      * Period: Monthly
      * Budget Scope: Choose linked accounts, services, or tags (like department tags)
      * Budgeted amount: e.g., 000
   * Configure Alerts:
     * Alert #1: Actual cost exceeds 80%
       * Threshold: 80%
       * Based on: Actual
       * Notification: Add email addresses or SNS topic.
     * Alert #2: Forecasted cost exceeds 100%
       * Threshold: 100%
       * Based on: Forecasted
       * Notification: Same as above.
   * Review and Create Budget

2. Create a Usage Budget (Based on Usage Metrics)
   * Go to Create Budget again.
     * Select Budget Type:
     * Choose Usage budget
     * Click Next
   * Set Budget Details:
     * Name: Monthly-DeptA-Usage-Budget
     * Period: Monthly
     * Usage Type: Select a usage metric (e.g., EC2 Running Hours, S3 Storage GB)
     * Budgeted usage amount: e.g., 10,000 hours
     * Configure Alerts:
   * Alert #1: Forecasted usage exceeds 100%
    * Threshold: 100%
    * Based on: Forecasted
    * Notification: Add email or SNS topic
   * Review and Create Budget



![image](https://github.com/user-attachments/assets/e6494fc0-3d45-4d0b-9981-df1885facf94)

![image](https://github.com/user-attachments/assets/cc0bc3e1-ff3f-462f-b4d4-9ac48dd5adc0)


![image](https://github.com/user-attachments/assets/6e25d94a-e840-4f77-aad7-5879892cd5ac)

![image](https://github.com/user-attachments/assets/37c437a9-4944-436e-bc03-e2b062be4eef)

