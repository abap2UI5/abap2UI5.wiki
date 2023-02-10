## 1. Create your first UI5 application
Create a new abap class and use the following sample code:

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
## 2. Start your application
Start the new UI5 App by filling the classname into the ABAP2UI5 landing page.
<img width="500" alt="image" src="https://user-images.githubusercontent.com/102328295/207590198-4a467776-eda0-4005-b33a-1b701ebccb43.png"><br>
A new app link is generated (url parameter app=<yourclassname>) and you can start your app by clicking this link (Step5).<br>
<img width="700" alt="image" src="https://user-images.githubusercontent.com/102328295/208121568-a1211ccc-be8c-41f2-834b-da097f165579.png">
<br>
Cangratulations, you developed your first standalone UI5 application in pure ABAP!