# Tutorial

>### Tutorial: Login and out

```python
>>> import betfairlightweight
>>> trading = betfairlightweight.APIClient('username', 'password')

<APIClient [username]>

>>> trading.login()
LoginResource

>>> trading.session_token
'wefewfewfefefewfef='

>>> trading._login_time
datetime.datetime(2016, 8, 20, 10, 45, 30, 771257)
```

Once logged in, the client can be used to make requests. A keep alive request needs to be sent every 3 hours, calling the following returns True if this needs to occur or if the client is not logged in.


```python
>>> trading.session_expired

```



```python
>>> trading.logout()
LogoutResource

```

Please see /examples in the project directory for more.