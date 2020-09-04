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
This pattern is to help users upload any supporting documents by:

- Upload supporting documents within an online from. 

- Upload supporting documents after completing an online form via a link on the success page or success email.

<br>

## How it works

### Java Script disabled - Mandatory in form document upload 

The user **must** upload their supporting documents within the form. 

Mandatory in form document upload allows users to select files from their device, view the files they have chosen in a table format with the opportunity to delete files, re-upload or upload more files and finally submit the form. 

When using mandatory in form document upload, you should:

* Include a list of required documents 
* Allow users to upload documents that fit the file type and size criteria
* Allow users to upload multiple files in one transaction
* Allow users to delete files

[Miro - Mandatory in from document upload](https://miro.com/app/board/o9J_kpA4kkU=/?moveToWidget=3074457348828709305&cot=12)



### Java Script disabled - Optional in form document upload 

The user **can** upload their supporting documents within the form. 

Optional in form document upload allows users to select files from their device, view the files they have chosen in a table format with the opportunity to delete files, re-upload or upload more files and finally submit the form. Or the user can press submit once they have reached the document upload page if they do not have any supporting documents to upload. 

When using optional in form document upload, you should:

* Include a primary and secondary button so that users can decide if they want to upload documents or submit. 
* Allow users to submit without uploading any documents. 
* Allow users to upload documents that fit the file type and size criteria
* Allow users to upload multiple files in one transaction
* Allow users to delete files

[Miro - Optional in from document upload](https://miro.com/app/board/o9J_kpA4kkU=/?moveToWidget=3074457348833421224&cot=12)



### Java Script disabled - Multiple mandatory and optional in form document upload

The user must upload the documents required on each mandatory upload page. An optional upload is included after the mandatory uploads, to allow the user to upload any additional files. This pattern is usually used for specific services that require legal or important documents. To ensure specific documents are uploaded, the uploads are split up into multiple mandatory upload pages to ensure no documents are missed and that the correct amount are uploaded.

When using mandatory and optional in form document upload, you should:

* Include more than one mandatory document upload page 
* List the documents needed on each page 
* Remind the user on the next page what documents they have already uploaded 
* Allow users to upload documents that fit the file type and size criteria
* Allow users to upload multiple files in one transaction
* Allow users to delete files
* If an optional upload is needed, include a primary and secondary button so that users can decide if they want to upload documents or submit
 



## Status

Working progress

<br>

## Error messages

Use a validation message to identify when the user has failed to provide the information in the format you are expecting. To help the user, you should show the user an error message that allows them to fix the problem.
 
For styling follow [GOV.UK](https://design-system.service.gov.uk/components/error-message/)<br>

| Label              | Error state                | Validation messages                         |
| ------------------ | -------------------------- | ------------------------------------------- |
| Postcode lookup    | If the text field is blank | Enter the postcode                          |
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

[Axure mockup - Stockport resident address picker](https://app.axure.cloud/app/project/5yu46a/preview/t0uq3w)

[Axure mockup - Non Stockport resident address picker](https://5yu46a.axshare.com/#id=guc3nv)

[Axure mockup - No manual input](https://5yu46a.axshare.com/#id=frcjnm)

<br>

## Research into this pattern

For the development of this pattern, we looked closely at:<br>
[GOV.UK](https://design-system.service.gov.uk/patterns/addresses/)<br>
[Smashing magazine - one thing per page](https://www.smashingmagazine.com/2017/05/better-form-design-one-thing-per-page/)

<br>

## Discuss this pattern


<br>