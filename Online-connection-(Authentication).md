Pou authenticates the client using a session cookie `unn_session`. This cookie doesn't expire on the server and the client can make any request with it until you log out.

Some endpoints are available without the need of an account. After the login or register has been done, the client can make requests to all API endpoints that weren't available before.

Since the requests are made using HTTP with no security, the account password sent by the client when registering or logging in is hashed using MD5.

## Register

The registration process goes as follows:

![Pou registration diagram](https://user-images.githubusercontent.com/112760654/235349653-fe4efec9-54b8-4860-ac58-13aaf28dc003.svg)

1. The server checks if the email address is registered.
2. If it isn't, it replies with a captcha as a base64-encoded custom PNG image.
3. If the answer provided by the client is valid, the server provides a `unn_session` session cookie and makes a random nickname. The default password is `""`, without the quote marks.
4. The client saves the current state of the game to the server.
5. The client chenges the password and nickname of the account, in that order.

## Login

The login process is the following:

![Pou login diagram](https://user-images.githubusercontent.com/112760654/235350111-14d2f2c2-e7e2-49eb-9050-9fd4a46b3120.svg)

1. The server checks if the email address is registered.
2. If it is, it sends a message to the client about it `{"registered": true}`
3. If the password provided by the client is correct, the server sends a `unn_session` cookie, some account information and the current save state stored on it.

## PouHash

Some methods use a custom MD5 function to validate the data being sent to the server. This is applied on methods like saving the current state, deleting an account, or editing the data of a game session.

This function appends some text at the start of the data: `MD5("p@v_" + data)`

```python
def pou_hash(data: str):
    payload = "p@v_" + data
    hash = hashlib.md5(payload.encode("utf-8")).hexdigest()
    return hash
```