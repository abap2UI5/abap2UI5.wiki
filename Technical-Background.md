Server-Client Communication:

By calling the abap2ui5 HTTP service, first a generic one page ui5 application is send to the client:
<img width="1470" alt="image" src="https://user-images.githubusercontent.com/102328295/218127877-0a5c562f-2511-4b36-91aa-31456384a4f1.png">



After that every event creates an ajax roundtrip between server and client. The updated values and the event information is send with the request to the backend. The response includes a new UI5 XML View+JSON View Model.
<img width="1380" alt="image" src="https://user-images.githubusercontent.com/102328295/218127926-4c0b909f-e61f-4f74-ac4d-12c9af5c0404.png">

Server->Client:

For example the response of the application in the beginning of the blog post looks like this:
JSON-View-Model:
<img width="1451" alt="image" src="https://user-images.githubusercontent.com/102328295/218128019-f0f6e199-3c70-4dd2-b435-001a4e301608.png">

XML-View:
<img width="1504" alt="image" src="https://user-images.githubusercontent.com/102328295/218128056-d9f40ddd-ed4f-4215-9cb2-a5bdda99e812.png">

Client->Server:

And after the input changed the request with the updated values and event information looks like this:
<img width="1213" alt="image" src="https://user-images.githubusercontent.com/102328295/218128110-f8e549d9-e5bf-4bd8-a4d6-0463100d4f11.png">



Persistence, stateful-like feeling:

The HTTP Interface is based on REST, so there is no server session between two requests. Nevertheless the implementation holds all class attributes, because the abap2ui5 interface also implements the interface IF_SERIALIZABLE_OBJECT. With every request a UUID is created and the object is saved to the database:
<img width="1428" alt="image" src="https://user-images.githubusercontent.com/102328295/218128167-df72ffca-ff78-4586-89cf-5734a1b10a5b.png">

The next request then recreates the object. For example, this is the reason why the check_initialized attribute is only false for the initial request.