Generering av sertifikater for bruk i klienten kan være litt keitete fordi det er ikke alltid at Microsoft™ er så glad i de lagd av _OpenSSL_ eller lignende. Her finner du derfor litt info om hvordan de er lagd, slik at det kan gjenskapes om ønskelig:

# Verktøy
Bruk `makecert`. Fra og med Windows 8 så får du det ved å installere _Windows SDK_. 

# Fremgangsmåte
Har for det meste gjort som beskrevet [her](https://msdn.microsoft.com/en-us/library/ff699202.aspx).

# Eksempler
Eksemplene lager bare sertifikater, men hvis man også ønsker privatnøkkel og så lage en _pfx_-container så kan man legge til argumentet `-sv private.pvk` og så lage container med
```shell
PVK2PFX -pvk private.pvk -spc yourcertfile.cer -pfx yourpfxfile.pfx
```
## Sertifikat som ikke er aktivert
```shell
makecert -n "SERIALNUMBER=988015814, CN=Digipost Testintegrasjon for Digital Post Uaktivert Selvsignert Sertifikat, O=BRING AS, C=NO" yourcertfile.cer -b 01/01/2100 -e 01/01/2300 -r
```

## Sertifikat som er utgått
```shell
makecert -n "SERIALNUMBER=988015814, CN=Digipost Testintegrasjon for Digital Post Utgått Selvsignert Sertifikat, O=BRING AS, C=NO" yourcertfile.cer -b 01/01/2014 -e 01/01/2016 -r
```