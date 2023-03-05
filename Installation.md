## 1. Install the project with abapGit 
Repository URL: https://github.com/oblomov-dev/abap2ui5.git <br>
For old systems (NW 7.03 to 7.40) use the low syntax [branch](https://github.com/oblomov-dev/ABAP2UI5/tree/main_v702)
|On-Premise System (ABAP Standard)|Cloud System (ABAP Cloud)|
|----------|-------------|
|[abapGit Tutorial](https://docs.abapgit.org/guide-online-install.html)|[SAP Developer Tutorial](https://developers.sap.com/tutorials/abap-environment-abapgit.html)|

## 2. Create a new HTTP Service
|On-Premise System (ABAP Standard)|Cloud System (ABAP Cloud)|
|----------|-------------|
|[Creating and Configuring ICF Services](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/753088fc00704d0a80e7fbd6803c8adb/48d182abf6c96745e10000000a421937.html?version=7.40.24&locale=en-US)|[Create an HTTP Service in SAP BTP ABAP Environment](https://developers.sap.com/tutorials/abap-environment-create-http-service.html)|

## 3. Developing a new HTTP Request Handler
Call the ABAP2UI5 framework by copying the following implementation into your handler method:
#### ABAP Cloud
```abap
METHOD if_http_service_extension~handle_request.

   z2ui5_cl_http_handler=>client = VALUE #(
      t_header = request->get_header_fields( )
      t_param  = request->get_form_fields( )
      body     = request->get_text( ) ).

   DATA(lv_resp) = SWITCH #( request->get_method( )
      WHEN 'GET'  THEN z2ui5_cl_http_handler=>main_index_html( )
      WHEN 'POST' THEN z2ui5_cl_http_handler=>main_roundtrip( ) ).

   response->set_status( 200 )->set_text( lv_resp ).

ENDMETHOD.
```
#### ABAP Standard:
[Developing a HTTP Request Handler](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/753088fc00704d0a80e7fbd6803c8adb/48d402801904154ee10000000a421937.html?version=7.40.24&locale=en-US)
```abap
METHOD if_http_extension~handle_request.

   DATA lt_header TYPE tihttpnvp.
   server->request->get_header_fields( CHANGING fields = lt_header ).

   DATA lt_param TYPE tihttpnvp.
   server->request->get_form_fields( CHANGING fields = lt_param ).

   z2ui5_cl_http_handler=>client = VALUE #(
      t_header = lt_header
      t_param  = lt_param
      body     = server->request->get_cdata( ) ).

   DATA(lv_resp) = SWITCH #( server->request->get_method( )
      WHEN 'GET'  THEN z2ui5_cl_http_handler=>main_index_html( )
      WHEN 'POST' THEN z2ui5_cl_http_handler=>main_roundtrip( ) ).

   server->response->set_cdata( lv_resp ).
   server->response->set_status( code = 200 reason = 'success' ).

ENDMETHOD.
```

## 4. Call the ABAP2UI5 landing page
Use your new http endpoint to see the ABAP2UI5 landing page:<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/102328295/207576442-38f44e8d-a8ea-4a6f-a74a-21e7469ac169.png">

ABAP2UI5 is now ready to use. You have some demo applications to get an overview of the functionality of the framework. Next you can develope your first own ui5 application.