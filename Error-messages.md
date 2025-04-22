## Error messages

Use an **error message** to identify when the user has not provided the information in the format you are expecting. To help the user, you should show an error message that allows them to fix the problem.

### Error messages should:

* directly include language from the question or fieldset label
* describe what has happened and tell the user how to fix it
* use both instructions and descriptions, but use them consistently
* be consistent and specific 

### Examples

**Enter**

Starting an error message with 'Enter...' tends to work for most text fields and text areas. Developers can choose whether to use a custom validation message when building the form, if they don't provide a custom validation message then a default error message starting with the word 'Enter' and using the default fieldset label. 

![image](https://github.com/user-attachments/assets/4fbafa7d-44d5-43cb-b04e-5ce3fce85b43)

**Select**

If the question has a yes or no answer then we can use 'Select yes if...' 

![image](https://github.com/user-attachments/assets/2e1251dc-2dc7-4af4-ab16-f2d0fbfb533e)

If there are multiple options to choose from and the question is specific then we can use what is in the question to form the validation.
for example:

![image](https://github.com/user-attachments/assets/03b8ddae-efc2-4f65-82b9-5f05041eb434)


If the question isn't specific enough to group the answers such as 'Select a country' then a list of countries. Only then would we make an exception to allow 'Select an option'. This is not best practice and should only be used if necessary.

**Note:** There might be some edge cases where 'Enter' or 'Select' might not work for the error message. If you come across this, contact someone in content or UX for guidance.


For more examples of error messages visit [GOV.UK Design System - Error message](https://design-system.service.gov.uk/components/error-message/). Scroll down to the bottom of the page to find the list of error message templates.

![image](https://github.com/user-attachments/assets/e367dedf-df64-4034-8919-b171e9f7632d) 

![image](https://github.com/user-attachments/assets/d8a3e222-bc02-436b-8d62-bdb69b71fb08)

Use the examples in the GOV.UK Design System, but if you need further help with writing an error message where you can't find an example, then speak to someone in the Content and UX team for help.

<br>