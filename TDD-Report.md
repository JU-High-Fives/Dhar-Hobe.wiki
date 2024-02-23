# Test Driven Development Report for “Dhar-Hobe”- A Bangladeshi Product Renting System
## Author:  
_`Iffat Ara Sanzida (IA)`_

## Introduction

Test Driven Development is the process in which test cases are written before the code that validates those cases. It depends on the repetition of a very short development cycle. Test Driven Development is a technique in which automated Unit tests are used to drive the design and free decoupling of dependencies. The steps are as follows:
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/ebff15ac-2a80-4cdd-9cb6-dfbef4aaba8e)


1. **Add a test:** Write a test case that describes the function completely. In order to make the test cases, the developer must understand the features and requirements using user stories and use cases.
2. **Run all the test cases** and make sure that the new test case fails.
3. **Write the code** that passes the test case.
4. **Run the test cases**.
5. **Refactor code:** This is done to remove duplication of code.
6. **Repeat the above-mentioned steps** again and again.

## Pre-requisites

**Tools:** Virtual Studio Code  
**Framework:** Python-Django  
**Unit Testing Tool:** Django’s built-in testing framework for unit testing.  
**For Generating Test Report:** `pip install coverage`

## Procedure

1. Create a `tests.py` file to write test cases. <br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/d74fb489-e387-4d81-81b0-b03ffda6d806)

2. From `django.test`, import Django’s built-in unit testing module `TestCase`. Also, import `RequestFactory` and `Client` for simulating various kinds of test cases.
3. Import all the files and modules you want to perform unit testing on. In our project’s case, we have imported `User`, elements of `models.py`, `views.py`, and `services.py`. <br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/50990eca-891a-4dde-b336-ced53bcba43c)

4. Now, write down the test cases. Follow the format mentioned in [Unit Testing](https://github.com/JU-High-Fives/Dhar-Hobe/wiki/Unit-Testing-Documentation-(unittest)) for test case writing. After adding test cases, to run the test cases of the functions in `views.py`, write `python manage.py test` in the terminal.
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/f1c667e6-693e-4464-9e09-177121d92a54)


## Test Case Fails
**Feature: Review Add Product Request** <br>
We have added 7 test cases, but 3 of them failed.
| ![Test Case 1](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/b4f98955-cfde-48b9-bfda-1ed91ed8c300) | ![Test Case 2](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/e8643300-d9c2-443a-806d-2fa1b16f9595) |
|-----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| ![Test Case 3](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/82ef279c-48dc-4edb-8c71-ae36347e99be) | ![Test Case 4](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/9e574f02-b954-4946-ba1d-35236c12908d) |



At the time of failure, the views functions for the 3 of them were as below:<br>

![image 1](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/111a05e8-1605-4a43-9c0b-74b53fdecfb0) <br> ![image 2](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/59a9c591-9ab0-4f9b-ba2b-e223c4fdbb07) ![image 3](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/2c5d64df-3285-4336-8267-2baa982d87e8) 






## Test Case Passes

The `test_add_product_rqsts_with_no_products` was failing as there were no conditions in the views for `add_product_rqsts` to handle the situation when there are no products for adding requests. After putting the condition, the test case ran successfully for that function.
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/55234f0a-b3d3-4320-b554-c2f847b1d8b0)

We have checked if the function is now performing ok for the test case by the following command.

![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/76dabbdd-9a3b-405a-a7e9-6f432ab6876b)
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/fe6f5e14-3b97-47d4-9169-66dfe13d861c)

Also, we have modified the template code in `approved_rqsts.html` and `disapproved_rqsts.html` as there were some errors. After modifying the needed codes in `views.py` file and template files, we have successfully passed all the test cases written in the `tests.py` file.
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/a356efac-d31d-42f2-a888-4788a3b4d60c)

## Test Cases Fails
**Feature: Review Return Product Request** <br>
For TDD, we have written the test cases first for ReturnRequest feature.<br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/322cb6d4-7398-4c42-a5ff-4bb2e921c1cc)<br>
After running the test cases, we can see that the test case fails.<br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/19ee9d7b-a073-4637-ad91-292e2e0f2784) <br>
At that time, the body of the return_requests function in views.py was not fully implemented. That’s why test case failed. <br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/2a63c4b0-e936-4229-ad02-faf35597f69e)

## Test Cases Passes
After modifying the body of the return_requests function in views.py according to the test functions in tests.py, the code looks as following:<br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/e4d3e78c-0f8b-4a19-97bf-fcd32c1c7a4f) <br>
After implementing the function body according to the test function, the test cases passes. <br>
![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/714476ea-1ba9-4f10-a207-41d3193f7932)




## Results

To measure the coverage and accuracy of the test cases upon the modules, write in the command line the following commands.

```
pip install coverage
coverage run manage.py test
coverage report
```

Basically, we have tested the modules in our project app and found the following coverage rate:

![image](https://github.com/JU-High-Fives/Dhar-Hobe/assets/51289468/dbd1dd75-e869-40df-94dc-c30549c6bc9a)

So, the total coverage is 90%.

## References

- [GeeksforGeeks - Test Driven Development (TDD)](https://www.geeksforgeeks.org/test-driven-development-tdd/)
- [Brainhub - Test Driven Development (TDD)](https://brainhub.eu/library/test-driven-development-tdd)
- [SWE-Wiki - Test Driven Development (TDD)](https://github.com/JU-CSE-27/swe-wiki/blob/master/resources/TDD.pdf)