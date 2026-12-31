**Name:** Alivarthy Akshaya  
**ID:** STU-00057  
**Internship:** DevSecOps  
**Organization:** GIR Technologies  

# Day 27 – AWS Lambda

## 1. Introduction

AWS Lambda is a serverless computing service provided by Amazon Web Services (AWS). It allows developers to execute code without creating, managing, or maintaining servers.

The code is uploaded to a Lambda function, which executes whenever a specific event or request occurs. AWS automatically takes care of the underlying infrastructure, resource allocation, and scaling based on the number of incoming requests.

Lambda is commonly used for automating tasks, processing data, handling API requests, and connecting different AWS services. It helps developers focus on writing application logic instead of managing servers.

## 2. What is AWS Lambda?

AWS Lambda is an event-driven computing service that executes code in response to events. The code runs inside a Lambda function and can be written using supported programming languages such as Python, Java, and Node.js.

A Lambda function contains the instructions required to perform a particular task. When the function receives an event, AWS Lambda executes the code and returns the result.

For example, a Lambda function can perform mathematical calculations, process files uploaded to Amazon S3, or handle requests received through an API.

## 3. Key Features of AWS Lambda

- **Serverless Execution:** Allows code execution without creating or maintaining servers.
- **Automatic Scaling:** Automatically adjusts the execution capacity based on incoming requests.
- **Event-Driven Execution:** Functions can be triggered by events from AWS services or other configured sources.
- **Pay-per-Use:** Charges are generally based on the number of requests and execution duration, subject to AWS pricing and free-tier limits.
- **Multiple Languages:** Supports different programming languages and runtimes.
- **AWS Integration:** Can communicate with services such as Amazon S3, API Gateway, and CloudWatch.
- **Automatic Infrastructure Management:** AWS handles server maintenance, infrastructure management, and execution environments.

## 4. Important Components of AWS Lambda

- **Lambda Function:** Contains the code that performs a specific operation or task.
- **Runtime:** Provides the programming language environment required to execute the function.
- **Handler:** The function entry point that AWS Lambda invokes when the function runs.
- **Event:** Represents the input data passed to the Lambda function during execution.
- **Trigger:** An event source or service that invokes the Lambda function.
- **Execution Role:** An IAM role that provides the permissions required by the Lambda function to access AWS resources.
- **Function URL:** Provides an HTTPS endpoint through which a Lambda function can be invoked directly.

## 5. Working of AWS Lambda

The basic working process of AWS Lambda involves the following steps:

1. A Lambda function is created through the AWS Management Console.
2. The required runtime and function settings are selected.
3. The application code is written or uploaded.
4. A test event or trigger is configured.
5. The function is invoked when an event or request is received.
6. AWS Lambda executes the code and generates the output.
7. The execution result and logs can be viewed through the AWS Console.

## 6. Advantages of AWS Lambda

- **Reduced Server Management:** Eliminates the need to maintain and manage servers.
- **Scalability:** Automatically handles changes in the number of incoming requests.
- **Cost Efficiency:** Uses a pay-per-use pricing model.
- **Automation:** Helps automate repetitive tasks and background operations.
- **AWS Service Integration:** Easily integrates with different AWS services.
- **Quick Deployment:** Allows code to be deployed and executed directly through the AWS Console.
- **Suitable for Backend Applications:** Can be used to build backend functionality and process API requests.

# 7. Practical Implementation

## Step 1: Opening AWS Lambda Service

The AWS Management Console provides access to different cloud services, including AWS Lambda.

The AWS Lambda service is opened through the search bar in the console. The Functions section displays the available Lambda functions and provides options for creating and managing them.

The **Create function** option is selected to begin setting up a new serverless function.

#

<img width="1372" height="617" alt="image" src="https://github.com/user-attachments/assets/0c62394b-661e-4192-b013-71d27b132e1f" />

#

## Step 2: Entering the Function Name

The function creation page provides the option to specify a name for the Lambda function.

A function name is entered to identify the purpose of the application. Choosing a meaningful name makes it easier to recognize and manage the function when multiple Lambda functions are available in the AWS account.

#

<img width="1377" height="545" alt="image" src="https://github.com/user-attachments/assets/2043b296-6336-4614-9b53-35601f6f02dc" />

#

## Step 3: Selecting the Runtime and Creating the Function

The runtime determines the programming language environment in which the Lambda code will execute.

Python is selected as the runtime for the function. The runtime provides the environment required to execute Python code and process incoming events.

After selecting the required runtime and reviewing the function settings, the **Create function** option is selected.

AWS Lambda creates the function and opens its configuration page, where the code and other settings can be managed.

#

<img width="1367" height="568" alt="image" src="https://github.com/user-attachments/assets/54e95457-464e-4766-8b4f-2fdca3cce93a" />

#

## Step 4: Writing Python Code in the Lambda Function

After creating the function, the Code section is opened to access the built-in code editor.

The code editor provides an environment for writing and modifying the function's source code directly through the AWS Management Console. Python code is added to define the operations that the Lambda function should perform.

The Lambda handler is responsible for receiving the event data, processing the input, and returning the required output.

#

<img width="1072" height="492" alt="image" src="https://github.com/user-attachments/assets/6df8f815-3bcf-41f9-a8c0-20ac88ce8735" />

#

## Step 5: Saving and Deploying the Code

After entering the Python code, the changes are saved and deployed using the **Deploy** option.

Deployment updates the code associated with the Lambda function so that the latest version can be executed. Any changes made in the editor must be deployed before they are reflected in subsequent function executions.

Once deployment is completed, the function is ready for testing.

#

<img width="1072" height="492" alt="Screenshot 2026-12-31 191726" src="https://github.com/user-attachments/assets/4fb78007-574b-4cf5-9bb2-00fb417ed8b0" />

#

## Step 6: Creating a Test Event

The Test section is used to execute the Lambda function with sample input data.

A new test event is created to provide the input required by the function. Test events help verify the function's behavior without requiring an external application or service to invoke it.

The test event configuration allows sample data to be entered and saved for repeated testing.

#

<img width="1060" height="555" alt="image" src="https://github.com/user-attachments/assets/107214d3-b600-46c6-b248-3fe629ab4dc2" />

#

## Step 7: Entering Test Event Data in JSON Format

The test event data is provided in JSON format. JSON is a lightweight data format commonly used to exchange information between applications and services.

The input values are entered according to the requirements of the Lambda function. AWS Lambda passes this JSON data to the handler through the event parameter when the function is executed.

A sample event structure for a function that accepts two numbers and an operation is shown below:

```json
{
  "num1": 10,
  "num2": 5,
  "operation": "add"
}
```

The event data is saved so that it can be used during function execution.

#

<img width="1096" height="567" alt="image" src="https://github.com/user-attachments/assets/e6660e90-d8d8-4b49-b045-1b8b4f831053" />

#

## Step 8: Executing the Lambda Function

The **Save and Test** option is used to save the test event and invoke the Lambda function.

AWS Lambda receives the JSON input, passes it to the handler, and executes the Python code based on the provided values.

During execution, the function processes the input and generates an output. The execution process also provides information about whether the function completed successfully or encountered an error.

#

<img width="1092" height="571" alt="image" src="https://github.com/user-attachments/assets/284560dd-dcf3-4ad9-9304-f84f41d149e3" />

#

## Step 9: Checking the Execution Result

After the function is executed, the execution result is displayed in the AWS Lambda console.

The result section contains the output returned by the function. It also provides execution details such as the request ID, duration, and memory information.

The returned output is checked to verify whether the function is processing the supplied input correctly. Successful execution confirms that the deployed code is running as expected for the given test event.

#

<img width="1055" height="572" alt="image" src="https://github.com/user-attachments/assets/104e8ac0-9490-4fe2-ba73-ba1b46e48595" />

#

## Step 10: Monitoring Function Execution and Viewing Logs

The Monitor section provides information about the execution and performance of the Lambda function.

AWS Lambda integrates with Amazon CloudWatch to collect execution logs and monitoring information. These logs help identify errors, understand function behavior, and troubleshoot issues.

The available logs can be opened to view details generated during function execution, including output messages and error information.

Monitoring is useful for checking whether the function is working correctly and identifying problems during execution.

#

<img width="1070" height="570" alt="image" src="https://github.com/user-attachments/assets/882dae59-9a7b-436c-8380-aa25cb498a9e" />

#

## Step 11: Configuring the Lambda Function URL

A Function URL provides an HTTPS endpoint that can be used to invoke a Lambda function directly through a web browser or an HTTP client.

The Configuration section is opened, and the Function URL option is selected. The Edit option is used to configure the endpoint settings.

This feature makes it possible to access the Lambda function without creating a separate API Gateway configuration.

#

<img width="1072" height="498" alt="image" src="https://github.com/user-attachments/assets/cf7811d9-844d-411b-b52b-1a9686842cbd" />

#

## Step 12: Selecting the Authentication Type

The Function URL configuration provides different authentication options that control access to the Lambda function.

The authentication type is selected as **NONE** to allow the function URL to be accessed without AWS IAM authentication.

With this configuration, the endpoint can be invoked directly through a browser or HTTP request. Since no authentication is required, the URL becomes publicly accessible, so it should only be used for suitable testing or applications with appropriate security measures.

The configuration is saved to apply the selected authentication settings.

#

<img width="1066" height="573" alt="image" src="https://github.com/user-attachments/assets/6538ece9-9ba5-4025-b59a-d2b87f65674e" />

#

## Step 13: Generating and Accessing the Function URL

After completing the Function URL configuration, AWS generates an HTTPS endpoint for the Lambda function.

The generated URL acts as an access point for invoking the function through an HTTP request. It can be copied and opened in a web browser to check the response returned by the Lambda function.

The endpoint can also be shared with other users or applications when public access is intended.

The URL allows the function to receive requests without requiring direct access to the AWS Management Console.

#

<img width="1066" height="518" alt="image" src="https://github.com/user-attachments/assets/48667df8-aab6-4712-8848-7ae80908154b" />

#

<img width="1185" height="231" alt="image" src="https://github.com/user-attachments/assets/df55d739-176b-413f-b161-191cec632b33" />

#

## Step 14: Implementing a Basic Calculator Using AWS Lambda

A basic calculator operation is implemented using a Python Lambda function. The function accepts two numerical values and an operation through the incoming event data.

The calculator supports four basic arithmetic operations:

- **Addition:** Adds two numbers.
- **Subtraction:** Finds the difference between two numbers.
- **Multiplication:** Multiplies two numbers.
- **Division:** Divides the first number by the second number.

The function checks the requested operation and performs the corresponding calculation. A separate condition is included to handle division by zero, preventing an invalid division operation and returning an appropriate error message.

An example of the calculator logic is shown below:

```python
def lambda_handler(event, context):
    num1 = float(event["num1"])
    num2 = float(event["num2"])
    operation = event["operation"]

    if operation == "add":
        result = num1 + num2

    elif operation == "sub":
        result = num1 - num2

    elif operation == "mul":
        result = num1 * num2

    elif operation == "div":
        if num2 == 0:
            return {
                "error": "Division by zero is not allowed"
            }
        result = num1 / num2

    else:
        return {
            "error": "Invalid operation"
        }

    return {
        "result": result
    }
```

The function is deployed after entering the code. Different input values and operations can then be tested to verify the calculator's functionality.

The generated Function URL provides a way to invoke the Lambda function through HTTP requests. When the URL is accessed with suitable input, the function processes the requested calculation and returns the corresponding response.

The division-by-zero condition is also checked to ensure that the function handles invalid input without performing an unsafe calculation.

#

<img width="1091" height="602" alt="image" src="https://github.com/user-attachments/assets/d9be9fa2-988a-44c5-b6c9-ed90153899f2" />

#

<img width="1123" height="592" alt="image" src="https://github.com/user-attachments/assets/8a5a3794-17f0-4559-937c-a0c2e9cafe38" />

#

<img width="1097" height="586" alt="image" src="https://github.com/user-attachments/assets/f6bfdf1e-fc66-47b2-b20c-a13e70e41bbb" />

#

<img width="1092" height="392" alt="image" src="https://github.com/user-attachments/assets/255e8b2b-0676-4831-863b-a0c098a3d8da" />

#

<img width="1162" height="596" alt="image" src="https://github.com/user-attachments/assets/49ca5e7d-0ba6-4312-b747-907502a2441b" />

#

<img width="1120" height="602" alt="image" src="https://github.com/user-attachments/assets/666b4497-67d3-4b52-b7d3-2d42f96dfa28" />

#

<img width="1357" height="382" alt="image" src="https://github.com/user-attachments/assets/4582c984-a901-40be-9088-21fbf08eb6f9" />

#

<img width="1291" height="120" alt="image" src="https://github.com/user-attachments/assets/50f3e3b4-3dff-4a8b-a529-0987c6229ca2" />

#

# 8. Conclusion

AWS Lambda provides a serverless environment for executing application code without the need to manage or maintain servers. It simplifies application development through automatic scaling, event-driven execution, and integration with other AWS services.

The implementation covers creating a Lambda function, selecting the Python runtime, writing and deploying code, configuring test events, and monitoring execution through CloudWatch logs.

The Function URL configuration demonstrates how a Lambda function can be accessed through an HTTPS endpoint. The basic calculator implementation further explains how Lambda can process input data, perform arithmetic operations, and return results through a serverless function.

Overall, AWS Lambda is useful for building lightweight backend applications, automating tasks, and developing event-driven solutions in the cloud.
