## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Styling decisions](#styling-decisions)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Examples](#examples)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>

## User needs
This pattern is to help users provide a street location via "Street lookup".

<br>

## How it works

The street picker identifies a Stockport street by having users entering a street name and selecting from a drop-down list.

### Street picker 

When using the address picker, you should: 

* Use inset text to inform the user there is a restriction to Stockport streets only.
* Allow people to enter a street name in upper or lower case.

<br>


#### Do not spellcheck user’s input 

To make sure the user’s input will not be spellchecked, set the spellcheck attribute to false. 

<br>

## Status

Working progress

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| Street lookup      | If the text field is blank | Enter the street name                       |
| Select the street below | If the user hasn't selected a street | Select the street from the list|

<br>

## Styling decisions

### SMBC Design System
The 'Change' link on the Select the street page will always be considered by browsers as a visited link as it will take the user back to the previous page to change their input. It is therefore accepted that this link will always be the 'visited' link colour as per the Design System.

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

[Axure mockup - street picker](https://5yu46a.axshare.com/#id=jzdtpl)

<br>

## Discuss this pattern


<br>