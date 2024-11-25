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

# EC2

## Launch

[AWS How to Launch an EC2 instance? - Step by Step tutorial (Part-4)](https://www.youtube.com/watch?v=2zeoNC4cdTA)

## Deploy

### Build App

**Building Your Application**
Next, let's build our Spring Boot application. 
Open a terminal window and navigate to your project's root directory. 
Run the following Maven command to build a JAR file:

    mvn clean package

> This command compiles your code, runs tests, and packages everything into a JAR file located in the target directory.

### Install Java & Deploy App

**Installing Java and Deploying the Application**
Once your instance is up and running, SSH into it and install Java using the following commands:

    sudo yum update -y
    sudo yum install java-1.8.0-openjdk-devel -y

Now, transfer your JAR file to the EC2 instance using SCP or any preferred method, and then execute the following command to run your Spring Boot application:

    java -jar your-application.jar

> Replace your-application.jar with the name of your JAR file.

### Security Groups

**Configuring Security Groups**
> To allow inbound traffic to your EC2 instance, configure the security group associated with your instance to allow inbound traffic on port 8080 (or the port your application is running on) from anywhere (0.0.0.0/0).

### Access App

**Accessing Your Application**
> Finally, navigate to your EC2 instance's public IP address or domain name followed by the port your application is running on (typically port 8080) in your web browser. 
> You should see your Spring Boot application up and running, ready to greet you with a friendly "Hello, AWS!" message.

[Deploying Spring Boot Applications with AWS](https://www.linkedin.com/pulse/deploying-spring-boot-applications-aws-arjun-araneta-u3zec/)

## Java JDK

[How to download install and configure Java jdk 21 on Amazon Linux 2022/2023 | 2024 updated](https://www.youtube.com/watch?app=desktop&v=1K2W_RNxh3Y)

## SCP

**To use SCP to transfer files between your computer and your instance**
1. Determine the location of the source file on your computer and the destination path on the instance. In the following examples, the name of the private key file is `key-pair-name.pem`, the file to transfer is `my-file.txt`, the username for the instance is ec2-user, the public DNS name of the instance is `instance-public-dns-name`, and the IPv6 address of the instance is `instance-IPv6-address`.

    * (Public DNS) To transfer a file to the destination on the instance, enter the following command from your computer.

        `scp -i /path/key-pair-name.pem /path/my-file.txt ec2-user@instance-public-dns-name:path/`

    * (IPv6) To transfer a file to the destination on the instance if the instance has an IPv6 address, enter the following command from your computer. The IPv6 address must be enclosed in square brackets (`[ ]`), which must be escaped (`\`).

        `scp -i /path/key-pair-name.pem /path/my-file.txt ec2-user@\[instance-IPv6-address\]:path/`

2. If you haven't already connected to the instance using SSH, you see a response like the following:

    `The authenticity of host 'ec2-198-51-100-1.compute-1.amazonaws.com (10.254.142.33)' can't be established.`

(Optional) You can optionally verify that the fingerprint in the security alert matches the instance fingerprint. For more information, see **(Optional) Get the instance fingerprint**.
Enter `yes`.

3. If the transfer is successful, the response is similar to the following:

    `Warning: Permanently added 'ec2-198-51-100-1.compute-1.amazonaws.com' (RSA) to the list of known hosts.`

4. To transfer a file in the other direction (from your Amazon EC2 instance to your computer), reverse the order of the host parameters. For example, you can transfer `my-file.txt` from your EC2 instance to the a destination on your local computer as `my-file2.txt`, as shown in the following examples.

    * (Public DNS) To transfer a file to a destination on your computer, enter the following command from your computer.

        `scp -i /path/key-pair-name.pem ec2-user@instance-public-dns-name:path/my-file.txt path/my-file2.txt`

    * (IPv6) To transfer a file to a destination on your computer if the instance has an IPv6 address, enter the following command from your computer. The IPv6 address must be enclosed in square brackets (`[ ]`), which must be escaped (`\`).

        `scp -i /path/key-pair-name.pem ec2-user@\[instance-IPv6-address\]:path/my-file.txt path/my-file2.txt`

[Transfer files to a Linux instance using SCP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/linux-file-transfer-scp.html)

## SSH

> Everything was fine in the AWS configuration, I just had to change the port in the security group to another (port 22 is blocked by default in some cases) and within EC2 I edited the configuration regarding the port, restarted the service and connected successfully.

[Connection timed out when i try connect to EC2 via SSH on port 22 from my machine](https://stackoverflow.com/questions/78110128/connection-timed-out-when-i-try-connect-to-ec2-via-ssh-on-port-22-from-my-machin)

## RUN

> Keep the application running after closing the terminal: 
> By default, when you close the SSH session or terminal, the application running in the foreground will terminate. 
> To keep it running, you can use tools like `nohup` or `screen`.

* Using `nohup`: Run the JAR file with nohup and redirect the output to a log file. This will detach the process from the current session.

    nohup java -jar file.jar > application.log &

[how to deploy a spring jar file on amazon ec2 instance so it can run even we close the terminal?](https://medium.com/@intruder2021/how-to-deploy-a-spring-jar-file-on-amazon-ec2-instance-so-it-can-run-even-we-close-the-terminal-2aa0efa09ac8)

# ACM

## Configure Certificate

[How can I configure ACM certificates for my website hosted on an EC2 instance?](https://www.youtube.com/watch?v=5cEPIWrWuXo)

## Import Certificate

[Importing SSL Certificate to AWS Certificate Manager | How to add an SSL certificate to AWS ACM](https://www.youtube.com/watch?v=wgfl_aOA4D8)

# Root Access Key

**How to Retrieve Root Access Keys**
1. Go to **Amazon Web Services** console and click on the name of your account (it is located in the top right corner of the console). Then, in the expanded drop-down list, select **Security Credentials**.
2. Click the **Continue to Security Credentials** button.
3. Expand the **Access Keys (Access Key ID and Secret Access Key)** option. You will see the list of your active and deleted access keys. **Note:** You cannot retrieve the existing secret key. You can see the AWS secret access key only once immediately after creating. So, in order to get a secret key, you will need to create a new one.
4. To generate new access keys, click the **Create New Access Key** button.
5. Click **Show Access Key** to have it displayed on the screen. Note, that you can download it to your machine as a file and open it whenever needed. To download it, just click the **Download Key** File button. **Attention!** If you do not write down the key or download the key file to your computer before you press "Close" or "Cancel" you will not be able to retrieve the AWS secret access key in future. Then you'll have to delete the keys which you created and start to create new keys.

[How to Find Your AWS Access Key ID and Secret Access Key](https://www.msp360.com/resources/blog/how-to-find-your-aws-access-key-id-and-secret-access-key/)

# CloudFront

## HTTPS

**Require HTTPS for custom origins**
> The following procedure explains how to configure CloudFront to use HTTPS to communicate with an Elastic Load Balancing load balancer, an Amazon EC2 instance, or another custom origin. 
> For information about using the CloudFront API to update a distribution, see **UpdateDistribution** in the Amazon CloudFront API Reference.

**To configure CloudFront to require HTTPS between CloudFront and your custom origin**
1. Sign in to the AWS Management Console and open the CloudFront console at **https://console.aws.amazon.com/cloudfront/v4/home**.
2. In the top pane of the CloudFront console, choose the ID for the distribution that you want to update.
3. On the **Behaviors** tab, select the origin that you want to update, and then choose **Edit**.
4. Update the following settings:

    a. **Origin Protocol Policy**
    
        i. HTTPS Only – CloudFront uses only HTTPS to communicate with your custom origin.

        ii. Match Viewer – CloudFront communicates with your custom origin using HTTP or HTTPS, depending on the protocol of the viewer request. For example, if you choose Match Viewer for Origin Protocol Policy and the viewer uses HTTPS to request an object from CloudFront, CloudFront also uses HTTPS to forward the request to your origin. Choose Match Viewer only if you specify **Redirect HTTP to HTTPS** or HTTPS Only for Viewer Protocol Policy. CloudFront caches the object only once even if viewers make requests using both HTTP and HTTPS protocols.

    b. **Origin SSL Protocols**
        
        Choose the **Origin SSL Protocols** for the applicable origins in your distribution. The SSLv3 protocol is less secure, so we recommend that you choose SSLv3 only if your origin doesn’t support TLSv1 or later. The TLSv1 handshake is both backwards and forwards compatible with SSLv3, but TLSv1.1 and later are not. When you choose SSLv3, CloudFront only sends SSLv3 handshake requests.

5. Choose **Save changes**.
6. Repeat steps 3 through 5 for each additional origin that you want to require HTTPS for between CloudFront and your custom origin.
7. Confirm the following before you use the updated configuration in a production environment:

    * The path pattern in each cache behavior applies only to the requests that you want viewers to use HTTPS for.

    * The cache behaviors are listed in the order that you want CloudFront to evaluate them in. For more information, see **Path pattern**.

    * The cache behaviors are routing requests to the origins that you changed the Origin Protocol Policy for.

[Require HTTPS for communication between CloudFront and your custom origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-custom-origin.html#using-https-cloudfront-to-origin-distribution-setting)

## Redirect

> You need to have your content being distributed by Cloudfront. So the content from your S3 bucket will go through Cloudfront before being served. 
> You can find info about how to do it here: **Using CloudFront with Amazon S3**

> Then, for the second part, to have all your data served with https, do the following: Go to CloudFront > Your distribution > behaviour tab > select the first element of the list and click Edit. 
> Then you should be able to see an option for redirecting http to https.

[How to redirect HTTP to HTTPS using S3, Cloudfront, and Route 53 using naked domains?](https://stackoverflow.com/questions/41710718/how-to-redirect-http-to-https-using-s3-cloudfront-and-route-53-using-naked-dom)

## S3

[How do I use CloudFront to serve HTTPS requests for my Amazon S3 bucket?](https://www.youtube.com/watch?v=9Yzv8JmiSks)

# ALB

## Load Balancer

[Lesson 1 : How to secure AWS ALB with HTTPS & self-signed certificate?](https://www.youtube.com/watch?v=31DQYltELg8)

## Lambda Function

**Respond to the load balancer**
> The response from your Lambda function must include the Base64 encoding status, status code, and headers. 
> You can omit the body.

> To include a binary content in the body of the response, you must Base64 encode the content and set `isBase64Encoded` to true. 
> The load balancer decodes the content to retrieve the binary content and sends it to the client in the body of the HTTP response.

> The load balancer does not honor hop-by-hop headers, such as `Connection` or `Transfer-Encoding`. 
> You can omit the Content-Length header because the load balancer computes it before sending responses to clients.

The following is an example response from a nodejs based Lambda function.

    {
        "isBase64Encoded": false,
        "statusCode": 200,
        "statusDescription": "200 OK",
        "headers": {
            "Set-cookie": "cookies",
            "Content-Type": "application/json"
        },
        "body": "Hello from Lambda (optional)"
    }

For Lambda function templates that work with Application Load Balancers, see **application-load-balancer-serverless-app** on github. 
Alternatively, open the **Lambda console**, choose **Applications**, **Create a application**, and select one of the following from the AWS Serverless Application Repository:

* ALB-Lambda-Target-UploadFiletoS3
* ALB-Lambda-Target-BinaryResponse
* ALB-Lambda-Target-WhatisMyIP

[Use Lambda functions as targets of an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/lambda-functions.html#respond-to-load-balancer)

# Spring WebFlux 

## Maven
We will use Spring Boot 3.3.3 and Maven. The full pom.xml setup is below:

    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
     <modelVersion>4.0.0</modelVersion>
     <parent>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-parent</artifactId>
      <version>3.3.3</version>
      <relativePath/> <!-- lookup parent from repository -->
     </parent>
     <groupId>com.example</groupId>
     <artifactId>aws-sound-service</artifactId>
     <version>0.0.1-SNAPSHOT</version>
     <name>aws-sound-service</name>
     <description>aws-sound-service</description>
     <properties>
      <java.version>21</java.version>
     </properties>
     <dependencyManagement>
      <dependencies>
       <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>bom</artifactId>
        <version>2.27.22</version>
        <type>pom</type>
        <scope>import</scope>
       </dependency>
      </dependencies>
     </dependencyManagement>
     <dependencies>
      <!-- Spring dependencies -->
      <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter</artifactId>
      </dependency>
      <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-webflux</artifactId>
      </dependency>
      <!-- Depenency to work with DynamoDB -->
      <dependency>
       <groupId>software.amazon.awssdk</groupId>
       <artifactId>dynamodb</artifactId>
      </dependency>
      <!-- Depenencies to work with S3 -->
      <dependency>
       <groupId>software.amazon.awssdk</groupId>
       <artifactId>s3</artifactId>
      </dependency>
      <dependency>
       <groupId>software.amazon.awssdk</groupId>
       <artifactId>netty-nio-client</artifactId>
      </dependency>
      <!-- OpenAPI dependency -->
      <dependency>
       <groupId>org.springdoc</groupId>
       <artifactId>springdoc-openapi-starter-webflux-ui</artifactId>
       <version>2.3.0</version>
      </dependency>

      <dependency>
       <groupId>org.projectlombok</groupId>
       <artifactId>lombok</artifactId>
       <optional>true</optional>
      </dependency>
      <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-test</artifactId>
       <scope>test</scope>
      </dependency>
      <dependency>
       <groupId>io.projectreactor</groupId>
       <artifactId>reactor-test</artifactId>
       <scope>test</scope>
      </dependency>
     </dependencies>

     <build>
      <plugins>
       <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <configuration>
         <excludes>
          <exclude>
           <groupId>org.projectlombok</groupId>
           <artifactId>lombok</artifactId>
          </exclude>
         </excludes>
        </configuration>
       </plugin>
      </plugins>
     </build>

    </project>

## application.properties

Let’s add settings to application.properties:

    spring.application.name=aws-sound-service
    aws.region=<your_region>
    aws.access-key=<your_access_key>
    aws.secret-key=<your_secred_key>
    aws.s3.track-bucket=aws-tutorial-tracks

> In the **aws.region** parameter, specify the name of the region where the DynamoDB and S3 services are located, for example, **eu-north-1**. 
> We created values for the **aws.access-key** and **aws.secret-key** parameters at the IAM setup section.

## DynamoDB Config

Let’s create the config for DynamoDB. In the configuration, you need to create an asynchronous client, since we use Spring WebFlux.

    package com.example.awssoundservice.config;

    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import software.amazon.awssdk.auth.credentials.AwsCredentials;
    import software.amazon.awssdk.auth.credentials.StaticCredentialsProvider;
    import software.amazon.awssdk.regions.Region;
    import software.amazon.awssdk.services.dynamodb.DynamoDbAsyncClient;

    @Configuration
    public class DynamoDbConfig {

        @Value("${aws.region}")
        private String region;

        @Value("${aws.access-key}")
        private String accessKey;

        @Value("${aws.secret-key}")
        private String secretKey;

        @Bean
       public DynamoDbAsyncClient dynamoDbAsyncClient() {
            return DynamoDbAsyncClient.builder()
                    .region(Region.of(region))
                    .credentialsProvider(StaticCredentialsProvider.create(new AwsCredentials() {
                        @Override
                        public String accessKeyId() {
                            return accessKey;
                        }

                        @Override
                        public String secretAccessKey() {
                            return secretKey;
                        }
                    }))
                    .build();
        }

    }

## Entity

Let’s create a class that will store information about a track:

    package com.example.awssoundservice.model;

    import software.amazon.awssdk.services.dynamodb.model.AttributeValue;

    import java.util.List;
    import java.util.Map;

    public record Track(
            String uid, // unique track identifier
            String name, // track name
            String fileKey, // unique track file key
            String fileUrl // URL to download the track
    ) {
        // Data mapping from DynamoDB values to a Track object
        public static Track from(Map<String, AttributeValue> valueMap) {
            return new Track(
                    valueMap.get("uid").s(),
                    valueMap.get("name").s(),
                    valueMap.get("fileKey").s(),
                    valueMap.get("fileUrl").s()
            );
        }

        public static List<Track> fromList(List<Map<String, AttributeValue>> valueMaps) {
            return valueMaps.stream().map(Track::from).toList();
        }

        // Data mapping from a Track object to DynamoDB values
        public Map<String, AttributeValue> toMap() {
            return Map.of(
                    "uid", AttributeValue.builder().s(this.uid).build(),
                    "name", AttributeValue.builder().s(this.name).build(),
                    "fileKey", AttributeValue.builder().s(this.fileKey).build(),
                    "fileUrl", AttributeValue.builder().s(this.fileUrl).build()
            );
        }
    }

> The library we use for DynamoDB represents data as a Map. 
> The map key is the column name, the value of the column is stored in an object of the **AttributeValue** class. 
> For simplicity, only the String type is used here.

> Detailed information about what data can be stored in **AttributeValue** can be found here **https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_AttributeValue.html**.

## Create or Update Request

We will also create a small class to represent the request to create and update a track:

    package com.example.awssoundservice.request;

    public record TrackCreateOrUpdateRequest(String name) {
    }

## S3 Client Config

And we will also create an asynchronous S3 client:

    package com.example.awssoundservice.config;

    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import software.amazon.awssdk.auth.credentials.AwsBasicCredentials;
    import software.amazon.awssdk.auth.credentials.AwsCredentialsProvider;
    import software.amazon.awssdk.http.async.SdkAsyncHttpClient;
    import software.amazon.awssdk.http.nio.netty.NettyNioAsyncHttpClient;
    import software.amazon.awssdk.regions.Region;
    import software.amazon.awssdk.services.s3.S3AsyncClient;
    import software.amazon.awssdk.services.s3.S3Configuration;

    import java.time.Duration;

    @Configuration
    public class S3ClientConfig {

        @Value("${aws.region}")
        private String region;

        @Value("${aws.access-key}")
        private String accessKey;

        @Value("${aws.secret-key}")
        private String secretKey;

        @Bean
        public S3AsyncClient s3AsyncClient() {
            SdkAsyncHttpClient httpClient = NettyNioAsyncHttpClient.builder()
                    .writeTimeout(Duration.ZERO)
                    .maxConcurrency(64)
                    .build();
            S3Configuration serviceConfiguration = S3Configuration.builder()
                    .checksumValidationEnabled(false)
                    .chunkedEncodingEnabled(true)
                    .build();
            return S3AsyncClient.builder()
                    .httpClient(httpClient)
                    .region(Region.of(region))
                    .credentialsProvider(() -> AwsBasicCredentials.create(accessKey, secretKey))
                    .serviceConfiguration(serviceConfiguration)
                    .build();
        }

    }

## DynamoDB Tables

We will store the list of DynamoDB table names in a separate class **DynamoDbTables**:

    package com.example.awssoundservice.common;

    public class DynamoDbTables {
        public static final String TRACKS = "aws_sound.tracks";
    }

## File Utils

In this case, we used a small utility to convert **Flux<DataBuffer> to Mono<ByteBuffer>**. 
The code of the utility is below:

    package com.example.awssoundservice.common.utils;

    import lombok.extern.slf4j.Slf4j;
    import org.springframework.core.io.buffer.DataBuffer;
    import org.springframework.core.io.buffer.DataBufferUtils;
    import reactor.core.publisher.Flux;
    import reactor.core.publisher.Mono;

    import java.nio.ByteBuffer;

    @Slf4j
    public class FileUtils {

        public static Mono<ByteBuffer> dataBuffersToByteBuffer(Flux<DataBuffer> buffers) {
            return DataBufferUtils.join(buffers).map(dataBuffer -> {
                ByteBuffer buffer = ByteBuffer.allocate(dataBuffer.readableByteCount());
                dataBuffer.toByteBuffer(buffer);
                return buffer;
            });
        }

    }

## Service

Now let’s create a service with business logic. 
First, let’s create methods for reading tracks:

    package com.example.awssoundservice.service;

    import com.example.awssoundservice.common.DynamoDbTables;
    import com.example.awssoundservice.common.utils.AwsSdkUtils;
    import com.example.awssoundservice.common.utils.FileUtils;
    import com.example.awssoundservice.model.Track;
    import com.example.awssoundservice.request.TrackCreateOrUpdateRequest;
    import com.example.awssoundservice.response.FileResponse;
    import lombok.RequiredArgsConstructor;
    import lombok.extern.slf4j.Slf4j;
    import org.springframework.beans.factory.annotation.Value;
    import org.springframework.http.codec.multipart.FilePart;
    import org.springframework.stereotype.Service;
    import reactor.core.publisher.Mono;
    import software.amazon.awssdk.core.async.AsyncRequestBody;
    import software.amazon.awssdk.services.dynamodb.DynamoDbAsyncClient;
    import software.amazon.awssdk.services.dynamodb.model.*;
    import software.amazon.awssdk.services.s3.S3AsyncClient;
    import software.amazon.awssdk.services.s3.model.*;

    import java.nio.ByteBuffer;
    import java.util.List;
    import java.util.Map;
    import java.util.Objects;
    import java.util.UUID;
    import java.util.concurrent.CompletableFuture;

    @Slf4j
    @Service
    @RequiredArgsConstructor
    public class TrackService {

        private final S3AsyncClient s3AsyncClient;
        private final DynamoDbAsyncClient dynamoDb;

        @Value("${aws.s3.track-bucket}")
        private String bucket;
    
        public Mono<Track> getById(String trackId) {
            GetItemRequest getItemRequest = GetItemRequest.builder()
                    .tableName(DynamoDbTables.TRACKS)
                    .key(Map.of("uid", AttributeValue.builder().s(trackId).build()))
                    .build();
            CompletableFuture<GetItemResponse> future = dynamoDb.getItem(getItemRequest);
            return Mono.fromFuture(future)
                    .map(getItemResponse -> {
                        AwsSdkUtils.checkSdkResponse(getItemResponse);
                        return Track.from(getItemResponse.item());
                    });
        }

        public Mono<List<Track>> getAll() {
            ScanRequest scanRequest = ScanRequest.builder()
                    .tableName(DynamoDbTables.TRACKS)
                    .build();
            CompletableFuture<ScanResponse> future = dynamoDb.scan(scanRequest);
            return Mono.fromFuture(future)
                    .map(scanResponse -> {
                        AwsSdkUtils.checkSdkResponse(scanResponse);
                        return Track.fromList(scanResponse.items());
                    });
        }
    
    }

> The DynamoDB asynchronous client returns a **CompletableFuture** as its result. 
> The Reactor library allows us to create Mono objects from a **CompletableFuture** using the **Mono::fromFuture** method.

## Create, Update, Delete

Next, we implement methods for creating, updating and deleting tracks:

    public Mono<Track> create(TrackCreateOrUpdateRequest request) {
        // fields fileKey and FileUrl are empty, 
        // because audio file is not uploaded yet
        Track track = new Track(
                UUID.randomUUID().toString(),
                request.name(),
                "",
                ""
        );
        PutItemRequest putItemRequest = PutItemRequest.builder()
                .tableName(DynamoDbTables.TRACKS)
                .item(track.toMap())
                .build();
        CompletableFuture<PutItemResponse> responseFuture = dynamoDb.putItem(putItemRequest);
        return Mono.fromFuture(responseFuture)
                .map(putItemResponse -> {
                    AwsSdkUtils.checkSdkResponse(putItemResponse);
                    return track;
                });
    }

    public Mono<Track> update(String trackId, TrackCreateOrUpdateRequest request) {
        Mono<Track> trackMono = this.getById(trackId);
        return trackMono.flatMap(currentTrack -> {
            Track updatedTrack = new Track(
                    currentTrack.uid(),
                    request.name(),
                    currentTrack.fileKey(),
                    currentTrack.fileUrl()
            );
            PutItemRequest putItemRequest = PutItemRequest.builder()
                    .tableName(DynamoDbTables.TRACKS)
                    .item(updatedTrack.toMap())
                    .build();
            return Mono.fromFuture(dynamoDb.putItem(putItemRequest));
        }).flatMap(response -> {
            AwsSdkUtils.checkSdkResponse(response);
            return this.getById(trackId);
        });
    }

    public Mono<Track> delete(String trackId) {
        Mono<Track> trackMono = this.getById(trackId);
        DeleteItemRequest deleteItemRequest = DeleteItemRequest.builder()
                .tableName(DynamoDbTables.TRACKS)
                .key(Map.of("uid", AttributeValue.builder().s(trackId).build()))
                .build();
        CompletableFuture<DeleteItemResponse> deleteFuture = dynamoDb.deleteItem(deleteItemRequest);
        return trackMono.zipWith(Mono.fromFuture(deleteFuture))
                .map(objects -> {
                    Track currentTrack = objects.getT1();
                    DeleteItemResponse deleteResponse = objects.getT2();
                    AwsSdkUtils.checkSdkResponse(deleteResponse);
                    return currentTrack;
                });
    }

## Upload

Now let’s implement the method that will upload audio files to S3.

    public Mono<Track> uploadTrackFile(String trackId, FilePart filePart) {
        String filename = filePart.filename();
        String fileKey = trackId + "/" + filename;
        PutObjectRequest putObjectRequest = PutObjectRequest.builder()
                .bucket(bucket)
                .key(fileKey)
                .contentType(Objects.requireNonNull(filePart.headers().getContentType()).toString())
                .build();
        // convert Flux<DataBuffer> to Mono<ByteBuffer>,
        // to send the entire file data to S3
        Mono<ByteBuffer> fileByteBuffer = FileUtils.dataBuffersToByteBuffer(filePart.content());
        return fileByteBuffer
                .flatMap(buffer -> Mono.fromFuture(
                        s3AsyncClient.putObject(putObjectRequest, AsyncRequestBody.fromByteBuffer(buffer))
                ))
                .map(putObjectResponse -> {
                    AwsSdkUtils.checkSdkResponse(putObjectResponse);
                    GetUrlRequest getUrlRequest = GetUrlRequest.builder().bucket(bucket).key(fileKey).build();
                    String fileUrl = s3AsyncClient.utilities().getUrl(getUrlRequest).toExternalForm();
                    return new FileResponse(
                            fileKey,
                            fileUrl
                    );
                })
                .flatMap(fileResponse -> this.addFileInfoToTrack(trackId, fileResponse));
    }

    // save the file info (fileKey and fileUrl) to DynamoDB
    private Mono<Track> addFileInfoToTrack(String trackId, FileResponse fileResponse) {
        Mono<Track> track = this.getById(trackId);
        return track.flatMap(currentTrack -> {
            Track updatedTrack = new Track(
                    currentTrack.uid(),
                    currentTrack.name(),
                    fileResponse.fileKey(),
                    fileResponse.fileUrl()
            );
            PutItemRequest putItemRequest = PutItemRequest.builder()
                    .tableName(DynamoDbTables.TRACKS)
                    .item(updatedTrack.toMap())
                    .build();
            return Mono.fromFuture(dynamoDb.putItem(putItemRequest));
        }).flatMap(putItemResponse -> {
            AwsSdkUtils.checkSdkResponse(putItemResponse);
            return this.getById(trackId);
        });
    }

## File Response

Information about the uploaded file is saved in the intermediate **FileResponse** object.

    package com.example.awssoundservice.response;

    public record FileResponse (
            String fileKey,
            String fileUrl
    ) {
    }

## AWS SDK Utils

We also used a utility to check the response from AWS. 
This utility throws an exception if we receive an unsuccessful response.

    package com.example.awssoundservice.common.utils;

    import software.amazon.awssdk.core.SdkResponse;

    import java.text.MessageFormat;

    public class AwsSdkUtils {

        public static boolean isErrorSdkHttpResponse(SdkResponse sdkResponse) {
            return sdkResponse.sdkHttpResponse() == null || !sdkResponse.sdkHttpResponse().isSuccessful();
        }

        public static void checkSdkResponse(SdkResponse sdkResponse) {
            if (AwsSdkUtils.isErrorSdkHttpResponse(sdkResponse)){
                if (Objects.nonNull(sdkResponse.sdkHttpResponse())) {
                    throw new IllegalStateException(
                            MessageFormat.format(
                                    "{0} - {1}",
                                    sdkResponse.sdkHttpResponse().statusCode(),
                                    sdkResponse.sdkHttpResponse().statusText()
                            )
                    );    
                } else {
                    throw new IllegalStateException("Unknown error in AWS SDK");
                }
            }
        }

    }

## ReST API

Now let’s write the REST API:

    package com.example.awssoundservice.controller;

    import com.example.awssoundservice.model.Track;
    import com.example.awssoundservice.request.TrackCreateOrUpdateRequest;
    import com.example.awssoundservice.response.GeneralResponse;
    import com.example.awssoundservice.service.TrackService;
    import lombok.RequiredArgsConstructor;
    import org.springframework.http.codec.multipart.FilePart;
    import org.springframework.web.bind.annotation.*;
    import reactor.core.publisher.Mono;

    import java.util.List;

    @RestController
    @RequestMapping("/tracks")
    @RequiredArgsConstructor
    public class TrackController {

        private final TrackService trackService;

        @GetMapping
        public Mono<GeneralResponse<List<Track>>> getAll() {
            return trackService.getAll().map(GeneralResponse::successResponse);
        }

        @GetMapping("/{uid}")
        public Mono<GeneralResponse<Track>> getById(@PathVariable String uid) {
            return trackService.getById(uid).map(GeneralResponse::successResponse);
        }

        @PostMapping
        public Mono<GeneralResponse<Track>> create(@RequestBody TrackCreateOrUpdateRequest request) {
            return trackService.create(request).map(GeneralResponse::successResponse);
        }

        @PutMapping("/{uid}")
        public Mono<GeneralResponse<Track>> update(@PathVariable String uid, @RequestBody TrackCreateOrUpdateRequest request) {
            return trackService.update(uid, request).map(GeneralResponse::successResponse);
        }

        @DeleteMapping("/{uid}")
        public Mono<GeneralResponse<Track>> delete(@PathVariable String uid) {
            return trackService.delete(uid).map(GeneralResponse::successResponse);
        }

        @PostMapping("/{uid}/upload")
        public Mono<GeneralResponse<Track>> uploadTrackFile(
                @PathVariable String uid, @RequestPart(name = "file") Mono<FilePart> file
        ) {
            return file
                    .flatMap(filePart -> trackService.uploadTrackFile(uid, filePart))
                    .map(GeneralResponse::successResponse);
        }

    }

## General Response

The controller code is very simple, there is just one more class that wraps all responses from trackService — **GeneralResponse**. 
The code for this class is below:

    package com.example.awssoundservice.response;

    public record GeneralResponse<T>(
            Integer statusCode,
            String message,
            T data
    ) {

        public static <T> GeneralResponse<T> successResponse(T data) {
            return new GeneralResponse<>(200, "OK", data);
        }

    }

[Spring WebFlux + DynamoDB + S3](https://medium.com/@sergiusac/spring-webflux-dynamodb-s3-a30ee3b29a6a)
