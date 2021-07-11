# Basic functionality for the Web App & multitenancy (keep it simple, but works)
## Basic functionality
- We would like to port some of the functionality of [backpack](https://backpackforlaravel.com/docs/4.1/getting-started-basics) (its demo at https://demo.backpackforlaravel.com/) which included `basic CRUD`, `authentication management`, `CMS`, `menu`, and `news`
- Basic authentication and authorization can be found at
  - https://github.com/DmitrySikorsky/AspNetCoreCustomUserManager
  - 

## Multi-tenancy functionality
- We would like to investigate and design multiple brands for the store app. See https://github.com/spree/spree#key-features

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