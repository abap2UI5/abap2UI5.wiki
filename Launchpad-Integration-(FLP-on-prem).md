Abap2UI5 is based on a single page index.html, therefore it is not compatible to FLP out of the box (FLP replaces the index.html). But it is possible to encapsulate abap2UI5 in a UI5 standard app - instructions are written here:

**!!! This is a proof of concept and there is still work to do, see [ISSUE](https://github.com/oblomov-dev/abap2UI5/issues/131) !!!**

<img width="800" alt="Bildschirm­foto 2023-03-29 um 10 47 11" src="https://user-images.githubusercontent.com/102328295/228488137-eb32f060-1c69-44c4-8bc1-f09dbce6c216.png">

### 1 Create a new UI5 Application
(use the basic sap ui5 freestyle template)

### 2 Call abap2UI5 in the controller
```javascript
sap.ui.define([
    "sap/ui/core/mvc/Controller"
],
    /**
     * @param {typeof sap.ui.core.mvc.Controller} Controller
     */
    function (Controller) {
        "use strict";

        return Controller.extend("z2ui5.controller.View1", {
            onInit: function () {
                //Get startup parameters from the FLP target mapping 
                this.oStartupParameters = this.getView().getParent().getComponentData().startupParameters;
            },

            onAfterRendering: function () {
                //Get apphandler
                var oPage = this.getView().byId("page");
                var sIFrameId = "iFrameId1";
                 
                //Get ABAP2UI5 app ID
		var sAppId;
	        if (!this.oStartupParameters.appid) {
			var oMessageStrip = this.getView().byId("messageStripId");
			oMessageStrip.setVisible(true);
			return;
		} else {
			sAppId = this.oStartupParameters.appid[0];
		}

                var sUrl;
                sUrl = "/sap/bc/http/sap/<your handler>?app=" + sAppId;

                //Set HTML "iFrame" content
                var sContent =
                    '<iframe id="' + sIFrameId + '" height="98%" width="100%" frameborder="0" src="' + sUrl + '" ></iframe>';
    
                //Create new HTML page
                var oPageHtmliFrame = new sap.ui.core.HTML({
                    preferDOM: true,
                    content: sContent
                });
    
                //Add new iFrame to page
                oPage.addContent(oPageHtmliFrame);
            }
        });
    });

```
### 3 Adjust the view
```javascript
<mvc:View controllerName="z2ui5.controller.View1"
    xmlns:mvc="sap.ui.core.mvc" displayBlock="true"
    xmlns="sap.m">
    <Page id="page" showHeader="false">
        <content><MessageStrip id="messageStripId" text="Please maintain a Application ID (appid) in your FLP target mapping{i18n>ErrorMessage}" type="Error" showCloseButton="false" showIcon="true" visible="false"/>
        </content>
    </Page>
</mvc:View>
```
### 4 Deploy the new app
(deploy to your abap system)

### 5 Configure your FLP
<img width="800" alt="image" src="https://user-images.githubusercontent.com/102328295/229274313-0363c430-ed04-483a-8ad3-e4820ae19b89.png">