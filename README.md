# 这里有毕业照(ZTZX,2023-2026,910)和海创ZTZX的录取信息,apart.md记录了海创分班考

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
IyDpgJrov4fliIbphY3nlJ86Ci0gQ2xhc3MgMTAsIEdyYWRlIDkgOiDog6HoibrnkLMKLSBDbGFzcyA5LCBHcmFkZSA5IDog5pyx5rabCi0gQ2xhc3MgOSwgR3JhZGUgOSA6IOmZiOivrei9qQoKIyDpgJrov4fpm4bkuK3nu5/kuIDmi5vnlJ86Ci0gY2xhc3MgMTAsIEdyYWRlIDkgOiDmnY7pm6jms70KCuWFt+S9k+acieW+hei/m+S4gOatpeivoumXruWSjOWunuWcsOiAg+WvnwoKIyDoh6rkuLvmi5vnlJ86Ci0gQ2xhc3MgMTAsIEdyYWRlIDkgOiDmnpfoh7Tov5wKLSBDbGFzcyAxMCwgR3JhZGUgOSA6IOmZhuS9s+eQmwotIENsYXNzIDEwLCBHcmFkZSA5IDog56u654Oo56OKCi0gQ2xhc3MgMTAsIEdyYWRlIDkgOiDmnajmlpDlsJQKCuS4ujIwMjblsYoK6Z2eWlRaWOS6uuWRmOWPr+S7peS4jeeciyAo5aaC5p6c5YG254S25ZyoR2l0SHVi5LiK55yL5YiwLOivt+WLv+WPkeWIsOe9keS4iiEhISEh5aaC5p6c5omn5oSP6KaB5Y+R55qE5oiR5LiN566hKQ==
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
