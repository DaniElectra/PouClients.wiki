## PVPHash

When validating data being transmitted, Pou vs Pou appends some text to the data and makes an MD5 of the result. The data appended varies depending if you are the host of a session or not.

The client hash is the following: `MD5("p0v" + data + "s")` and the host hash is the following: `MD5("p0v" + data + "m")`

```python
def pvp_host_hash(data: str):
    payload = "p0v" + data + "m"
    hash = hashlib.md5(payload.encode("utf-8")).hexdigest()
    return hash
```

```python
def pvp_client_hash(data: str):
    payload = "p0v" + data + "s"
    hash = hashlib.md5(payload.encode("utf-8")).hexdigest()
    return hash
```