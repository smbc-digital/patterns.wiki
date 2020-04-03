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

Use this pattern when a user has answered a question or a series of questions that don’t meet eligibility requirements to proceed with the form.  

<br>

## How it works

Eligibility end-point must: 
* provide a meaningful H1 explaining why the user is not eligible, for example: ‘We’re sorry, but you cannot use this form’ 
* give a reason why the user is not eligible to continue within the form  
* say what the user can do next after this page 

Eligibility end-point should: 

* provide a back to homepage option if required depending on the context 
* provide a call-to-action for the user if required depending on the context - this could be a button or a link 
* provide contact information, if it exists and helps meet a user need  

H1 examples might include: 
* We're sorry, but you cannot use this form 
* We're sorry, but you cannot request an additional black bin 
* It looks like you need additional recycling bins 

The call to action decides if a H2 is needed and if it is, what the H2 says.  
You can use 'why not' and 'what you can do next' or just one of these depending on what information is helpful to give to the user. 

* Breadcrumb is needed for this pattern as the user can’t go back in the form  

Button text: 

* Text on the primary button is dependent on the call to action 
* Text on the secondary button is usually 'go to the homepage’ dependant on the actions that the user can take. Or links could be used instead

<br>

## Services where this pattern is used and link to test example.

Please click the link to explore what service this pattern is used in:
[Link-to-master-file]().

<br>

## Status

Working progress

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
<div class="govuk-form-group govuk-form-group--error">
  <label class="govuk-label" for="address-postcode">
    Postcode
  </label>
  <span id="address-postcode-error" class="govuk-error-message">
    <span class="govuk-visually-hidden">Error:</span> Check the postcode and try again
  </span>
  <input class="govuk-input govuk-input--width-10 govuk-input--error" id="address-postcode" name="address-postcode" type="text" value="Not a postcode" aria-describedby="address-postcode-error" autocomplete="postal-code">
</div>
 ```

<br>

## Research into this pattern
For the development of this pattern, we looked closely at:<br>
[GOV.UK - problem with the service](https://design-system.service.gov.uk/patterns/problem-with-the-service-pages/)<br>
[GOV.UK - service unavailable](https://design-system.service.gov.uk/patterns/service-unavailable-pages/)<br>
[GOV.UK - page not found](https://design-system.service.gov.uk/patterns/page-not-found-pages/)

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