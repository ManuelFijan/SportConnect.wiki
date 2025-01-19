PROGI PREZENTIRANJE; 

AKTORI; 
- aktivni; korisnici (klijenti, partneri), admin 
- pasivni; baza podataka


FUNKCIJSKI ZAHTJEVI; 

* pristup informacija same aplikacije -> svi aktivni korisnici (klijenti, partneri i admini)
* stvaranje profila/prijava -> klijenti i partneri
* spremanje i označavanje objava -> klijenti i partneri
* komunikacija sa ostalim korisnicima -> klijenti i partneri
* spremanje i označavanje drugih objava -> klijenti i  partneri
* odabiranje i otkazivanje ranga za plaćanje -> klijenti i partneri (brončanog i srebrnog ranga)
* uplate -> klijenti i partneri (brončanog i srebrnog ranga)
* kreiranje i uređivanje plaćenih objava -> partneri
* kreiranje i uređivanje besplatnih objava -> partneri
* isplate -> partneri
* odabiranje besplatnog ranga -> klijenti
* adminsko brisanje sadržaja -> admin
* adminsko filtriranje rangova -> admin

NEFUNKCIJSKI ZAHTJEVI; 
* autentifikacija plaćanja
* prihvaćanje odredbi korištenja aplikacije 
* provjera licence
* dostupnost (automatski emailovi)
* sigurnost (OAuth 2.0)



Naša ideja je napraviti aplikaciju koja se zove ”SportConnect”. Već smo izgenerirali sami logo aplikacije sa sloganom SC - Nourish & Thrive. Sama aplikacija je principa društvene mreže. Aplikacija se sastoji od korisnika takozvanih klijenata i partnera. 

Aplikacija će izgledati tako da u prvoj stranici postoji dio "About" - gdje se može detaljnije vidjeti svrha aplikacije te će postojati naravno "Sign up" za nove korisnike i "Log in" za postojeće. Front end će se raditi u Reactu, backend u Springu, a dizajn u Figmi.
Kada novi korisnik ulazi u sign up dio, to jest u kreiranje svog profila može birati opciju - partner/klijent. Sama podjela će jasno biti napravljena u bazi podataka PostGreSQL.

Kada novi korisnik odluči biti partner prvo mora pristati na sva pravila aplikacije, a zatim će sami admini procjenjivati njegov rang u aplikaciji (zlato, srebro, bronca). Procjenjivat će sve što na početku partner objavljuje; slike, planove, savjete. Klijenti i drugi partneri označavaju njegove objave sa "koristan", također mogu i spremati dijelove blogova, komentirati ih što pomaže samom rangu partnera (raste)... Nakon što je novi korisnik otvorio svoj profil, dobiva notifikaciju potvrde na svoj email. Ta funkcionalnost će se napraviti preko Firebase Cloud Messaginga ili preko FreeChata. Također će se tako i obavljati komunikacija između partnera i klijenta. Također sve uspješno obavljene uplate i isplate partnera dolaze uz potvrdu na emailu.

Kada novi korisnik odluči biti klijent nakon što pristane na sva pravila aplikacije može birati rang aplikacije kojem želi prisustvovati. Pristup svim brončanim djelovima aplikacije je 15€, pristup srebrnim i brončanim blogovima je 25€, a pristup svim blogovima je 35€ (cijene su fiktivne i plaćaju se na mjesečnoj bazi). Postojat će i besplatni sadržaj od partnera koji još nisu odobreni i od partnera koji biraju da im je određeni dio sadržaja besplatan. Klijent obavlja plaćanje preko aplikacija PayPal ili Stripe. Autentifikacije za plaćanje će se ostvariti preko OAuth2.0 ili preko Firebase Authentication, a notifikacije potvrde plaćanja (i ostale nužne notifikacije) će dobivati klijent preko svog upisanog emaila, a ta se funkcionalnost naravno obavlja preko istih aplikacija kao u partnerskim korisnicima. Također je identična funkcionalnost slanja poruka i komuniciranja kao kod partnera. Osim toga klijent ima priliku otkazati plaćeni plan kada god to odluči, a 2 dana prije isteka plana i ponovnog automatskog plaćanja dobiva obavijest o navedenom. 

Sami admini kontroliraju cijelu aplikaciju koristeći sve od navedenih tehnologija za sigurno i korisno okruženje.

Sa ovom aplikacijom potičemo razmjenjivanje znanja među ljudima sličnih rangova, ali još bitnije stvaramo pristupačniju zajednicu za ljude koji žele stvoriti zdrave navike pomoću inspiracija, savjeta i umrežavanja.

![sportconnect](https://github.com/user-attachments/assets/f18d4bcd-378e-4d7c-8abb-02e7c8d7cf44)
![Diagram 1 (1)](https://github.com/user-attachments/assets/342a8445-c720-4bea-8ab9-88bd32b05b41)
