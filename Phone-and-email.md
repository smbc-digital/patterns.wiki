## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Services where this pattern is used](#services-where-this-pattern-is-used-and-link-to-test-example)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Code examples](#code-exampleslinks-to-gds)<br>
[– Research into this pattern](#research-into-this-pattern)<br>
[– Link to next related pattern](#link-to-next-related-pattern)<br>
[– Date of creation + review date](#date-of-creation--review-date)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>


## User needs
Use this pattern when the service requires a phone number or email address.

<br>

## How it works

If you are asking users for both details, then they should be presented on the same page, if a service is only collecting one of the two, then it be displayed on its own page.

### Phone number

When collecting a user’s phone number, you should:

* Allow users to enter a phone number in multiple formats. For example, this could be an area code, spaces, hyphens, brackets and dashes, and with +44.
* Validate phone numbers so you can let users know if they have entered one incorrectly. 

#### Use the autocomplete attribute on phone numbers 

Use the autocomplete attribute when asking for a phone number. This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their phone number, set the autocomplete attribute on all fields using: 

for fields labelled ‘phone number’ 

<br>

### Email

When asking users for their email address, you must: 

* Validate the email address

#### Use the autocomplete attribute on emails  

Use the autocomplete attribute when asking for an email address This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their email address, set the autocomplete attribute on all fields using: 

for fields labelled ‘email address’ 


#### Do not spellcheck user’s email addresses 

Make sure the user’s email addresses will not be spellchecked, set the spellcheck attribute to false. 

<br>

## Services where this pattern is used and link to test example.

Please click the link to explore what service this pattern is used in:
[Link-to-master-file]().

<br>

## Status

Working progress

<br>

## Error messages

For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

Use this message when an invalid phone number has been entered:
* Check the phone number and try again<br>

Use this message when an invalid email address has been entered:
* Check the email address and try again

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label                          | Error state    | Validation messages                     |
| ------------------------------ | -------------- | --------------------------------------- |
| First name                     | Text           | Enter your first name                   |
| Last name                      | Text           | Enter your last name                    |

<br>

## Accessibility statement

This pattern has a rating of AA.

Accessibility testing is the process of testing the pattern for ease of use with specific disabilities.
[Please see our accessibility guidelines.](https://www.stockport.gov.uk/accessibility-statement)


### Improvements

To make it AAA, we need to:

* Add...

<br>

## Code examples/links to GDS

 ``` js

 ```

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[Phone - GOV.UK](https://design-system.service.gov.uk/patterns/telephone-numbers/)<br>
[Email - GOV.UK](https://design-system.service.gov.uk/patterns/email-addresses/)<br>
[Smashing magazine - one thing per page](https://www.smashingmagazine.com/2017/05/better-form-design-one-thing-per-page/)

<br>

## Link to next related pattern

[Pattern 1]()<br>
[Pattern 2]()<br>

<br>

## Date of creation + review date

This pattern was created **.**.** and will be review **.**.**

<br>

## Discuss this pattern


<br>