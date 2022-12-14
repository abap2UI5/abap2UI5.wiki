## 1. Install the project with abapGit 
Install the abap2ui5 project with abapgit on your abap system. <br>
Repository URL: https://github.com/oblomov-dev/abap2ui5.git

|On-Premise System (ABAP Standard)|Cloud System (ABAP Cloud)|
|----------|-------------|
|https://docs.abapgit.org/guide-online-install.html|https://developers.sap.com/tutorials/abap-environment-abapgit.html|

## 2. Start the abap2ui5 framework
Next we have to find the HTTP Endpoint of the abap2ui5 repository on the system.<br>
On-Premise System (ABAP Standard):<br>
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/102328295/207576113-f6664783-42a1-45c0-b128-3ce7c16659f8.png">
Cloud System (ABAP Cloud): <br>
<img width="1000" alt="image" src="https://user-images.githubusercontent.com/102328295/207576136-971e786c-0e31-4542-a177-812ac1ab649b.png">
<br>
Then start the url and the landing page is loaded: <br>
<img width="600" alt="image" src="https://user-images.githubusercontent.com/102328295/207576442-38f44e8d-a8ea-4a6f-a74a-21e7469ac169.png">

The abap2ui5 project is now installed successfully. You have two demo applications to get an overview of the functionality of the framework. <br> Next we can start building our first own ui5 application.

## 3. Develope your first own ui5 application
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
[For a more detailed example, you can also use this code](https://github.com/oblomov-dev/abap2ui5/blob/main/src/90/z2ui5_cl_app_demo_02.clas.abap)<br>
Next fill in the classname in the abap2ui5 landing page from above.
<img width="500" alt="image" src="https://user-images.githubusercontent.com/102328295/207590198-4a467776-eda0-4005-b33a-1b701ebccb43.png"><br>
A new app link is generated (url parameter app=<yourclassname>) and you can start your app by clicking this link (Step5).<br>
Thats all! Now you can start playing around and change for example the view or implement your own logic in the controller. Have fun!

## 4. Configuration
You have the possibility to change some framework parameters by changing the following attributes of the class Z2ui5_CL_HTTP_HANDLER:
<img width="700" alt="image" src="https://user-images.githubusercontent.com/102328295/207592136-9b5c9215-2c04-4a9a-a246-5b661f34d86f.png">
