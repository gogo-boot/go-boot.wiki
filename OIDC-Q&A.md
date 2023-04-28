## OIDC Implementation Best Practice
https://auth0.com/docs/quickstart/webapp/golang/interactive

https://github.com/auth0-samples/auth0-golang-web-app/tree/master/01-Login

## Token Best Practices
https://auth0.com/docs/secure/tokens/token-best-practices


## Why is my access token not a JWT? (Opaque Token)
https://community.auth0.com/t/why-is-my-access-token-not-a-jwt-opaque-token/31028

## Q : shall i store oidc access token in application server? or what is the best practice?

### A:
Storing an OIDC access token in an application server is generally not recommended as it can pose a security risk. If an attacker gains access to the server, they could potentially obtain the access token and use it to access protected resources.

The best practice for storing an OIDC access token depends on the specific requirements of your application. Generally, it is recommended to store the access token securely on the client-side, such as in a browser's session storage or a mobile app's keychain. This way, the access token is only accessible to the user who obtained it, and not to anyone who gains access to the server.

If you need to store the access token on the server-side for specific reasons, such as to enable server-side API calls or to implement token refresh, then it is recommended to store the access token encrypted in a secure storage location. It is also recommended to implement additional security measures such as limiting access to the storage location and using strong encryption algorithms.

Ultimately, it is important to carefully consider the security implications of storing an OIDC access token and choose a storage solution that is appropriate for your specific use case.



## Q : shall i validate oidc access token in my application server?

### A:
Yes, it is recommended to validate the OIDC access token in your application server to ensure that it is a valid token issued by a trusted authorization server and that it has not been tampered with.

Validating the access token typically involves verifying the signature of the token using the public key of the authorization server, checking the issuer, audience, expiration time, and other claims in the token, and ensuring that the token was issued for the intended client and scope.

By validating the access token, you can ensure that the user who obtained the token has been authenticated by a trusted identity provider and that they have the necessary permissions to access the requested resource. This can help prevent unauthorized access to sensitive resources and protect your application from security threats.

There are various libraries and tools available for validating OIDC access tokens, such as the OpenID Connect certified libraries and tools provided by the OpenID Foundation. It is important to use a trusted library or tool for token validation and to keep the library/tool up-to-date with the latest security patches.



## Q : but, my access token is not jwt. how can i validate it?

### A:
If your OIDC access token is not a JWT, the validation process will be different from the typical JWT validation. The validation process will depend on the format and structure of the access token that you are using.

Some OIDC providers issue access tokens in non-JWT formats such as opaque tokens, which are typically random strings that are used to identify the authenticated user's session on the authorization server. In this case, the validation process will involve making a request to the authorization server's introspection endpoint to validate the access token. The introspection endpoint allows the application server to query the authorization server to check the validity of the access token.

To validate the access token, your application server will need to send a request to the introspection endpoint with the access token as a parameter. The introspection endpoint will then return a response that includes information about the access token, such as the status of the token and any associated metadata.

It's important to note that the specific details of the validation process will depend on the OIDC provider that you are using and the format of the access token. You should consult the documentation provided by your OIDC provider for details on how to validate access tokens that are not in JWT format.




## Q : shall i store id token?

### A:
Yes, it is recommended to store the ID token in your application server or client-side storage, such as a browser's session storage or a mobile app's keychain, depending on your application's requirements.

The ID token is a JSON Web Token (JWT) that contains information about the authenticated user, such as their user ID, name, and email address, as well as information about the authorization context, such as the authentication method used and the scope of access granted. By storing the ID token, you can avoid having to request the user's information from the authorization server every time you need to access it.

However, it is important to consider the security implications of storing the ID token, especially if it contains sensitive information about the user. You should store the ID token securely using appropriate encryption algorithms and access control measures, such as limiting access to the storage location.

It's also important to note that the ID token has a limited lifetime and should not be used to make authorization decisions beyond its expiration time. You should ensure that your application requests a new ID token when the previous token has expired or is about to expire.

In summary, storing the ID token can help improve the performance and user experience of your application, but it's important to do so securely and to refresh the token as necessary.



## Q : if the access token expired, what can i do next?

### A:
If the OIDC access token has expired, you can obtain a new access token by using the refresh token that was issued along with the original access token.

When you originally obtained the access token, you should have received a refresh token from the authorization server. The refresh token can be used to obtain a new access token without requiring the user to re-authenticate.

To obtain a new access token using the refresh token, you will need to make a request to the token endpoint of the authorization server, passing in the refresh token as a parameter. The authorization server will then return a new access token, along with a new refresh token if one was issued.

It's important to note that refresh tokens also have a limited lifetime and should be used within a certain time period before they expire. The expiration time of refresh tokens is typically longer than that of access tokens, but it's still important to monitor and refresh them as necessary.

In summary, when the OIDC access token has expired, you can obtain a new access token by using the refresh token that was issued along with the original access token. This allows the user to continue accessing protected resources without having to re-authenticate.



## Q : my application server has it's own resource. if a user has access token, shall i let them access my own resource?

### A:
Whether or not to allow a user with an OIDC access token to access your application server's resources depends on the authorization requirements and access control policies of your application.

When a user obtains an OIDC access token, it means that they have been authenticated by a trusted identity provider and have been granted access to a specific set of resources based on the scope of the token. However, this does not necessarily mean that the user should be granted access to your application server's resources.

Your application server should have its own access control policies and authorization mechanisms to determine which resources a user can access based on factors such as their role, permissions, and context. You should use the claims in the OIDC access token, such as the user ID or group membership, to make authorization decisions and to ensure that the user is authorized to access the requested resource.

It's also important to validate the OIDC access token and ensure that it is a valid token issued by a trusted identity provider. This can help prevent unauthorized access to your application server's resources.

In summary, while an OIDC access token can be used to authenticate and authorize a user, it's up to your application server to determine which resources a user can access based on your own access control policies and authorization mechanisms. You should use the claims in the OIDC access token to make authorization decisions and validate the token to ensure that it's valid and issued by a trusted identity provider.



## Q : can you tell me further about the  claims in the OIDC access token?

### A:
Yes, I'd be happy to explain further about the claims in an OIDC access token.

An OIDC access token is a JSON Web Token (JWT) that contains a set of claims, which are statements about the authenticated user and the authorization context. The claims in the access token can be used by your application server to make authorization decisions, personalize the user experience, and provide additional security features.

Here are some of the common claims that you might find in an OIDC access token:

"iss" (Issuer): This claim identifies the issuer of the access token, which is the authorization server that issued the token.

"sub" (Subject): This claim identifies the subject of the access token, which is typically the unique identifier for the authenticated user.

"aud" (Audience): This claim identifies the intended audience of the access token, which is typically the identifier for your application server or API.

"exp" (Expiration Time): This claim specifies the expiration time of the access token, after which the token should not be considered valid.

"iat" (Issued At): This claim specifies the time at which the access token was issued.

"scope": This claim specifies the scope of the access token, which is a set of permissions or entitlements that have been granted to the authenticated user.

"acr" (Authentication Context Class Reference): This claim specifies the level of authentication assurance that was used to authenticate the user, which can be used to make authorization decisions.

"nonce": This claim is typically used in authorization flows that involve the use of a nonce to prevent replay attacks.

"jti" (JWT ID): This claim provides a unique identifier for the access token, which can be used for audit or revocation purposes.

It's important to note that the claims in an OIDC access token can vary depending on the authorization server and the specific OIDC implementation that you are using. You should consult the documentation provided by your OIDC provider for details on the specific claims included in the access token.



## Q : i like to know more about nonce? what is it?

### A:
A nonce (number used once) is a cryptographic technique used to prevent replay attacks in authentication and authorization protocols, including OpenID Connect (OIDC).

In the context of OIDC, a nonce is a random value that is generated by the client and included in the authorization request to the authorization server. The nonce is then returned by the authorization server as a claim in the ID token and can be used by the client to verify the authenticity and integrity of the ID token.

The purpose of the nonce is to ensure that an attacker cannot intercept an authorization request and replay it at a later time with a different response. If a replay attack were successful, the attacker could potentially obtain an ID token that would grant access to protected resources.

By including a nonce in the authorization request, the client can ensure that the ID token returned by the authorization server was issued in response to the original authorization request and has not been tampered with. The client can then verify the nonce in the ID token and reject the token if it does not match the original nonce value.

It's important to note that the nonce value should be unique for each authorization request to prevent reuse of the nonce value across different requests. This can help to prevent attacks that attempt to replay an authorization request using a previously used nonce value.

In summary, a nonce is a random value used in OIDC to prevent replay attacks and ensure the authenticity and integrity of the ID token. The client includes the nonce in the authorization request, and the authorization server returns the nonce as a claim in the ID token. The client can then verify the nonce to ensure that the ID token was issued in response to the original authorization request and has not been tampered with.




## Q : is there certified go library from OpenID Foundation

### A:
Yes, there is a certified Go library for OpenID Connect provided by the OpenID Foundation. The library is called "Certified OpenID Connect (OIDC) Basic Client Implementations" and it includes a Go implementation that has been certified by the OpenID Foundation.

The Certified OpenID Connect Basic Client Implementations library is designed to provide developers with a set of libraries and tools that can be used to implement OpenID Connect clients that conform to the basic client profile of the OpenID Connect specification.

The Go implementation of the library provides a set of functions and utilities that can be used to perform common tasks such as authentication, authorization, and token management. The library also includes support for commonly used OIDC flows such as the authorization code flow and the implicit flow.

You can find more information about the Certified OpenID Connect Basic Client Implementations library, including the Go implementation, on the OpenID Foundation's website at https://openid.net/developers/certified/.
