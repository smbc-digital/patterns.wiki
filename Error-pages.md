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

Use this page when there is an unexpected problem with the service or a technical problem. For example: 

* there is something wrong with the service 
* there are internal errors 
* there is an unforeseen problem 
* a page doesn't exist (known as a 404 error) 
* payment declined due to a technical error  
* payment declined due to the user’s card details being declined 

<br>

## How it works

Error pages must have:
* a meaningful H1 explaining the error, such as:  ‘Sorry, there is a problem with the service – service name if possible’ or ‘Something went wrong’ Provide more examples 

Error pages could:
* tell the user to ‘Try again later’ if required based on the error
* provide contact information, if it exists and helps meet a user need
* provide a back to homepage option – this could be presented as a link or a button depending on the error, such as payment declined would need a button to ‘continue to payment’

Contact information should either:
* provide a link to specific pages of the service if there’s a problem with the service, such as the service has gone down
* include all numbers and opening times for the service if required
* if it’s a 404 error then the information on the page would be a link to go back the homepage

Do not use: 
* jargon like ‘404’
* ‘We are experiencing technical difficulties’
* red text to warn people
* breadcrumbs
* A – Z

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