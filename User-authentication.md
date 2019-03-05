We authenticate users via a simple email verification flow - which is used to generate OAuth 2 access tokens. A user can manage the tokens they have been issued via their [OAuth 2 token page](https://mod.io/oauth).

# Email authentication flow

Authentication occurs by asking for their email and then for the 5-digit security code sent to their email. To do so, first call [emailRequest](#emailrequest) to send the email and then [emailExchange](#emailexchange) to exchange the security code for an access token that will be handled internally by the SDK so you won't need to deal with it.

![](https://static.mod.io/v1/images/home/email.png)

# Functions

## ModioEmailRequest

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

Request a security_code be sent to the email address of the user you wish to authenticate.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/email_request.png|alt=email_request]]

### Input

| Name | Type | Description |
| ---- | ---- | ----------- |
| Email | `FString` | A valid and secure email address your user has access to. |

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response | `FModioResponse` | [[FModioResponse]] object that contains the mod.io response status. |

### C++ example

```c++
// 1. Define your callback function
void UMyModioManager::OnEmailRequest (FModioResponse Response)
{
  // Your callback code goes here
}

// 2. Instantiate a FEmailRequestDelegate delegate
FEmailRequestDelegate EmailRequestDelegate;

// 3. Bind the delegate to your callback function and trigger EmailRequest
EmailRequestDelegate.EmailRequestDelegate.BindUObject( ModioManager, &UMyModioManager::OnEmailRequest );
UModioFunctionLibrary::EmailRequest("exaple@email.com", ModioManager->EmailRequestDelegate);
```

## ModioEmailExchange

API endpoint: [Authentincation](https://docs.mod.io/#authentication)

Exchanges the 5-digit code for an authentication token. The token is handled internally by the SDK.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/email_exchange.png|alt=email_exchange]]

### Input

| Name | Type | Description |
| ---- | ---- | ----------- |
| security_code | `FString` | Unique 5-digit code sent to the email address supplied in the previous request.. |

### Output

| Name | Type | Description |
| ---- | ---- | ----------- |
| Response | `FModioResponse` | [[FModioResponse]] object that contains the mod.io response status. |

### C++ example

```c++
UCLASS()
class UMyEmailExchangeCallbackProxy : public UEmailExchangeCallbackProxy
{
  GENERATED_BODY()

  void OnEmailExchangeDelegate(FModioResponse Response) override
  {
    // Your callback code goes here
  }
};

[...]

UMyEmailExchangeCallbackProxy*  MyEmailExchange;
MyEmailExchange= NewObject<UMyEmailExchangeCallbackProxy>();
MyEmailExchange->SecurityCode = "FG2T5";
MyEmailExchange->Activate();
```

## ModioIsLoggedIn

Returns true if the user is logged in, otherwise returns false.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/is_logged_in.png|alt=is_logged_in]]

## ModioLogout

Logs out the user from mod.io.

[[https://github.com/modio/UE4Plugin/blob/master/docs/img/logout.png|alt=logout]]