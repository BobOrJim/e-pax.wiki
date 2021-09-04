## Meta-purpose:
    Learn stuff n have fun :). This probably goes without saying, this wiki is not a doctoral dissertation, its me 
    learning stuff and having fun.

## Purpose:
    A) Extract login functionality to a separate program, instead of every program having their own system. I.E 
    SSO (single sign on).
    B) All other benefits related to microservice architecture.

## Links/references:
    
    The general recommendation is to avoid "home-made" solutions related to Auth. Ive tried to follow best-practice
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
    11: https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowSteps

    Regarding theory 09 is recommended, and regarding code 02.


## Overview:

    A User (human/browser) or a Client (machine) want access to a resource (usually an API). A predefined sequence of actions (aka flows/grants) are used 
    while contacting an identityProvider. Assuming the Auth process is successful the User/Client will end up with an jwt-token, and optionally an 
    Identity-token and refresh token


is En identityProvider microtjänst kontaktas. En sekvens av händelser (aka flows/grants) lämnar ut en jwt token. User/Client använder sedan token för att accessa resurser.
	
	Detta går att lösa utan identityServer4, och med endast Core Identity och JWtBearer nuget, denna lösning saknar då bla refresh-token och att ett icke rekommenderat flöde används.
	
	Två olika men integrerade system används. Dels används is4, för att tilldela program access att ansluta till andra program mha scopes. Finmaskigare access skapas sedan baserat på users/identity mha Core identity.
	
Aktörer/Mikrotjänst typer:
	IDP (identityProvider). Hanterar användare, flöden och tokens
	Resurs (vanligen api som behöver skyddas)
	Client (Program som önskar access till resurs). Kan vara backend i MVC, men en api resurs kan vara både resurs och client.
	User, ibland kallas även denna Client (Program med mäniska bakom som önskar access till resurs). Syftar på webläsare. Här lagras accesstoken i cookie. Client som saknar user lagrar inte token i cookie

Standarder:
	OAuth2.0 är ett protokoll (överenskommelse mellan två parter hur kommunikation skall gå till) för Authorization. 
	OpenID-connect utökar detta protokoll. 

Flows/Grants:
	Det finns flera olika flows, äldre flows är ej använda, hybridFlow (primärt banktjänster) är ej använt. Praxis är att använda något av nedan.
	1: GrantTypes.ClientCredentials = Client (dvs machine to machine)
	2: GrantTypes.Code = User (dvs human to machine) (OBS: Med RequirePkce = true)
	3: [kanske kommer något om token-reflesh här]
	4: 
	4: Implicit och Hybrid flow utgår, endast "Client Credentials" flow (M2M) "Authorization Code" (H2M)
	
Namn på projekt(mikrotjänster) i denna solution (alla .NET 5) och vilka Nugets respektive tjänst använder.
	IDP (https://localhost:44327/):
		IdentityServer4 3.0.2						OLD
		IdentityServer4.AspNetIdentity 3.0.2		OLD
		Microsoft.AspNetCore.Identity.EntityFrameworkCore 3.0.0
		Microsoft.EntityFrameworkCore 3.0.0
		Microsoft.EntityFrameworkCore.InMemory 3.0.0"
	MVC (https://localhost:44345/):
		microsoft.aspnetcore.authentication.openidconnect 5.0.9
	API1 (https://localhost:44383/):
		Microsoft.aspnetcore.Authentication.jwtBearer 5.0.9
	API2 (https://localhost:44374/):
		Microsoft.aspnetcore.Authentication.jwtBearer 5.0.9
		IdentityModel 5.1.0 (extend httpClient)
	API-Gateway:
	Basic-WebShop:
	Identity server 4 (is4) implementerar båda dessa protokoll. IS4 saknar dock användarhantering och till detta användas EF-Identity.
	IdentityModel (extendar httpClient)

IS4 future:
	EOL på is4 är November 2022 och ersätts då av en kommersiel version av samma team med namen Dundee, jag har inte googlat efter uppskattad kostnad. https://leastprivilege.com/2020/10/01/the-future-of-identityserver/

Flow GrantTypes.ClientCredentials:
	Detaljer här
Flow GrantTypes.Code:
	Detaljer här

Postman filer:
	Här

Standard endpoint IDP:
	Varje IDP har en enxpoint med ett .well-known/openid-configuration, detta dokkument innehålelr info som clienter behöver för att veta hur de skall arbeta ihop med IDP. https://localhost:5001/.well-known/openid-configuration

Blandat:
	Endast browser besöker is endpoint, och browser är inte safe. Därför, när en browser är inblandat används ett annat flöde, i detta fall Authorization code. När detta flöde används skickas accesstokens till client, och en kod till Browser. Browser får sedan använda kod för att hämta ut tokens från client. Detta löser ett problem men skapar ett nytt. Om någon får tag på koden som skickas till browser kan denna svarthatt använda denna kod. Lösning på detta är pkce, vilket innebär att när client hämtar ut tokes från is endpoint, apliceras en hemlighet.

	artifacts (secret code to exchange with client who use pkce) i redirect från is4, skall skikcas som post istället för i url.
	lösning. options.ResponseMode ="form_post"; i client koden. ty en body är skyddad med tls, det är nte en query string.

Upgrades:
	De Flesta nugets är latest version, så ca 2år skillnad.
	De nuggets som är gamla, är markerade som gamla ovan.
		
	.NET5
	backdoor grejen, där jag inte sparar redirect i URL

Flow/Redirects med GrantTypes.Code (aka Human to machine)
	A) User startar browser och försöker accessa en endpoint i mvc_client som är dekorerad med [Authorize] och user sakar access token.
	B) User redirectas till idp, vilket är konfat i mcv_client i startup.cs.
	C) User redirectas av idp till Login (Get) endpoint i idp (konfat i idp startup.cs) Users browser skickas en login form till sin browser.
	D) När user klickar på submit kommer user till Login (Post) endpoint i idp, Core Identity används för inloggning.
	E) Vid lyckad inloggning finns tre alternativ baserat på vilka säkerhetsoptions som är valda.
	F1) Lägst säkerhet, user tilldelast en accesstoken som en cookie.
	F2) Mellan säkerhet, user tilldelas en kod som ligger i URL. Och Accesstoken skickas över backChannel från idp till mcvClient "backend" (options.ResponseType = "code";) AKA PKCE
	F3) Högst säkerhet, user tilldelas en kod, som ligger i body. Och Accesstoken skickas över backChannel från idp till mcvClient "backend" (options.ResponseType = "code"; + options.ResponseMode = "form_post";)
	G) User redirectas till mvcClient och secret endpoint där vi startade, om F2 eller F3 ovan användes byts kod mot access token i cookie form. Accesstoken används för att komma åt resurs.
	https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowSteps


Redirects med GrantTypes.ClientCredentials (aka machine to machine)
Flow/Redirects med GrantTypes.Code (aka Human to machine) MED SPA

IdToken används internt, som bevis att vi har autentiserat oss, den avnädns inte i praktike av oss.