## These are the main components

* CreateEmployeeComponent
  * Performs create employee functionality

* ListEmployeeComponent
  * To perform employee list functionality

* UpdateEmployeeComponent
  * To perform update employee functionality

* EmployeeDetailsComponent
  * To perform view employee details functionality


## Services

* EmployeeService
  * Angular Service, which holds all the REST client code.
  * We use services to keep all the logic, and we can inject services in required components.
  * We can keep all the logging logic in services and we can inject in components and we can call logging methods
  * It internally uses HTTPClient module to make a REST API call