<h1>IaC Cloudbank Serverless App</h1>

<h2>Description</h2>
This project bulds a serverless cloud-based banking website using AWS services managed with Terraform (IaC). The website displays the branches opening hours for "Kagisho's Cloud Bank." The data will be pulled from an API Gateway plus Lambda function.
<br />


<h2>Resources and Utilities Used</h2>

- <b>GenAI</b>
- <b>Terraform - IaC</b>
- <b>AWS S3 (HTML, CSS, JS)</b>
- <b>AWS Lambda - Lambda Function</b>
- <b>API Gateway</b>

<h2>Environments Used </h2>

- <b>VS Code</b>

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
S3 Bucket Creation and Lambda Function Setup:  <br/>
<img src="https://i.imgur.com/rSs1NfL.png"/>
<br />
<br />
API Gateway Configuration and Stack Output:  <br/>
<img src="https://i.imgur.com/DWH4dpR.png"/>
<br />
<br />
Stack Deployed and API URL:  <br/>
<img src="https://i.imgur.com/Zr7vYAP.png"/>
<br />
<br />
CloudFormation - Project1Stack and Resources:  <br/>
<img src="https://i.imgur.com/4NzwJAH.png"/>
<img src="https://i.imgur.com/NTmGfvc.png"/>
<br />
<br />
API URL Successfully triggers the Lambda Functions🎉:  <br/>
<img src="https://i.imgur.com/37HOrcd.png"/>
<br />
<br />
Done - Clean Up to remove all the resources:  <br/>
<img src="https://i.imgur.com/fwfOwmn.png"/>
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
