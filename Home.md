# Description of the tool

ChustaSoft.Authorization is a tool based on Microsoft ASPNETCore Identity thought to have an easy and clear implementation and configuration of the tool inside a project with JWT authentication, and splitted into several packages in order to have the most decoupled and flexible possible tool.

ChustaSoft.Authorization is also prepared to manage extended contexts, so if the target project requieres additional properties or relations it will also be able to handle it, otherwise, you also have the possibility of just use the default implementation inside.

From version 2.0, the tool is now compatible with .NET Core 3.1, and is divided in two different packages:
* **[NuGet]** _ChustaSoft.Tools.Authorization_: Main package, it contains the services, models and database context using Microsoft AspNet Identity features, isolating and extending in different services.
* **[NuGet]** _ChustaSoft.Tools.Authorization.AspNet_: Package for adding controllers to the target project exposing main functionalities like Login or Register in a REST Controller.

From version 3.0, the tool grown up, having a decoupled SqlServer package, an Abstractions package, and a frontend JavaScript connector
* **[NuGet]** _ChustaSoft.Tools.Authorization.Abstractions_: Core abstractions package non dependant on infrastructure
* **[NuGet]** _ChustaSoft.Tools.Authorization.SqlServer_: Package containing EFCore with Identity implementation for SqlServer, and the cofiguration Extension Methods
* **[npm]** _@chustasoft/cs-authorization-connector_: npm package for frontend packages, developed in TypeScript, providing the required services for consuming the API



## Understanding the tool
There are two different ways to use it, the default one, and the custom:

### Default implementation
If the project doesn't requiere any additional functionality or information stored in the context provided by the Authorization tool, it is possible to use the default implementation provided internally by the tool. As a level services, the tool can provide of the different services. All this functionalities are using internal base User and Role:


- **[ISessionService](https://github.com/ChustaSoft/Authorization/blob/master/NuGet/ChustaSoft.Tools.Authorization/Contracts/ISessionService.cs)**
  - _Task<Session> AuthenticateAsync(Credentials credentials)_
  - _Task<Session> RegisterAsync(Credentials credentials)_
- **[IProviderService](https://github.com/ChustaSoft/Authorization/blob/master/NuGet/ChustaSoft.Tools.Authorization/Contracts/IProviderService.cs)**
  - _AuthenticationProperties GetExternalProperties(string provider, string loginCallbackUrl)_

- **[IUserService](https://github.com/ChustaSoft/Authorization/blob/master/NuGet/ChustaSoft.Tools.Authorization.Abstractions/Contracts/IUserService.cs)**
  - _Task<User> GetAsync(Guid userId)_
  - _Task<User> GetAsync(string username, string password)_
  - _Task<User> SignByUsername(string username, string password)_
  - _Task<User> SignByEmail(string email, string password)_
  - _Task<User> SignByPhone(string phone, string password)_
  - _Task<User> ConfirmEmail(string email, string token)_
  - _Task<User> ConfirmPhone(string phone, string token)_
  - _Task<bool> CreateAsync(User user, string password)_
  - _Task<bool> UpdateAsync(TUser user)_
  - _Task<bool> ExistAsync(string userEmail)_
- **[IRoleService](https://github.com/ChustaSoft/Authorization/blob/master/NuGet/ChustaSoft.Tools.Authorization.Abstractions/Contracts/IRoleService.cs)**
  - _Task<Role> Get(Guid roleId)_
  - _Task<bool> ExistAsync(string roleName)_
  - _Task<bool> SaveAsync(string roleName)_

### Custom extended implementation

Just Take into account that, User and Role, are the parent one types for the project, default services are managing directly this one, but, for custom implementations defining custom User or Role is managed here returning and receiving the custom ones instead of the parent User/Role objects.
* **IUserService<TUser> where TUser : User**
* **IRoleService<TRole> where TRole : Role**