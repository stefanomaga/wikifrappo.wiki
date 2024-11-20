# DynamoDB

## Create Table

**AWS Management Console**
To create a new `Music` table using the DynamoDB console:

1. Sign in to the AWS Management Console and open the DynamoDB console at **https://console.aws.amazon.com/dynamodb/**.
2. In the left navigation pane, choose **Tables**.
3. Choose **Create table**.
4. Enter the **Table details** as follows:

    a. For **Table name**, enter `Music`.

    b. For **Partition key**, enter `Artist`.

    c. For **Sort key**, enter `SongTitle`.

5. For **Table settings**, keep the default selection of **Default settings**.
6. Choose **Create table** to create the table.
7. Once the table is in `ACTIVE` status, we recommend that you enable **Point-in-time backups for DynamoDB** on the table by performing the following steps:

    a. Choose the table name to open the table.

    b. Choose **Backups**.

    c. Choose **Edit** in the **Point-in-time recovery (PITR)** section.

    d. On the **Edit point-in-time recovery settings** page, choose **Turn on point-in-time recovery**.

    e. Choose **Save changes**.

[Step 1: Create a table in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/getting-started-step-1.html)
