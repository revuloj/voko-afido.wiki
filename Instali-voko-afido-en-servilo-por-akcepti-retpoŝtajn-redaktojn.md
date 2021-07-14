Tiu priskribo estas por REvo-administrantoj!

Por akcepti redaktojn per submetoj tra la datumbazo aŭ gists.github.com ne necesas aparta servilo. Tion faras Github-ago en la arĥivo revo-fonto per la Docker-procezujo voko-afido.

Tamen plu estas akceptataj redaktoj ankaŭ retpoŝte laŭ la malnova vojo funkcianta jam ekde 1999. Ĉar estas iom tikla afero trakti retpoŝtojn en efemera instanco de procezujo - aparte estas la risko ke perdiĝos retpoŝtoj okaze de neatendita eraro - estas konsilinde tion fari per konstanta servilo (virtuala maŝino sufiĉas), kiu konservas ĉion dum akcepto kaj trakto.

La malsupraj priskriboj estas por la Linuks-distribuo Ubunto 18.04, sed kun ioma adapto estus aplikeblaj ankaŭ por aliaj linuksaj aŭ uniksaj sistemoj.

Komandoj post `$` estu faritaj kiel administranto (root) aŭ per la komando `sudo`. Komandoj post `revo>` estu farataj kiel uzanto `revo`.

# Ekipi la poŝtoficeon

Ni antaŭ ĉio bezonas la eblecon akcepti poŝton (per `fetchamil`), meti ĝin en la lokan poŝtfakon kaj forsendi respondojn (per `postfix`). Instalado de poŝtoservo estas iom malsimpla afero, sed jen ni kondukas tra la unuopaj paŝoj.

1. Instali la bezonatajn programojn

```
$ apt install fetchmail postfix mailutils sasl2-bin libsasl2-2 libsasl2-modules cyrus-common
```

Mi ne certas ĉu vi vere bezonas cyrus-common, sed por esti certa mi mencias ĝin.

1. Instali atestilojn

Por identiĝi kaj ĉifri la trafikon la poŝtserviloj uzas TLS-atestilojn, kiu pruvas sian validecon per ĉeno. Eble la ĉeno funkcias senpere, sed kutime oni devas instali la atestilojn. Ni supozas, ke por akcepti kaj sendi vi uzos diversajn provizantojn. Tiam vi bezonas atestilojn de ambaŭ. Malsupre vi devos meti la ĝustajn nomojn anstataŭ la majusklaj nomoj. Eble ankaŭ la prefikso estas alia ĉe via provizanto ekz. post.example.org aŭ simile...

```
$ cd /etc/ssl/certs
$ openssl s_client -connect pop3.RICEVSERVILO.COM:465 -showcerts > RICEVSERVILO-pop3.pem
$ openssl s_client -connect smtp.SENDSERVILO.COM:465 -showcerts > SENDSERVILO-smtp.pem
$ c_rehash .
```

Ni nun devas adapti la ĉefan agordon de `postfix` por ke ĝi sciu kiel plusendi retpoŝtojn. Kiel redaktilo vi povas uzi `vim` (`vi`) aŭ `pico, `nano` - depende de viaj preferoj.

```
vim /etc/postfix/main.cf
	myhostname = MIA.SERVILO.NET
	relayhost = smtp.SENDSERVILO.COM:465

	smtp_sasl_auth_enable = yes  
	smtp_sasl_password_maps = hash:/etc/postfix/relay_user
	smtp_sasl_security_options = noanonymous
	smtp_sasl_tls_security_options = noanonymous   

	# por pordo :465
  	smtp_tls_wrappermode = yes
  	smtp_tls_security_level = encrypt

	# smtp_tls_CAfile = /etc/ssl/certs/SENDSERVILO-smtp.pem
	#smtpd_sasl_authenticated_header = yes
	#debug_peer_level = 3
	#debug_peer_list = smtp.SENDSERVILO.COM
	smtp_tls_enforce_peername = no
	#smtpd_sasl_type = dovecot
	#smtpd_sasl_path = private/auth 
	#smtpd_sasl_type = cyrus 
	#cyrus_sasl_config_path = /etc/postfix/sasl/ 
	#smtp_sasl_mechanism_filter = plain, login
	sender_canonical_maps = hash:/etc/postfix/sender_canonical
```

La linioj kun komenca # estas komentoj kaj opcioj, kiujn mi ne devis adapti, sed eble vi bezonos ilin se vi renkontas erarojn kaj devas ludi kun ili.