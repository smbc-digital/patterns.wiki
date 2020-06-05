## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Examples](#examples)<br>
[– Research into this pattern](#research-into-this-pattern)<br>
[– Date added to the library](#date-added-to-the-library)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>


## User needs
This pattern was created to make it as easy as possible for a user to enter their name. Use this pattern each time you need to ask for a user’s name as part of the service. You must only ask for people’s names if you need that information to deliver a service. 

<br>

## How it works

Use multiple fields to ask for a user’s name. Multiple name fields can accommodate a broad range of name types and means you can reliably extract parts of a name. The fields must be long enough to accommodate the users’ name, use data about existing users to do this.  

### Labelling name fields

Use: 

* ‘Title’ 
* ‘First name’ 
* ‘Last name’ 
* ‘Full name’ 

<br>

### When to use ‘Title’

Try and avoid asking for a person’s title, it’s extra work for the user, and you’re asking them to potentially reveal their gender or marital status.  
For some services, the title is mandatory as the backend system requires it. 
When using a title, it must be an open text box to allow the user to enter their content. 

<br>

### When to use ‘Full name’

Use ‘Full name’ when referring to names that users may not know the first and last name. An example would be a key worker in Debt Advice when the user may not know the first or last name and can still proceed through the form by just knowing part of their name. 

<br>

#### Use the autocomplete attribute on name fields

Use the autocomplete attribute when asking for a user’s name. This lets browsers autofill the information on a user’s behalf if they’ve entered it previously. 

If you are asking users to enter their name in multiple fields, set the autocomplete attribute on both fields using:

* For fields labelled ‘First name’
* For fields labelled ‘Last name’

<br>

#### Do not spellcheck user’s names 

Sometimes, browsers will spellcheck the information a user enters into a text input. To make sure the user’s names will not be spellchecked, set the spellcheck attribute to false. 

<br>

## Services where this pattern is used and link to test example.

Please click the link to explore what service this pattern is used in:
[Link-to-master-file]().

<br>

## Status

Working progress

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| Phone number       | If the text field is blank | Enter a phone number - use a/your/their/the |
| Phone number       | If the phone number is not in the correct format | Enter a phone number, like 01632 960 001, 07700 900 982 or +44 0808 157 0192  |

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

Name without title: [Axure mockup](https://5yu46a.axshare.com/#id=u36utu)

Name with the title: [Axure mockup](https://5yu46a.axshare.com/#id=um725g)

Full name: [Axure mockup](https://5yu46a.axshare.com/#id=71pp57)

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[GOV.UK](https://design-system.service.gov.uk/patterns/names/)<br>
[Smashing magazine - one thing per page](https://www.smashingmagazine.com/2017/05/better-form-design-one-thing-per-page/)

<br>

## Date added to the library

This pattern was added month + year

<br>

## Discuss this pattern


<br>