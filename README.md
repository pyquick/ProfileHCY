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
<br/>
<br/>
Under text is encoded by base64:
```
IyDpgJrov4fliIbphY3nlJ86Ci0gQ2xhc3MgMTAsIEdyYWRlIDkgOiDog6HoibrnkLMKLSBDbGFzcyA5LCBHcmFkZSA5IDog5pyx5rabCi0gQ2xhc3MgOSwgR3JhZGUgOSA6IOmZiOivrei9qQrlhbblroPmnKrnn6UKCiMg6Ieq5Li75oub55SfOgotIENsYXNzIDEwLCBHcmFkZSA5IDog5p6X6Ie06L+cCi0gQ2xhc3MgMTAsIEdyYWRlIDkgOiDpmYbkvbPnkJsKLSBDbGFzcyAxMCwgR3JhZGUgOSA6IOeruueDqOejigotIENsYXNzIDEwLCBHcmFkZSA5IDog5p2o5paQ5bCUCgrkuLoyMDI25bGKCumdnlpUWljkurrlkZjlj6/ku6XkuI3nnIsgKOWmguaenOWBtueEtuWcqEdpdEh1YuS4iueci+WIsCzor7fli7/lj5HliLDnvZHkuIohISEhISk=
```
Copy the text, and save it as b.txt
python:
```python
import base64
with open("b.txt","r",encoding="utf-8") as f:
    data=f.read()
    data=data.encode()
decode=base64.b64decode(data).decode()
print(decode)
```
and run again.
