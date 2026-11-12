# Introduction

Node.js is a popular technology used for server-side development and executing JavaScript outside a web browser. It allows developers to build web applications, APIs, real-time applications, and other software solutions using JavaScript.

If you are new to Node.js, starting with simple programming examples is one of the best ways to understand how it works. Writing your first program helps you learn basic concepts such as displaying output, declaring variables, performing calculations, using conditional statements, and creating functions.

In this article, we will explore several [first Node.js examples](https://www.tpointtech.com/nodejs-first-example) with source code, output, and detailed explanations. These examples are designed for beginners who want to develop a strong foundation in Node.js programming.

**What Is Node.js?**

Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript code outside web browsers.

It is built on Google's V8 JavaScript engine and provides built-in modules for working with files, operating systems, networks, and other system resources.

Some important features of Node.js include:

Cross-Platform Support: Runs on Windows, macOS, and Linux.

Asynchronous Programming: Supports non-blocking operations.

Built-in Modules: Provides modules such as HTTP, File System, Path, and OS.

JavaScript Support: Allows developers to use JavaScript for backend programming.

Open-Source Ecosystem: Offers a large collection of community-developed packages through npm.

**Prerequisites for Running Node.js Examples**

Before executing your first Node.js program, make sure you have the following:

Basic knowledge of JavaScript.

Node.js installed on your computer.

A code editor such as Visual Studio Code.

Access to a terminal or command prompt.

**Step 1: Install Node.js**

Visit the official Node.js website:

https://nodejs.org/

Download a suitable Long-Term Support (LTS) release and follow the installation instructions.

**Step 2: Verify the Installation**

Open the terminal or command prompt and execute:

node -v

This command displays the installed Node.js version.

Next, check npm:

npm -v

npm is the package manager commonly used to install and manage JavaScript packages.

**Step 3: Create a JavaScript File**

Create a new folder for your project and open it in your code editor.

Create a file named app.js. You can write your first Node.js program inside this file.

**Node.js First Program Examples**

Let's explore some simple Node.js programs to understand its basic functionality.

**Example 1: Print a Message Using console.log()**

The simplest Node.js program displays a message in the terminal using the console.log() function.

Code:

console.log('Hello TPoint Tech');

Output:

Hello TPoint Tech

Explanation:

The console.log() function displays information in the console. In this example, it prints the message "Hello TPoint Tech".

This is one of the easiest ways to test whether Node.js is installed and working correctly.

**Example 2: Perform an Arithmetic Operation in Node.js**

Node.js supports standard JavaScript arithmetic operations such as addition, subtraction, multiplication, and division.

Let's write a program to add two numbers.

Code:

const firstNumber = 20;
const secondNumber = 30;

const addition = firstNumber + secondNumber;

console.log(addition);

Output:

50

Explanation:

In this program, two variables are declared using the const keyword.

firstNumber stores the value 20.

secondNumber stores the value 30.

The addition operator (+) adds both numbers.

The result is stored in the addition variable.

console.log() displays the result.

**Example 3: Working with Variables in Node.js**

Variables are used to store information that can be accessed and processed throughout a program.

JavaScript provides three main ways to declare variables: var, let, and const.

Code:

const name = "John";
const age = 25;

console.log("Name:", name);
console.log("Age:", age);

Output:

Name: John
Age: 25

Explanation:

In this example, two variables are created using const.

The name variable stores a string value, while the age variable stores a numeric value.

The console.log() function displays both variables along with their labels.

**Example 4: Using Conditional Statements in Node.js**

Conditional statements allow a program to make decisions based on specific conditions.

The following example uses an if-else statement to determine whether a student has passed or failed.

Code:

const marks = 85;

if (marks >= 40) {
    console.log("Pass");
} else {
    console.log("Fail");
}

Output:

Pass

Explanation:

The variable marks stores the value 85.

The if statement checks whether the marks are greater than or equal to 40.

Since the condition is true, the program executes the if block and displays "Pass".

If the marks are below 40, the else block executes and displays "Fail".

**Example 5: Creating and Calling a Function in Node.js**

Functions are reusable blocks of code designed to perform specific tasks.

Let's create a simple function that accepts a name and returns a greeting message.

Code:

function greet(name) {
    return `Hello, ${name}!`;
}

console.log(greet("John"));

Output:

Hello, John!

Explanation:

The greet() function accepts a parameter called name.

When the function is called with the value "John", it returns the greeting message.

The returned value is then displayed using console.log().

Functions help organize code and reduce repetition in larger applications.

**Example 6: Create a File Using the File System Module**

Node.js provides a built-in File System module, commonly known as fs, for working with files and directories.

The following example creates a text file and writes content into it using the writeFile() method.

Code:

const fs = require('fs');

fs.writeFile(
    'sample.txt',
    'Welcome to TPoint Tech',
    (err) => {
        if (err) {
            console.error(err);
            return;
        }

        console.log('File created successfully.');
    }
);

Output:

File created successfully.

Explanation:

The require('fs') statement imports the built-in File System module.

The writeFile() method creates a file named sample.txt and writes the specified text into it.

The callback function checks whether an error occurred during the operation. If there is no error, a success message is displayed.

The operation is asynchronous, meaning Node.js can continue processing other tasks while the file operation completes.

**Example 7: Get the Current File Name Using the Path Module**

The Path module is a built-in Node.js module that provides utilities for working with file and directory paths.

Let's use the basename() method to retrieve the name of the current file.

Code:

const path = require('path');

console.log(path.basename(__filename));

Output:

app.js

Explanation:

The require('path') statement imports the Path module.

The __filename variable contains the complete path of the currently executing CommonJS file.

The basename() method extracts the final file name from that path.

In this example, the output is app.js.

**Example 8: Retrieve Operating System Information**

Node.js provides a built-in OS module that allows developers to retrieve information about the operating system and computer environment.

The following example displays the operating system platform and processor architecture.

Code:

const os = require('os');

console.log(os.platform());
console.log(os.arch());

Sample Output:

win32
x64

Explanation:

The require('os') statement imports the operating system module.

os.platform() returns the operating system platform.

os.arch() returns the CPU architecture for which the Node.js binary was compiled.

The output may differ depending on the operating system and Node.js installation.

**How to Execute a Node.js Program**

After writing your program, follow these steps to execute it.

Step 1: Save your JavaScript file as app.js.

Step 2: Open the terminal in the folder containing the file.

Step 3: Execute the following command:

node app.js

Step 4: Press Enter to run the program.

Step 5: View the output in the terminal.

For example, if your file contains:

console.log("Welcome to Node.js");

The terminal displays:

Welcome to Node.js

**Benefits of Practicing Node.js Examples**

Working with simple Node.js programs helps beginners understand important programming concepts.

Some major benefits include:

Understanding JavaScript Execution: Learn how JavaScript runs outside a browser.

Learning Core Concepts: Practice variables, functions, conditions, and operators.

Working with Built-in Modules: Understand how Node.js interacts with files and operating system information.

Improving Problem-Solving Skills: Develop logical thinking through practical coding exercises.

Preparing for Backend Development: Build a foundation for creating servers, APIs, and web applications.

**Conclusion**

Learning Node.js becomes easier when you start with simple programming examples. From displaying messages using console.log() to performing calculations, working with variables, creating functions, and accessing built-in modules, these programs introduce the fundamental concepts of Node.js.

By practicing these examples, beginners can develop a better understanding of JavaScript execution in a server-side environment.

Once you are comfortable with these basics, you can move forward to more advanced topics such as Node.js modules, file handling, HTTP servers, npm, Express.js, and database connectivity.

To continue learning, explore more programming tutorials and practical examples on TPointTech, where you can strengthen your knowledge of Node.js, JavaScript, and backend development.
