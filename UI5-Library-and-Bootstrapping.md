Per default abap2UI5 uses the OpenUI5 Library bootstrapping it from the OpenUI5 CDN. You can change this configuration [here.](https://github.com/oblomov-dev/abap2ui5/wiki/Configuration)

## OpenUi5 vs. UI5
OpenUI5 is the OpenSource Library of UI5 (with a reduced control library), you can check all differences between UI5 and OpenUI5 [here.](https://help.sap.com/docs/UI_ADD-ON_FOR_SAP_NETWEAVER_20/b4b7cba328bc480d9b373c7da9335537/5982a9734748474aa8d4af9c3d8f31c0.html?)<br>

## Bootstrapping
#### On-Premise Scenario
In this case you can bootstrap the UI5 library from your local system. Find out the path of your UI5 library in the system. Normally it is:<br>
"/sap/public/bc/ui5_ui5/resources/sap-ui-core.js" or "resources/sap-ui-core.js"<br>
#### Cloud Scenario
In a Cloud scenario, SAP gives a few recommendations concerning bootstrapping, you can find more information [here.](https://sapui5.hana.ondemand.com/sdk/#/topic/2d3eb2f322ea4a82983c1c62a33ec4ae.html)

## SAP License Terms
Be aware of the SAP license terms, when using UI5 or bootstrapping from CDN:<br>
* SAP Note [2943781](https://launchpad.support.sap.com/#/notes/2943781)
* SAP Note [3207822](https://launchpad.support.sap.com/#/notes/3207822)