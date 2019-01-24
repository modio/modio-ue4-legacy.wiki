We authenticate users via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth).

# Email authentication flow

Authentication occurs by asking for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

# Functions

## ModioEmailRequest

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

Request a security_code be sent to the email address of the user you wish to authenticate.

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| email | `FString` | A valid and secure email address your user has access to. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/email_request.png|alt=email_request]]

### OnModioEmailRequest callback

Callback triggered once ModioEmailRequest finishes.

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `int32` | mod.io response status. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/on_email_request.png|alt=on_email_request]]

## ModioEmailExchange

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | `FString` | Unique 5-digit code sent to the email address supplied in the previous request.. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/email_exchange.png|alt=email_exchange]]

### OnModioEmailRequest callback

Callback triggered once ModioEmailExchange finishes.

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `int32` | mod.io response status. |

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/on_email_exchange.png|alt=on_email_exchange]]

## ModioIsLoggedIn

Returns true if the user is logged in, otherwise returns false.

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/is_logged_in.png|alt=is_logged_in]]

## ModioLogout

Logs out the user from mod.io.

[[https://github.com/Turupawn/modioUE4Plugin/blob/master/docs/img/logout.png|alt=logout]]