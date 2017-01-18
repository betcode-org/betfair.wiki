# Exceptions

>### betfairlightweight.exceptions.BetfairError

Base error for all exceptions.

>### betfairlightweight.exceptions.PasswordError

Raised if password not provided and cannot be found in bashprofile.

>### betfairlightweight.exceptions.AppKeyError

Raised when app key not found in environment variables or not provided in APIClient.

>### betfairlightweight.exceptions.CertsError

Raised when certs folder not found in /certs/ or directory provided to APIClient.

>### betfairlightweight.exceptions.StatusCodeError

Raised when status code returned is not 200.

>### betfairlightweight.exceptions.LoginError

Raised when loginStatus is not 'SUCCESS' in json response from APIClient.login()

>### betfairlightweight.exceptions.KeepAliveError

Raised when status is not 'SUCCESS' from APIClient.keep_alive()

>### betfairlightweight.exceptions.APIError

Raised when error present in response.

>### betfairlightweight.exceptions.LogoutError

Raised when status is not 'SUCCESS' from APIClient.logout()

>### betfairlightweight.exceptions.SocketError

Raised when there is an error with the socket used in APIClient.streaming.

>### betfairlightweight.exceptions.RaceCardError

Raised when there is an error with a race card request.