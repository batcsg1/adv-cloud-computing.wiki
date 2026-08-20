## Part A - Host a Static Website on S3

### A1 - Create the bucket

#### Task 1: Create a bucket for your website

Created my S3 bucket: `sb-static-website-bucket`

<img width="932" height="760" alt="image" src="https://github.com/user-attachments/assets/693f929f-5ba0-42e6-a576-dae3e613db9b" />


### A2 — Upload the website content

#### Task 2: Create and upload three files

Uploaded the web files to the bucket

<img width="920" height="218" alt="image" src="https://github.com/user-attachments/assets/8ff13f0c-63bc-4289-a0f6-e0b36126b933" />

### A3 — Enable website hosting and publish

#### Task 3: Turn the bucket into a website

Enabled static website hosting

<img width="745" height="569" alt="image" src="https://github.com/user-attachments/assets/b9d41127-ed54-40cc-93c3-b43b69ca3c95" />

Went to the static website URL and got a 403 forbidden

<img width="945" height="274" alt="image" src="https://github.com/user-attachments/assets/76b18fec-a4de-43a0-aa1b-42dbba81914a" />

#### Task 4: Attach a bucket policy granting public read

Created a bucket policy for granting public read to the new Bucket website.

<img width="737" height="521" alt="image" src="https://github.com/user-attachments/assets/70f4e32a-d637-4009-9e65-22b461ef771b" />

Failed to create the policy

<img width="919" height="367" alt="image" src="https://github.com/user-attachments/assets/2bc2b244-72be-4694-b64d-079732abab97" />

Realized I forgot to specify my bucket name

<img width="902" height="558" alt="image" src="https://github.com/user-attachments/assets/2b35e80d-d8b2-429c-84af-a66561cc113b" />

Successfully created the policy

<img width="726" height="667" alt="image" src="https://github.com/user-attachments/assets/eaf28d53-8c32-4b56-ae55-dab74f510c57" />

### Reflection
1. You published a website with no server. What operational work has disappeared entirely,
compared with hosting the same three files on an EC2 instance running Apache?

2. Your policy grants s3:GetObject. What would go wrong if it also granted s3:PutObject
to "*"? Be specific about who could do what.

3. Static hosting cannot run server-side code. Name two features a real site would need
that would force you to add Lambda or an instance behind it.

## Part B – Your First Lambda Function

### B1 – Create a function from a blueprint

#### Task 5: Build hello-lambda

Created a basic hello Python based lambda function with the basic `LabRole`

<img width="925" height="799" alt="image" src="https://github.com/user-attachments/assets/94905403-8082-4570-a86f-700b0ede7ac7" />

#### Task 6: Inspect and edit the code

Uncommented out the line that prints out the incoming event

<img width="774" height="338" alt="image" src="https://github.com/user-attachments/assets/42f0fcfa-fbed-4a25-94aa-717b9d0a695e" />

#### Task 7: Create a test event and run it

Created a test event called `Test11` and ran it

<img width="910" height="706" alt="image" src="https://github.com/user-attachments/assets/3edbc239-a793-4ce9-a155-5e6f9911dec7" />

Verified the result:

<img width="913" height="520" alt="image" src="https://github.com/user-attachments/assets/41e83c46-63da-4eb2-9523-2a4fb041af41" />

Record answers in your lab notes.
1. Q1. What does this test actually do? Be precise: what is being sent, to what, and
what plays the part of the event parameter?
2. Q2. Explain the Execution Result. Locate and explain each of the following:
• the Response (the function’s return value);
• the Function Logs, including your uncommented JSON dump;
• Duration versus Billed Duration — why do they differ?
• Memory Size versus Max Memory Used — what does the gap tell you about
how this function is configured?
• the Request ID — what is it for?


### B2 – Make the function read its input

#### Task 8: Return a value derived from the event

Replaced the code in `hello-lambda.py` with the contents from the Teams shared lab folder.

<img width="525" height="366" alt="image" src="https://github.com/user-attachments/assets/69c53eec-f1b2-44de-aeab-e7bd6c044eb6" />

Created a second test event named `CustomInput`

<img width="905" height="538" alt="image" src="https://github.com/user-attachments/assets/4d6a0f0d-da04-4dd3-be05-9776a30b5dbc" />

Ran the second test but got a failed result

<img width="912" height="644" alt="image" src="https://github.com/user-attachments/assets/a31f5d0b-379f-4dcc-bd88-2f92d5ed49e1" />


Deployed my new Python code, went back to re-run the test which succeded.

<img width="915" height="565" alt="image" src="https://github.com/user-attachments/assets/b8d912b3-d78f-47d1-9627-61f665bcd82d" />


## Part C – Event-Driven Lambda: Reacting to S3

### C1 – Create the function and its bucket

#### Task 9: Author a function from scratch

Created a new Lambda function called `sb-s3-add-remove.py`

<img width="834" height="694" alt="image" src="https://github.com/user-attachments/assets/91de0bf2-13c1-472a-9162-ba490772d31b" />

#### Task 10: Create a bucket for events

Created a new bucket for events and made it a private bucket

<img width="890" height="744" alt="image" src="https://github.com/user-attachments/assets/68fe67b3-e2d2-4913-b89a-d4b068cd12a8" />

### C2 – Write the function

#### Task 11: Replace the starter code

Pasted the example code from `s3-add-remove.py` and pasted it into the code editor and deployed it.

<img width="916" height="773" alt="image" src="https://github.com/user-attachments/assets/2d5275b9-d709-4324-8304-da6fbe1ad676" />

### C3 – Wire the trigger

#### Task 12: Add an S3 trigger

Created an S3 Bucket trigger with my events bucket as the source, and selected the event types to be 
'All object create events' and 'All object delete events.'

<img width="934" height="565" alt="image" src="https://github.com/user-attachments/assets/de4f1b78-b0a7-48ad-9da2-7929f2747c78" />

### C4 – Test it for real

#### Task 13: Trigger the function by using the bucket

Uploaded two small files to my events bucket

<img width="914" height="373" alt="image" src="https://github.com/user-attachments/assets/52d01748-cb35-4cf5-a7cd-ed53c9501162" />

Deleted one of the `.png` files from the bucket

<img width="929" height="249" alt="image" src="https://github.com/user-attachments/assets/171b6613-076b-4abc-a408-477ca0e56a5b" />

Inspected the CloudWatch logs of the create and delete lambda function.

<img width="730" height="634" alt="image" src="https://github.com/user-attachments/assets/d3f7a6b6-460c-4075-acb4-39f0078c7cca" />

Reflection — record in your lab notes

Q3. What does this code do? Answer in three parts: what the incoming event contains,
how the function distinguishes an upload from a deletion, and what happens to the returned
value — who, if anyone, receives it?

## Part D – A Real Pipeline: Copy Objects Between Buckets

#### Task 14: Create the two buckets

Created a Bash script that creates two source and dest buckets 

<img width="571" height="512" alt="image" src="https://github.com/user-attachments/assets/e08a6e68-a189-4c31-9673-7cedc9a2506c" />

Ran the script and the buckets were created

<img width="304" height="190" alt="image" src="https://github.com/user-attachments/assets/4d12fe91-7a44-4a1d-8078-f7e23658d673" />

#### Task 15: Create the copy function

Created a new lambda function for coyping from the src to the dest bucket

<img width="881" height="742" alt="image" src="https://github.com/user-attachments/assets/4c2bdb86-5c9c-4ae8-b007-8ffd3e054f54" />

Pasted the sample Python code for copying from the src to dest bucket

<img width="911" height="853" alt="image" src="https://github.com/user-attachments/assets/53ceab37-4765-407f-ace0-6c816170b6c1" />

Added the dest bucket as the value for the `DEST_BUCKET` environment variable

<img width="791" height="243" alt="image" src="https://github.com/user-attachments/assets/737d89cc-2736-4101-a19a-ae779dc9f85b" />

Added a trigger for the `sb-s3-copy` pointing to the `sb-lab52-source` bucket

<img width="521" height="483" alt="image" src="https://github.com/user-attachments/assets/f0f285aa-65e5-4592-a3a9-d9aaedd62895" />

#### Task 16: Test the pipeline end to end

Uploaded a bash script to the source bucket

<img width="1280" height="536" alt="image" src="https://github.com/user-attachments/assets/0c9a6c4c-4e27-4347-a660-b84a336e8b2d" />

Looked at the file inventory in the dest bucket and verified the bash script from the source bucket was successfully copied.

<img width="1039" height="359" alt="image" src="https://github.com/user-attachments/assets/5d2bb7d3-f144-411a-a9ff-933c3944bfaf" />

Viewed the CloudWatch logs of the copy function verifiying the bash script was copied from the source to the dest bucket

<img width="1072" height="241" alt="image" src="https://github.com/user-attachments/assets/a10580ee-fce7-43ec-b3a6-e091437819ad" />


## Part F — Cleanup Checklist

#### Task 17: Tear everything down

<img width="1147" height="535" alt="image" src="https://github.com/user-attachments/assets/aaf5b0bc-c8e2-4645-a549-ea75cb33a475" />

### Reflection — record in your lab notes

1. This pipeline has no server, no cron job and no polling loop. What would the same
workflow have required on the on-premises infrastructure from earlier in the course?
2. If 10,000 files were uploaded in one minute, what would Lambda do — and what would
that have done to a single server running a copy script?
3. The function reads its destination from an environment variable. Give two concrete
reasons that is better than hard-coding the bucket name.
4. LabRole grants far more permission than this function needs. Write out the minimal
policy it actually requires: name the two S3 actions and the two resource ARNs.
5. What happens if the destination bucket does not exist when the function runs? Trace
the failure — where does the error surface, and would you notice without looking?

## Part F — Cleanup Checklist



