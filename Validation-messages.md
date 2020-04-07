## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Research into this pattern](#research-into-this-pattern)<br>

<hr>

## User needs
To ensure the information that the user gives is valid, a check is performed. This confirms if there’s a validation error and informs the user what has gone wrong and how to fix it.

<br>

## How it works
Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label                          | Field Type     | Validation messages                     |
| ------------------------------ | -------------- | --------------------------------------- |
| First name                     | Text           | Check the {field name} and try again    |
| Last name                      | Text           | Check the {field name} and try again    |
| Date of birth                  | Memorable date | Check the date and try again            |
| Enter the date                 | Date picker    | Check the {field name} and try again    |
| Postcode lookup                | Alphanumeric   | Check the {field name} and try again    |
| Address line 1                 | Alphanumeric   | Check the {field name} and try again    |
| Town                           | Text           | Check the {field name} and try again    |
| Enter your postcode            | Text           | Check the {field name} and try again    |
| Enter the postcode             | Text           | Check the {field name} and try again    |
| Phone number                   | Alphanumeric   | Check the {field name} and try again    |
| Email address                  | Text           | Check the {field name} and try again    |
| Confirm the/your email address | Text           | You must confirm the/your email address |

<br>

## Research into this pattern
For the development of this pattern, we looked closely at:

[GOV.UK - Validation](https://design-system.service.gov.uk/patterns/validation/)<br>
[GOV.UK - Error messages](https://design-system.service.gov.uk/components/error-message/)