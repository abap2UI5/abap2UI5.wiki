Per default abap2UI5 uses the OpenUI5 Library bootstrapping it from the OpenUI5 CDN. If needed, you can change this configuration.

## OpenUi5 vs. UI5
OpenUI5 is the OpenSource Library of UI5 - it is free for everyone (also non SAP Customers):
<br>
<img width="400" alt="image" src="https://user-images.githubusercontent.com/102328295/228526373-4d1edf27-2d95-4bc2-8683-568d617c0803.png">
<br>
Besides that the OpenUI5 Control Library is a bit smaller, check out the differences [here.](https://help.sap.com/docs/UI_ADD-ON_FOR_SAP_NETWEAVER_20/b4b7cba328bc480d9b373c7da9335537/5982a9734748474aa8d4af9c3d8f31c0.html?)<br>


## License
SAPUI5 is not a separate SAP product with a separate license. It's integrated in the following products: <br>
* SAP HANA, SAP Cloud Platform<br>
* SAP NetWeaver 7.4 or higher (included in the UI technologies (SAP_UI) component)<br>
* User interface add-on for SAP NetWeaver for SAP NetWeaver Application Server 7.3x<br>
<br>
**When when you are non-SAP-Customer or not sure about your license, just stay with OpenUI5.**

## Bootstrapping
#### On-Premise Scenario
In this case you should also bootstrap the UI5 library from your local system. Find out the path where your UI5 library is saved in the system. Normally it is:<br>
"/sap/public/bc/ui5_ui5/resources/sap-ui-core.js" or "resources/sap-ui-core.js"<br>
#### Cloud Scenario
When you use the BTP ABAP Environment or S/4 Public Cloud you should bootstrap the UI5 library from the SAP CDN:<br>
https://ui5.sap.com/resources/sap-ui-core.js<br>
You can also choose a specific release:<br>
https://ui5.sap.com/1.96/resources/sap-ui-core.js

## SAP License Terms
SAP makes some restrictions about bootstrapping from CDN, check this notes:<br>
* SAP Note [2943781](https://launchpad.support.sap.com/#/notes/2943781)
* SAP Note [3207822](https://launchpad.support.sap.com/#/notes/3207822)