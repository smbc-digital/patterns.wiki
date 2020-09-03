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
Use this pattern when you are giving the user the option of how they would prefer to be contacted by the service.
<br>
## How it works

If you are asking users to select their preferred method of contact, then the first page will ask the user to select either **‘phone’** or **‘email’** using radio buttons.
<br>
**Inset text** can be added to the radio button page to tell the user why we are collecting their contact details, such as: 
‘We may need to get in touch with you about your [report]’ 
<br>

**If phone is selected:** 
<br>
The user is taken to a page where phone number is **mandatory** and email address is **optional**. You can provide **hint text** in this instance to tell the user that they’ll receive email confirmation **if** they provide an email address **as well** as phone number. But the preferred method for the service getting in touch with the user will be by phone number.  

<br>

**If email is selected:**
<br>
The user is taken to a page where email address is **mandatory** and phone number is **optional**. 

<br>

Only collect contact details if the service genuinely needs them, make sure that the service understands that not everyone has or can use a phone or email.

### Phone number

When collecting a user’s phone number, you should:

* Allow users to enter a phone number in multiple formats. For example, this could be an area code, spaces, hyphens, brackets and dashes, and with +44.
* We are only validating the phone number field when it is blank; this is due to an understanding that we will be researching how users react to no validations when typing a phone number.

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

If you are asking users to enter their email address, set the  autocomplete attribute on all fields using: 

for fields labelled ‘email address’ 


#### Do not spellcheck user’s email addresses 

Make sure the user’s email addresses will not be spellchecked, set the spellcheck attribute to false. 

<br>

## Status

Working progress

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| How would you like to be contacted?| If the text field is blank | Select if you'd like to be contacted by phone or email |
|                    |                            |                                             |
| Phone number       | If the text field is blank | Enter [a/your/their] phone number           |
|                    |                            |                                             |
| Email address      | If the text field is blank | Enter [your/their] email address            |
| Email address      | If the email address is not in the correct format | Enter an email address in the correct format, like name@example.com |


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

[Axure mockup - Preferred method of contact](https://5yu46a.axshare.com/#id=f72yyu)

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[Radios - GOV.UK](https://design-system.service.gov.uk/components/radios/)<br>
<br>

## Discuss this pattern


<br>