## **Contents**

[– User needs](#user-needs)<br>
[– How it works](#how-it-works)<br>
[– Status](#status)<br>
[– Error messages](#error-messages)<br>
[– Accessibility statement](#accessibility-statement)<br>
[– Image examples](#image-examples)<br>
[– Research into this pattern](#research-into-this-pattern)<br>
[– Date added to the library](#date-added-to-the-library)<br>
[– Discuss this pattern](#discuss-this-pattern)<br>

<hr>


## User needs

This pattern is to help users provide an address. 

<br>

## How it works

The address picker identifies a Stockport address by having users entering their postcode and selecting their address from a list. For occasions where necessary, there is also an option to enter address manually.

### Address picker
When using the address picker, you should:

Use inset text to inform the user when the address picker is restricted to Stockport addresses only.
Allow people to enter their postcodes in upper or lower case and with or without spaces.
Provide a manual option – this should be presented as a link.

### Manual input
When using the manual input, you should:

* Make all text inputs mandatory except, Address line 2 which is optional.
* Accommodate for long addresses using larger character allowances. For example, users who might include a flat number or house name.
* Allow people to enter their postcodes in upper or lower case and with or without spaces.

Use the autocomplete attribute on address fields
Use the autocomplete attribute when asking for a user’s address. This lets browsers autofill the information on a user’s behalf if they’ve entered it previously.

If you are asking users to enter their address in multiple fields, set the autocomplete attribute on all fields using:

For fields labelled ‘Postcode’
For fields labelled ‘Address Line 1’
For fields labelled ‘Address Line 2’
For fields labelled ‘Town’

Do not spellcheck user’s addresses
To make sure the user’s addresses will not be spellchecked, set the spellcheck attribute to false.

<br>

##  Services where this pattern is used and link to test example.
Please click the link to explore what service this pattern is used in: Link-to-master-file.

<br>

## Status
Working progress

<br>

## Error messages
For styling follow GOV.UK

Use this message when an invalid address has been entered:

Check the postcode and try again
<br>
Check the Address Line 1 and try again
<br>
Check the Town and try again

<br>

## Accessibility statement
This pattern has a rating of AA.

Accessibility testing is the process of testing the pattern for ease of use with specific disabilities. Please see our accessibility guidelines.


## Improvements
To make it AAA, we need to:

Add...

<br>

## Image examples
Image of pattern here..

<br>

## Research into this pattern
For the development of this pattern, we looked closely at:
GOV.UK
Smashing magazine - one thing per page

<br>

## Date added to the library
This pattern was added month + year

<br>

## Discuss this pattern