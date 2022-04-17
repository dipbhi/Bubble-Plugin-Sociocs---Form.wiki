## Plugin Installation
* In the Bubble dashboard, go to "Plugins".
* Click on "+ Add Plugins".
* Search for "Sociocs - Form".
* Click on "Install".

## Plugin Configuration

### Sociocs
* Sign up or login on https://app.sociocs.com.
* Select "Form" in the "Connect a new channel" page. If you are an existing user, after logging in, click on "Channels" menu on the top, click on "+" button to go to the "Connect a new channel" page.
* Enter "Form name", check "Key authorization", and click "Next". **You don't need to add fill out any other information.** Even if you would like to add "reCAPTCHA" validation in your form, leave "reCAPTCHA v2" unchecked. You would have to use Bubble's reCAPTCHA plugin. (Instructions are below. For now, you can continue with this setup.)
![image](https://user-images.githubusercontent.com/12301512/163722991-2b6a2b66-c343-4cd9-9dd4-eaf04b5208e5.png)

* On the next page, click "Done", which should take you to the Channels page.
* Click on the "Form" channel you just added, and find API URL, and SECRET KEY (value shown under "Key authorization").
![image](https://user-images.githubusercontent.com/12301512/163722898-e25430d3-c2b9-4e6c-863d-fa805d8852e2.png)

### Bubble Editor
* Go to the "Sociocs - Form" plugin in the Bubble Editor.
* Add "API URL" and "SECRET KEY" configuration parameters. 
* Bubble also shows fields for adding dev keys (i.e. "API URL - dev.", "SECRET KEY - dev."). You can leave them blank.

## Creating a Form in Bubble (e.g. Contact Us form)
### Bubble Editor - Design tab/page
* Add input fields (e.g. Name, Email address, Message etc.), and a button in your bubble app's page (You can create a separate page for this, or add input fields in an existing page such as index.html). You should also add an "Alert" element, to show a message to the user upon the form submission.
![image](https://user-images.githubusercontent.com/12301512/163725288-9c8cb66b-2973-41c9-b3cf-28fa7e99cf86.png)

* If you would like to add reCAPTCHA verification, install and configure Bubble's reCAPTCHA plugin by following the instructions available here: https://manual.bubble.io/core-resources/bubble-made-plugins/recaptcha. Add "reCaptcha form" element above the submit button you added in the previous step.

### Bubble Editor - Workflow tab/page
* If you have added Bubble reCAPTCHA element in the form, add an additional condition in the Button Submit handler to ensure reCAPTCHA checkbox is checked.
![image](https://user-images.githubusercontent.com/12301512/163722241-90402851-ae63-499e-b4a0-af9bf40621e3.png)

* Add a new action for the button. 
![image](https://user-images.githubusercontent.com/12301512/163722333-6674d3f3-4b7d-49ec-90d3-7b654a793e42.png)

* In the action popup, select "Plugins -> Submit Sociocs Form". 
![image](https://user-images.githubusercontent.com/12301512/163722506-494526cc-766d-4d44-afbb-4b98320e798c.png)

* In the "Submit Sociocs Form" popup, add key/value mapping for each input field you created. 
  * Use lowercase naming for the keys. 
  * Email address, and Name field related keys must be called "email", and "name", so that Sociocs can identify those fields as such. 
  * "email" key is required. 
  * "name" key is optional but recommended. 
  * For a Contact Us form - keys are usually "name", "email", and "message". If you have additional input fields in your Bubble form, you can add mapping for those too. Name keys how you would like to see them on Sociocs inbox upon form submission.
![image](https://user-images.githubusercontent.com/12301512/163722613-00bf0a75-4890-4d7f-aecb-1f2ef1d1345f.png)

* Add a new action (step 2) for the button.
* In the action popup, select "Element action -> Show message".
![image](https://user-images.githubusercontent.com/12301512/163723319-3f953b53-d895-4084-9e3b-8f9fbf01df89.png)

* In the "Show message" popup, select alert element in the "Element" dropdown, and add a condition to match step1's result to an "Arbitrary text" of "success".
![image](https://user-images.githubusercontent.com/12301512/163723455-f27722be-5b33-440a-b4e2-9749a6cc9f12.png)

You are all set to accept form submissions in your Bubble app! These form submissions can be seen and replied-to from https://app.sociocs.com or [mobile app](https://mobileapps.page.link/sociocs). **Don't forget to enable browser and mobile app notifications, so that you can reply to your users/customers right away.**