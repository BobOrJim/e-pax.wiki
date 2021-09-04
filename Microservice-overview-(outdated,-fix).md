## Microservices (always .NET5):

    * IDP (https://localhost:44327/)
      - IdentityServer4 3.0.2				OLD
      - IdentityServer4.AspNetIdentity 3.0.2		OLD
      - Microsoft.AspNetCore.Identity.EntityFrameworkCore 3.0.0
      - Microsoft.EntityFrameworkCore 3.0.0
      - Microsoft.EntityFrameworkCore.InMemory 3.0.0"
    * MVC (https://localhost:44345/):
      - microsoft.aspnetcore.authentication.openidconnect 5.0.9
    * API1 (https://localhost:44383/):
      - Microsoft.aspnetcore.Authentication.jwtBearer 5.0.9
    * API2 (https://localhost:44374/):
      - Microsoft.aspnetcore.Authentication.jwtBearer 5.0.9
      - IdentityModel 5.1.0 (extend httpClient)
    * API-Gateway:
    * WebShop (to be split...)
