## Frontend/Javascript Troubleshooting

First make sure that debugging is activated:
<img width="1072" alt="image" src="https://user-images.githubusercontent.com/102328295/221956355-7939e247-6deb-4eee-8389-bef010e47fee.png">

Start the chrome developer tools and check the log. After every request the UI5 XML View is now written into the log:
<img width="1178" alt="image" src="https://user-images.githubusercontent.com/102328295/221957808-553a8def-401e-4e29-88d3-f2109dbed734.png">
Copy this and go to a xml validator to check if the xml is valid. For example: https://jsonformatter.org/xml-validator
<img width="1698" alt="image" src="https://user-images.githubusercontent.com/102328295/221958136-5e0bd948-e293-4742-a860-088e1018d03c.png">
In addition check if the UI5 View is a valid UI5 view in the BAS.



## Backend/ABAP Troubleshooting
ABAP2UI5 is based on a single http handler. Set a breakpoint here and check incoming requests and outgoing responses:
<img width="741" alt="image" src="https://user-images.githubusercontent.com/102328295/221956913-60dcf69b-23a0-4796-976d-fa9d3c6c4fc0.png">
