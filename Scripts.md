## sendRandomCleanFile.sh
Sends a new random generated clean sample file to your mailserver in order to test your setup of postfix,amavis, and peekaboo
<br>
Supported file types are: pdf and docx
<br>
Debian: ```apt install swaks pandoc textlive```
<br>
Before you start, you need to set the variable ```RECIPIENT```

```bash
user@myhost ~ # ./sendRandomCleanFile.sh "pdf"
```

