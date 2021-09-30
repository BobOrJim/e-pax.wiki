## Meta-purpose:
    Learn stuff n have fun :) i.e. this wiki is not a doctoral dissertation :)

## Purpose:
    A) Extract login functionality to a separate program, instead of every program having their own system. I.E 
    SSO (single sign on).
    B) All other benefits related to microservice architecture.

## Links/references:
    
    The general recommendation is to avoid "home-made" solutions related to Auth. I've tried to follow best-practice
    using the sources below

    Raw Coding:
    01: https://www.youtube.com/watch?v=Fhfvbl_KbWo&list=PLOeFnOV9YBa7dnrjpOG6lMpcyd7Wn7E8V
    02: https://github.com/T0shik/aspnetcore3-authentication

    is4 team:
    03: https://www.youtube.com/watch?v=HJQ2-sJURvA&list=PLz9t0GSOz9eCS7Bd3ChKavbQgOyKVjleD
    04a: https://github.com/kevinrjones/SettingUpIdentityServer
    04b: https://github.com/IdentityServer/IdentityServer4.Templates

    PluralSight:
    05: https://www.pluralsight.com/courses/securing-microservices-asp-dot-net-core
    06: https://github.com/KevinDockx/SecuringMicroservicesAspNetCore

    Pluralsight:
    07: https://www.pluralsight.com/courses/securing-aspnet-core-3-oauth2-openid-connect
    08: https://github.com/KevinDockx/SecuringAspNetCore3WithOAuth2AndOIDC

    PluralSight:
    09: https://www.pluralsight.com/courses/authentication-authorization-aspnet-core
    10: https://github.com/RolandGuijt/ConfArch.Web	

    Official docs:
    11: https://docs.identityserver.io/en/latest/index.html
    12: https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowSteps

    Regarding theory 09 is recommended, and regarding code 02.


## Overview:

    A User (human/browser) or a Client (machine) want access to a resource (usually an API). A predefined sequence of
    actions (aka flows/grants) are used while contacting an identityProvider. Assuming the Auth process is successful 
    the User/Client will end up with an jwt-token, and optionally an Identity-token and refresh token.

    To distribute jwt-tokens can be accomplished without an identityProvider (with OAuth2.0 and OpenID Connect), 
    however this will result in a weak flow/grant, and no refresh token functionality.
	
## Primary nuggets:

    * identityServer4: Manages Clients, flows and tokens
    * Core Identity: Manage users, and user claims
	
## Actors/Entities:
    * IDP (identityProvider). Manages Clients, flows, tokens, users and user claims.
    * Resource (usually an api)
    * Client (Program requesting access to a resource), can be backend in MVC, and an api can be both client and resource
    * User (Human/browser requesting access to a resource), token is stored as a cookie.

## Standards:
    * OAuth2.0 is a protocol (agreement between two entities on how to communicate) for Auth.
    * OpenID-connect extends this protocol.

## Flows/Grants:
    * Client Credentials flow (GrantTypes.ClientCredentials) (machine to machine)
    * Code flow (GrantTypes.Code) (human to machine) (**RequirePkce = true**)
    * Implicit flow (not recommended anymore, not safe enough)
    * Hybrid flow (generally not recommended, to complicated and "only" used in banking) 

## Future of is4:
    EOL is November 2022, is4 will be replaced with a commercial version called Dundee. 
    https://leastprivilege.com/2020/10/01/the-future-of-identityserver/

## Postman files:
    ToDo

## Mixed info:
    * In Core-Identity i can choose Claims and/or Roles, because is4+secretEndpoints can work with both Claims AND
    Roles. Due to personal preference i choose to use only Roles from now on.
    * Every IDP has a standardized endpoint with a .well-known/openid-configuration document. This endpoint have 
    information for each client on how to work with the IDP. https://localhost:5001/.well-known/openid-configuration
    * PKCE, additional secret used between the Client and the IPD, when the tokens are sent in the back-channel.
    * The secret code, sent from the IDP to the browser, should be sent in the body and the the URL
      (browseroptions.ResponseMode ="form_post")
    * If the browser due to some settings dont remove old session cookies, its possible to get a 404 UnAuth when 
      trying to access a protected resource, instead of being rerouted to the loginpage.
    * All time is utc, trying to compensate will probably cause more problems then it solves.

## Code flow (GrantTypes.Code, aka Human to machine)
    * https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowSteps
    * Variant 1: The IDP send the User/Browser a cookie with a token in it. (least safe)
    * Variant 2: The IDP send the User/Browser a code in the url, to use against the client.
    * Variant 3: The IDP send the User/Browser a code in the Body, to use against the client. (most safe)


	

