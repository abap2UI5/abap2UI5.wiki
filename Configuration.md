## Theme, Repository, Title
In your HTTP Handler you can also change the theme, ui5 path and the browser title.

The following default parameter are used:
```abap
   CLASS-METHODS main_index_html
      IMPORTING
        library_path    TYPE clike DEFAULT `https://sdk.openui5.org/resources/sap-ui-core.js`
        theme           TYPE clike DEFAULT `sap_horizon`
        title           TYPE clike DEFAULT `abap2UI5`
      RETURNING
        VALUE(r_result) TYPE string.
```

An example for changing the configuration looks like this:
```abap
    DATA(lv_resp) = ``.
    CASE request->get_method( ).

      WHEN 'GET'.

        DATA(lv_ui5_path) = `resources/sap-ui-core.js`.
        DATA(lv_theme)    = 'sap_horizon'.
        DATA(lv_title)    = `My title`.

        lv_resp = z2ui5_cl_http_handler=>main_index_html(
            library_path = lv_ui5_path
            theme        = lv_theme
            title        = lv_title ).

      WHEN 'POST'.
        lv_resp = z2ui5_cl_http_handler=>main_roundtrip( ).

    ENDCASE.

    response->set_status( 200 )->set_text( lv_resp ).
```

You can change the parameter via source code and also read the sap customizing at this position. To synchronize the abap2UI5 Apps with all other UI5 Apps in your system, read the following customizing and call the method 'main_index_html' with its parameters:
![bild1](https://user-images.githubusercontent.com/102328295/228519154-7938e4eb-c582-41e5-8e87-1d6ecf3c6c85.png)
