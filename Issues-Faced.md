## Problems Faced and how they were fixed

- [x] The employees List did not even show up.
* Fixed it by making sure all the variable names for an Employee object matched in both Angular and Spring boot.


- [x] The table did not reload every time I switched components. 
* asked ChatGPT and it told me to configure CORS(Cross-Origin Resource Sharing) which happens when front end makes a request to back end, and the back end was not configured to accept the request from the front end.
* asked me to create a publoc class called WebConfig that implemented WebMvcConfigurer.
* and to add this line @CrossOrigin(origins = "http://localhost:4200") above the controller class head.


- [ ] Inquire about where the registration details go? (whether the create employee page or a separate page)

- [ ] Making it such a way that users can access the different routes using the URL and can only access it after logging in.

- [ ] Every time I refresh after logging in, the table becomes empty.


