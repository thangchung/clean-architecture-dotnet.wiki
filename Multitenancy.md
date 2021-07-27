# Basic functionality for the Web App & multitenancy (keep it simple, but works)
## Basic functionality
- We would like to port some of the functionality of [backpack](https://backpackforlaravel.com/docs/4.1/getting-started-basics) (its demo at https://demo.backpackforlaravel.com/) which included `basic CRUD`, `authentication management`, `CMS`, `menu`, and `news`
- Basic authentication and authorization can be found at
  - https://github.com/DmitrySikorsky/AspNetCoreCustomUserManager
  - .NET
    - https://github.com/JonPSmith/PermissionAccessControl2
    - https://github.com/iammukeshm/JWTAuthentication.WebApi
      - https://codewithmukesh.com/blog/permission-based-authorization-in-aspnet-core/
      - https://codewithmukesh.com/blog/aspnet-core-api-with-jwt-authentication/
  - Django
    - https://github.com/djangoadvent/djangoadvent-articles/blob/master/1.2/06_object-permissions.rst
  - Laravel
    - https://github.com/LaravelDaily/laravel-roles-permissions-manager
    - https://github.com/Laravel-Backpack/PermissionManager
    - https://github.com/spatie/laravel-permission
    - https://github.com/Zizaco/entrust
  - Go
    - https://github.com/xyproto/permissions2
  - Nodejs
    - https://github.com/sighupio/permission-manager
  - Some of the differences between ACL (access control list) and ACE (access control expression)
    - https://michaelcgood.com/expression-based-access-control/
    - https://docs.microsoft.com/en-us/archive/msdn-magazine/2017/october/cutting-edge-policy-based-authorization-in-asp-net-core

## Multi-tenancy functionality
- We would like to investigate and design multiple brands for the store app. See https://github.com/spree/spree#key-features
- Some of the articles about design this kind of app
  - https://docs.microsoft.com/en-gb/azure/architecture/multitenant-identity/
    - https://github.com/mspnp/multitenant-saas-guidance
  - https://stackify.com/writing-multitenant-asp-net-core-applications
  - 

## Modularity
- See how can they build the module system: https://github.com/mirumee/saleor/tree/master/saleor, and see the dashboard, look interesting as well https://demo.saleor.io/dashboard/

# Multitenancy Container 
- https://github.com/Finbuckle/Finbuckle.MultiTenant/blob/develop/docs/Authentication.md
- https://github.com/autofac/Autofac.AspNetCore.Multitenant
- https://github.com/wizsolucoes/Wiz.Multitenant.Core
- https://github.com/dementcore/MultiTenantKit/blob/abb727c595/Core/MultiTenantKit/Core/Enumerations/Enumerations.cs
- https://github.com/davidikin45/Autofac.AspNetCore.Extensions <= good one

# SaaS features
- https://devdojo.com/wave

# Container
- https://stackoverflow.com/questions/61344278/best-strategy-for-creating-a-child-container-or-isolated-scope-with-microsoft

# Simple identity server
- https://github.com/dotnet/aspnetcore/blob/main/src/Identity/ApiAuthorization.IdentityServer/samples/ApiAuthSample/appsettings.Development.json
- https://github.com/dotnet/aspnetcore/blob/v5.0.1/src/Identity/ApiAuthorization.IdentityServer/samples/ApiAuthSample/Controllers/

# Infrastructure
- https://www.slideshare.net/MIchsanRahardianto/full-isolation-in-multitenant-saas-with-kubernetes-and-istio <= isolation on infrastructure with istio and gateway