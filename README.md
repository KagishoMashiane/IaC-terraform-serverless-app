<h1>IaC Cloudbank Serverless App</h1>

<h2>Description</h2>
This project bulds a serverless cloud-based banking website using AWS services managed with Terraform (IaC). The website displays the branches opening hours for "Kagisho's Cloud Bank." The data will be pulled from an API Gateway plus Lambda function.
<br />


<h2>Resources and Utilities Used</h2>

- <b>GenAI - Code</b>
- <b>Terraform - IaC</b>
- <b>AWS S3 (HTML, CSS, JS)</b>
- <b>AWS Lambda - Lambda Function</b>
- <b>API Gateway</b>

<h2>Environments Used </h2>

- <b>VS Code</b>
- <b>AWS</b>

<h2>Project Walk-Through:</h2>

<p align="center">
Poject Diagram: <br/>
<img src="https://imgur.com/TSzE1xj.png"/>
<br />
<br />
Creating a variables.tf file:  <br/>
<img src="https://imgur.com/XD7Ds7M.png"/>
<br />
<br />
Creating s3 bucket with policy - main.tf: <br/>
<img src="https://imgur.com/U6xrVl4.png"/>
<br />
<br />
Lambda function resources - main.tf:  <br/>
<img src="https://imgur.com/0H0f58a.png"/>
<br />
<br />
API Gateway resources and Permission policy for the API Gateway to invoke the Lambda function:  <br/>
<img src="https://imgur.com/0gLuJKw.png"/>
<br />
<br />
Creating an outputs.tf:  <br/>
<img src="https://imgur.com/vwl7COU.png"/>
<br />
<br />
Run terraform init, terraform plan, terraform apply:  <br/>
<img src="https://imgur.com/eDY57g3.png"/>
<img src="https://imgur.com/JO8VsfZ.png"/>
<img src="https://imgur.com/WQIYN9o.png"/>
<br />
<br />
Replace API endpoint in script.js to fetch hours:  <br/>
<img src="https://imgur.com/yBxztI6.png"/>
<br />
<br />
AWS S3 Bucket:  <br/>
<img src="https://imgur.com/hZ1GYJG.png"/>
<br />
<br />
API Gateway connected to Lambda fuction with hours:  <br/>
<img src="https://imgur.com/0RSKE0h.png"/>
<br />
<br />
Serverless Website successfully launched in AWS:  <br/>
<img src="https://imgur.com/O78DJwk.png"/>
<br />
<br />
Done - Clean Up to remove all the resources:  <br/>
<img src="https://imgur.com/DOJJcXl.png"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
