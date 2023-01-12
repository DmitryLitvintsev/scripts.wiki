# How to setup CMS T1 dCache with scitokens
## ITB
### End point. 
CMS dCache disk only ITB is here:
```
https://cmsdcadiskitb01.fnal.gov:2880
```
### dCache configuration.

`gplazma.conf` should look something like:
```
auth optional x509
auth optional voms
auth sufficient scitoken
auth optional kpwd  "kpwd=/etc/dcache/dcache.kpwd"

map optional   vorolemap
map sufficient authzdb
map optional kpwd  "kpwd=/etc/dcache/dcache.kpwd"

session optional  authzdb
session optional  kpwd  "kpwd=/etc/dcache/dcache.kpwd"
```

The gPlazma stanza in layout file should look like:

```
[gPlazmaDomain]
[gPlazmaDomain/gplazma]
 gplazma.cell.max-message-threads=200
 gplazma.scitoken.issuer!cms = https://cms-auth.web.cern.ch/ / username:cmsprod gid:5063
 gplazma.scitoken.audience-targets = https://wlcg.cern.ch/jwt/v1/any https://cms-auth.web.cern.ch
 gplazma.oidc.provider!cms = https://cms-auth.web.cern.ch/

```
Mind the slash at the end of issuer name. It is needed, since:
```
{
  "wlcg.ver": "1.0",
  "sub": "d2d7afe3-3c25-4e6e-8d4c-bc85db23e93b",
  "aud": "https://wlcg.cern.ch/jwt/v1/any",
  "nbf": 1673559290,
  "scope": "storage.create:/ openid offline_access profile storage.read:/ storage.modify:/ email wlcg",
  "iss": "https://cms-auth.web.cern.ch/",
  "exp": 1673562890,
  "iat": 1673559290,
  "jti": "c387a709-f3ac-4fff-b77e-7c2f976d3968",
  "client_id": "48620efa-e001-4c1d-84fc-4640d9498a11"
}
```
(notice "iss" field value is `https://cms-auth.web.cern.ch/` with the slash `/` at the end. The "iss" value has to match what is in the layout.)
As you can see mapping is done by this statement:
```
gplazma.scitoken.issuer!cms = https://cms-auth.web.cern.ch/ / username:cmsprod gid:5063
```
the space separated second slash is "root directory". The scope path is appended to that path. 

Additionally we at cms rely on `storage-authzdb`:
```
authorize cmsprod read-write 9811 5063,9114,9247 / /dcache /dcache
```
to map cmsprod to a UID. 
```

### how to test:

Issue a token:
```
htgettoken -a dwdvault.cern.ch -i cms
```
Then use something like this:


```
[litvinse@fnisd1 scitokens]$ ./put_itb_cms.sh
Attempting to get token from https://dwdvault.cern.ch:8200 ... succeeded
Storing bearer token in /run/user/8637/bt_u8637
"storage.create:/ openid offline_access profile storage.read:/ storage.modify:/ email wlcg"
do curl
837787900 bytes uploaded

Done put/get
Done delete
do gfal
Copying file:///home/litvinse/scitokens/junk   [DONE]  after 9s                                                                                                                             
https://cmsdcadiskitb01.fnal.gov:2880//dcache/uscmsdisk/store/test/litvinse/gfal.1673562509	DELETED

```

the script is here [put_itb_cms.sh](https://github.com/DmitryLitvintsev/scripts/blob/master/bash/tokens/put_itb_cms.sh)