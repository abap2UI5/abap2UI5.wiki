## 1. Create your first UI5 application
Create a new abap class - for example, use the following sample code:

``` ABAP
CLASS z2ui5_cl_app_demo_01 DEFINITION PUBLIC.

  PUBLIC SECTION.

    INTERFACES z2ui5_if_app.

    DATA product  TYPE string.
    DATA quantity TYPE string.
    DATA check_initialized TYPE abap_bool.

ENDCLASS.

CLASS Z2UI5_CL_APP_DEMO_01 IMPLEMENTATION.

  METHOD z2ui5_if_app~controller.

    CASE client->get( )-lifecycle_method.

      WHEN client->cs-lifecycle_method-on_event.

        IF check_initialized = abap_false.
          check_initialized = abap_true.
          product  = 'tomato'.
          quantity = '500'.
          RETURN.
        ENDIF.

        CASE client->get( )-event.
          WHEN 'BUTTON_POST'.
            client->popup_message_toast( |{ product } { quantity } - send to the server| ).
        ENDCASE.

      WHEN client->cs-lifecycle_method-on_rendering.

        client->factory_view(
            )->page( title = 'abap2UI5 - First Example'
            )->simple_form( 'Form Title'
                )->content( 'f'
                    )->title( 'Input'
                    )->label( 'quantity'
                    )->input( client->_bind( quantity )
                    )->label( 'product'
                    )->input(
                        value   = product
                        enabled = abap_false
                    )->button(
                        text  = 'post'
                        press = client->_event( 'BUTTON_POST' ) ).
    ENDCASE.
  ENDMETHOD.
ENDCLASS.
```
## 2. Start your application
Start the new UI5 App by filling the classname into the ABAP2UI5 landing page.<br>
<img width="700" alt="image" src="https://user-images.githubusercontent.com/102328295/228538152-8683f2bb-e32c-47d3-ab5b-d9223b85a66a.png"><br>
A new app link is generated (url parameter app=<yourclassname>) and you can start your app by clicking this link (Step5).<br>
<img width="700" alt="image" src="https://user-images.githubusercontent.com/102328295/208121568-a1211ccc-be8c-41f2-834b-da097f165579.png">
<br>
Cangratulations, you developed your first standalone UI5 application in pure ABAP!