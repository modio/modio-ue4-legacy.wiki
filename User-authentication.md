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