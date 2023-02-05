## 1. Install the project with abapGit 
Repository URL: https://github.com/oblomov-dev/abap2ui5.git

|On-Premise System (ABAP Standard)|Cloud System (ABAP Cloud)|
|----------|-------------|
|[abapGit Tutorial](https://docs.abapgit.org/guide-online-install.html)|[SAP Developer Tutorial](https://developers.sap.com/tutorials/abap-environment-abapgit.html)|

## 2. Create a new http endpoint
|On-Premise System (ABAP Standard)|Cloud System (ABAP Cloud)|
|----------|-------------|
|[SAP Documentation](https://help.sap.com/docs/SAP_NETWEAVER_AS_ABAP_FOR_SOH_740/753088fc00704d0a80e7fbd6803c8adb/48cf135f1afd2b63e10000000a42189d.html?version=7.40.24&locale=en-US)|[SAP Developer Tutorial](https://developers.sap.com/tutorials/abap-environment-create-http-service.html)|
#### ABAP Cloud:
```abap
  METHOD if_http_service_extension~handle_request.

    z2ui5_cl_http_handler=>client = VALUE #(
        t_header = request->get_header_fields( )
        t_param  = request->get_form_fields( )
        o_body   = z2ui5_cl_hlp_tree_json=>factory( request->get_text( ) )
     ).

    DATA(lv_resp) = SWITCH #( request->get_method( )
        WHEN 'GET'  THEN z2ui5_cl_http_handler=>main_index_html( )
        WHEN 'POST' THEN z2ui5_cl_http_handler=>main_roundtrip( )
      ).

    response->set_status( 200 ).
    response->set_text( lv_resp ).

  ENDMETHOD.
```

#### ABAP Standard:
```abap
method if_http_extension~handle_request.

 data lt_header type tihttpnvp.
    server->request->get_header_fields(
      changing
        fields = lt_header
    ).

    data lt_param type tihttpnvp.
    server->request->get_form_fields(
      changing
        fields             = lt_param
    ).

    z2ui5_cl_http_handler=>client = VALUE #(
        t_header = lt_header
        t_param  = lt_param
        o_body   = z2ui5_cl_hlp_tree_json=>factory( server->request->get_cdata( ) )
     ).

    data(lv_resp) = switch #( server->request->get_method( )
        when 'GET'  then z2ui5_cl_http_handler=>main_index_html( )
        when 'POST' then z2ui5_cl_http_handler=>main_roundtrip( )
      ).

    server->response->set_cdata( lv_resp ).
    server->response->set_status(
        code          = 200
        reason        = 'success'
    ).

  endmethod.
```

## 3. Start the ABAP2UI5 landing page
Call the http endpoint to see the ABAP2UI5 landing page:<br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/102328295/207576442-38f44e8d-a8ea-4a6f-a74a-21e7469ac169.png">

ABAP2UI5 is now ready to use. You have some demo applications to get an overview of the functionality of the framework. Next you can develope your first own ui5 application.

## 3. Develope your first UI5 application
(1/3) Create a new abap class and use the following sample code:

``` ABAP
CLASS z2ui5_cl_app_demo_01 DEFINITION PUBLIC.

  PUBLIC SECTION.

    INTERFACES z2ui5_if_app.

    DATA product TYPE string.
    DATA quantity TYPE string.

    DATA check_initialized TYPE abap_bool.

ENDCLASS.

CLASS z2ui5_cl_app_demo_01 IMPLEMENTATION.

  METHOD z2ui5_if_app~on_event.

    "set initial values
    IF check_initialized = abap_false.
      check_initialized = abap_true.

      product = 'tomato'.
      quantity = '500'.
    ENDIF.


    "user event handling
    CASE client->event( )->get_id( ).

      WHEN 'BUTTON_POST'.
        "do something
        client->popup( )->message_toast( |{ product } { quantity } ST - GR successful| ).

    ENDCASE.

  ENDMETHOD.

  METHOD z2ui5_if_app~set_view.

    "define selection screen
    view->factory_selscreen_page( title = 'My ABAP Application'
        )->begin_of_block( 'Selection Screen Title'
            )->begin_of_group( 'Stock Information'

                )->label( 'Product'
                )->input( product

                )->label( 'Quantity'
                )->input( quantity

                )->button( text = 'Post Goods Receipt' on_press_id = 'BUTTON_POST'
       ).

  ENDMETHOD.

ENDCLASS.

```
[For a more detailed example, you can also use this code](https://github.com/oblomov-dev/abap2ui5/blob/main/src/90/z2ui5_cl_app_demo_02.clas.abap)<br>
(2/3) Next fill in the classname in the abap2ui5 landing page from above.
<img width="500" alt="image" src="https://user-images.githubusercontent.com/102328295/207590198-4a467776-eda0-4005-b33a-1b701ebccb43.png"><br>
(3/3) A new app link is generated (url parameter app=<yourclassname>) and you can start your app by clicking this link (Step5).<br>
<img width="700" alt="image" src="https://user-images.githubusercontent.com/102328295/208121568-a1211ccc-be8c-41f2-834b-da097f165579.png">
<br>
Thats all! Now you can start playing around and change for example the view or implement your own logic in the controller. Have fun!