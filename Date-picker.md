## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Examples](#examples)<br>
[– Research into this pattern](#research-into-this-pattern)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>


## User needs
This pattern is to help users pick a date in the near future; the use of a calendar control can aid users to select the right date. A typical example is for booking an appointment.


<br>


## How it works

The date picker pattern allows users to enter a date, either with a textbox or the use of a visual representation of a calendar. 

The field input presents the resulting format in day, month and year or DD/MM/YYYY.

By presenting the user with a calendar, it allows them to easily see what day of the week and week of the month a particular date is in, which is made useful when picking dates.

The use of calendar control relies on HTML5 and should be treated as an enhancement; users should always be able to enter the date into a text field as well as use the control.

The user interface can vary from browser to browser, and not all browsers are compatible with HTML 5 calendar. In unsupported browsers, for example, IE and Safari the calendar diminishes to just a textbox.

<br>

## Status

Working progress

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| Date from     | If the text field is blank | Enter the postcode                          |
| Postcode lookup    | If the postcode is in the incorrect format | Enter a postcode in the correct format|
| Select the address below | If the user hasn't selected an address | Select [your/their] address from the list|
| Address line 1     | If the text field is blank | Enter [your/their] address                  |
| Town or city       | If the text field is blank | Enter the town or city                      |

<br>

## Accessibility statement

This pattern has a rating of AA.

Accessibility testing is the process of testing the pattern for ease of use with specific disabilities.
[Please see our accessibility guidelines.](https://www.stockport.gov.uk/accessibility-statement)


### Improvements

To make it AAA, we need to:

* Add...

<br>

## Examples

[Axure mockup - Date picker](https://app.axure.cloud/app/project/5yu46a/preview/t0uq3w)

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[GOV.UK]()<br>


<br>

## Discuss this pattern


<br>
