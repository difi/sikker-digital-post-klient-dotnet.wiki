Generering av sertifikater og privatnøkkel for bruk i klienten kan være litt keitete fordi det er ikke alltid at Microsoft™ er så glad i de lagd av _OpenSSL_ eller lignende. Her finner du derfor litt info om hvordan de er lagd, slik at det kan gjenskapes om ønskelig:

# Verktøy
Bruk `makecert`. Fra og med Windows 8 så får du det ved å installere _Windows SDK_. 

# Fremgangsmåte
Har for det meste gjort som beskrevet [her](https://msdn.microsoft.com/en-us/library/ff699202.aspx)

# Eksempler

## Sertifikat som ikke er aktivert
Scriptet lager også en _.pfx_-container.
```shell
makecert -sv private.pvk -n "SERIALNUMBER=988015814, CN=Digipost Testintegrasjon for Digital Post Uaktivert Selvsignert Sertifikat, O=BRING AS, C=NO" yourcertfile.cer -b 01/01/2100 -e 01/01/2300 -r
PVK2PFX -pvk private.pvk -spc yourcertfile.cer -pfx yourpfxfile.pfx
```
