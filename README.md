# Code
```python
import base64
import requests
r=requests.get("https://pyquick.github.io/ProfileHCY/data.txt",verify=False)
data=r.text
decode=base64.b85decode(data)
with open("picture.jpg","wb") as w:
    w.write(decode)
```
Copy it, install python and requests, run, and you will get a jpg file.
