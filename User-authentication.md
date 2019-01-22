We authenticate users via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth).

# Email authentication flow

Authentication occurs by asking for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

# Functions

## ModioEmailRequest

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

Request a security_code be sent to the email address of the user you wish to authenticate.

### Parameters

**FString email**: A valid and secure email address your user has access to.

## ModioEmailExchange

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

### Parameters

FString security_code: Unique 5-digit code sent to the email address supplied in the previous request.

# Callbacks

## OnModioEmailRequest

Callback triggered once ModioEmailRequest finishes.

### Returned parameters

## OnModioEmailExchange

Callback triggered once ModioEmailExchange finishes.

### Returned parameters