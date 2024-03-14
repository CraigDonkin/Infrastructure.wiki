```
git config --global credential.helper '!aws codecommit credential-helper $@'
git  config --global credential.UseHttpPath true
```
```
git clone https://git-codecommit.BLAH.amazonaws.com/BLAH/BLAH/
```