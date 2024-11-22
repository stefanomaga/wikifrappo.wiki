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

## Write Data

**AWS Management Console**
Follow these steps to write data to the Music table using the DynamoDB console.

1. Open the DynamoDB console at **https://console.aws.amazon.com/dynamodb/**.
2. In the left navigation pane, choose **Tables**.
3. On the **Tables** page, choose the Music table.
4. Choose **Explore** table items.
5. In the **Items returned** section, choose **Create item**.
6. On the **Create item** page, do the following to add items to your table:

    a. Choose **Add new attribute**, and then choose **Number**.

    b. For Attribute name, enter `Awards`.

    c. Repeat this process to create an `AlbumTitle` of type **String**.

    d. Enter the following values for your item:

        i. For **Artist**, enter `No One You Know`.

        ii. For **SongTitle**, enter `Call Me Today`.

        iii. For **AlbumTitle**, enter `Somewhat Famous`.

        iv. For **Awards**, enter `1`.

7. Choose **Create item**.
8. Repeat this process and create another item with the following values:

    a. For **Artist**, enter `Acme Band`.

    b. For **SongTitle** enter `Happy Day`.

    c. For **AlbumTitle**, enter `Songs About Life`.

    d. For **Awards**, enter `10`.

9. Do this one more time to create another item with the same **Artist** as the previous step, but different values for the other attributes:

    a. For **Artist**, enter `Acme Band`.

    b. For **SongTitle** enter `PartiQL Rocks`.

    c. For **AlbumTitle**, enter `Another Album Title`.

    d. For **Awards**, enter `8`.

[Step 2: Write data to a DynamoDB table](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/getting-started-step-2.html)

## Service Endpoints

**DynamoDB**
Newer versions of the AWS SDK connect to Amazon DynamoDB using the AWS-account-based endpoints listed below. For more information, see **Account-based endpoints**.

Asia Pacific (Sydney) | ap-southeast-2 | dynamodb.ap-southeast-2.amazonaws.com account-id.ddb.ap-southeast-2.amazonaws.com | HTTP and HTTPS

[Amazon DynamoDB endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ddb.html)

# S3

## Web Applications

**Web applications on Amazon S3**
**If your web application is static, it may be easier or cheaper to host it on Amazon Simple Storage Service (S3) instead of an EC2 instance. In S3, you can store sets of files in web-accessible folders, called buckets. **
**S3 allows you to designate any bucket as a website.** 
You define an index document (in other words, a start page) and a policy stating who can access the site. 
You can then interact with your pages from the bucket as if they were hosted on a traditional web server.

> Not all web applications are appropriate for S3. If your app uses a server-side scripting language such as PHP, JSP, or ASP.NET, then you should host the app on your own EC2 instance. 
> However, client-side scripting languages such as JavaScript are appropriate for S3. 
> Applications built with the out-of-the-box Esri Web APIs and viewers should work on S3.

> A benefit of hosting your page in S3 is the potential to use the Amazon CloudFront delivery service. 
> This is an Amazon web service that hosts your content on various servers around the world, optimizing your file delivery speed among geographically dispersed users.

## Create Website

[Create Website Using Amazon S3 Bucket | AWS Cloud Practitioner Series](https://www.youtube.com/watch?v=v_8GcKZNFYM)

## Deploy React Application

[Deploy Your React Application to AWS S3](https://www.youtube.com/watch?v=lQLzKvYK2vI)
