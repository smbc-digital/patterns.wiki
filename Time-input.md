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
This pattern is to help users enter a specific time in hours and minutes; it's commonly used to book appointments and record events.

<br>

## How it works

It is good to note that this is an experimental design and we'll use the findings for future iterations. The pattern is an open text box time entry that presents the input using a 12-hour format, by hours and minutes with radio buttons for providing the am/pm option.

<br>

## Status

Working progress - experimental

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.

For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| Time               | If the text field is blank | Enter start time                            |
| Time               | If invalid time            | Enter a valid time                          |
| Time               | If am/pm is blank          | You must choose AM or PM                    |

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

[Axure mockup](https://jwstno.axshare.com/#id=pl897p)

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[GOV.UK](https://github.com/alphagov/govuk-design-system-backlog/issues/173)<br>


<br>

## Discuss this pattern


<br>