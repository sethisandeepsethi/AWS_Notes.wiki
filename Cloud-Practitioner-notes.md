# AWS Migration and Transfer Services
## AWS Migration Hub
Transfer happens via VPN  or AWS Direct Connect

Collectively migration tools are called AWS Migration Hub. It consists of following:
* **AWS Server Migration Service** - from local servers (where AWS SMS Connector is installed ) to AMI. Then this AMI is used to create EC2 instances
* **AWS Database Migration Service** - from local DB (or Other DB hosted in EC2, RDS etc) to Amazon RDS / RedShift / Aurora / DynamoDB / Document DB etc
* **AWS DataSync** - from NAS / File server (where DataSync software agent is installed) to Amazon S3 or EFS or Amazon FSx for Windows

## AWS Snowball Family
* AWS Snowball ( 50 - 80 TB - petabyte scale) and Snowmobile (100 PB - exabyte scale) migrate large volume of data to AWS
* Snowcone small device
* Snowball Client needs to be installed in local computer

# AWS Machine Learning Services
* **AWS Rekognition** - Identify objects, people, text, scenes and activities in images and videos
* **Amazon Transcribe** - Add speech (including recorded) to text capabilities to application
* **Amazon Translate** - Neural machine translation service that can localize some content like websites
* **Amazon Textract** - Automatically extract printed text, handwriting and data from any document like PDFs, images, forms, table etc
* **Amazon SageMaker** - Helps data scientists and developers to prepare, build, train and deploy high quality ML models
* **Amazon Comprehend** - A natural-language processing (NLP) service that uses ML to comprehend information from  unstructured data like detecting customer sentiment
* **Amazon Lex** -  A conversational AI for chatbots that can be used to build conversion interface into any application using voice and text
* **Amazon Devops Guru** - Cloud operations service for improving application operational performance and availability. 




















