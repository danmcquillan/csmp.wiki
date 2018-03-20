## 

IS71055B surveillance & cyberwar

_the weaponised internet is a targeting machine_

http://registermate.doc.gold.ac.uk/

## 

...meanwhile, please install tor

https://www.torproject.org/download/download.html.en

## exercise: group brainstorm

what do we know about:

* tracking?
* surveillance?
* cyberwar?

## ms. robot

[ms robot vid] https://www.youtube.com/watch?v=En8MlBKxojw



## what do we know?

![snowden](http://news.bbcimg.co.uk/media/images/68070000/jpg/_68070698_68070697.jpg)

* https://www.eff.org/nsa-spying/nsadocs

## prism

internet firms & social media 

* https://www.aclu.org/files/natsec/nsa/20130816/PRISM%20Overview%20Powerpoint%20Slides.pdf
* Squeaky Dolphin http://www.bbc.co.uk/news/technology-25927844

## tempora

submarine cables; GCHQ

http://submarine-cable-map-2014.telegeography.com/

* https://www.aclu.org/files/natsec/nsa/20130816/UPSTREAM%20Powerpoint%20Slide.pdf
* http://www.thewire.com/national/2013/06/uk-tempora-program/66490/
* http://cryptome.org/2013-info/06/gchq-bude/gchq-bude.htm
* mastering the internet http://www.theguardian.com/uk/2013/jun/21/gchq-cables-secret-world-communications-nsa


## real time keyword targetting

* XKeyscore https://www.aclu.org/files/natsec/nsa/20130816/NSA%20XKeyscore%20Powerpoint.pdf

## muscular

the cloud

http://www.internetexchangemap.com/

* http://www.zdnet.com/meet-muscular-nsa-accused-of-tapping-links-between-yahoo-google-datacenters-7000022624/
* http://cdn-static.zdnet.com/i/r/story/70/00/022624/google-cloud-exploitation1383148810-620x466.jpg?hash=MGZ1MGLmMG&upscale=1



## ip act

what do you know about it?

How the UK passed the most invasive surveillance law in democratic history https://theconversation.com/how-the-uk-passed-the-most-invasive-surveillance-law-in-democratic-history-69247

## in a nutshell...

* everyone's browsing history
* also telecomms data
* Bulk Personal Datasets
* hacking, called "equipment interference" (possibly mass hacking)
* thematic warrants
* forcing companies to decrypt user data

http://www.theverge.com/2016/11/23/13718768/uk-surveillance-laws-explained-investigatory-powers-bill

## 

![](http://www.thecanary.co/wp-content/uploads/2016/04/cyb39m6xaaagt6s.jpg)

## Liberty video

show me yours...

https://www.youtube.com/watch?v=szN7DlmMLYg


## activists and malware

activists and journalists are prime targets

* https://globalvoices.org/2017/06/21/how-the-mexican-government-puts-citizens-under-systematic-surveillance/
* https://medium.com/@botherder/interview-with-hisham-almiraat-a-story-of-activism-surveillance-and-freedom-a179fb01b8e9

an organisation that does solid research in this area is citizenlab: https://citizenlab.ca/


## continuous 'attack'?

* http://www.sicherheitstacho.eu/?lang=en
* https://www.fireeye.com/cyber-map/threat-map.html

## stuxnet 

'zero day' film https://www.youtube.com/watch?v=C8lj45IL5J4

* https://arstechnica.com/tech-policy/2012/06/confirmed-us-israel-created-stuxnet-lost-control-of-it/
* https://www.technologyreview.com/s/507971/welcome-to-the-malware-industrial-complex/
* https://www.technologyreview.com/s/429173/stuxnet-tricks-copied-by-computer-criminals/
* http://www.langner.com/en/2013/11/20/langner%e2%80%99s-final-stuxnet-analysis-comes-with-surprises/
* https://ics-cert.us-cert.gov/advisories/ICSA-13-282-01A

## gps spoofing

* https://www.newscientist.com/article/2143499-ships-fooled-in-gps-spoofing-attack-suggest-russian-cyberweapon/

internet of things? uh oh...

## nhs malware

* https://www.theguardian.com/society/2017/may/12/hospitals-across-england-hit-by-large-scale-cyber-attack
* https://www.theatlantic.com/technology/archive/2017/05/how-soon-until-the-next-ransomware-catastrophe/527085/


## break

![](https://cdn.arstechnica.net/wp-content/uploads/2017/03/sysmonicon.jpg)

## gpg

* GnuPG is a complete and free implementation of the OpenPGP https://gnupg.org/, https://www.gnupg.org/download/
* windows version https://www.gpg4win.org/
* thunderbird https://support.mozilla.org/en-US/kb/digitally-signing-and-encrypting-messages
* How To Use GPG on the Command Line http://blog.ghostinthemachines.com/2015/03/01/how-to-use-gpg-command-line/

## demo

gpg --encrypt -a --recipient d.mcquillan@gold.ac.uk dummy_email_text.txt

gpg --decrypt dummy_email_text.txt.gpg


## mailvelope

https://www.mailvelope.com/en/help

* install chrome extension or firefox add-on
* exercise: exchanging encrypted emails with a partner

## generate keys

_note that if you have an existing pgp key you can import that instead of generating one_

* click on mailvelope (padlock) icon
* go to options > generate key: fill in the form
* untick 'upload key to mailvelope servers' if you don't want this to be your actual pgp key

## share your public key with your partner

* in mailvelope's 'key management' tab, click on the key you just generated
* export 
* copy all of the contents of the box in to an email
* paste that in an email to your partner

## import your partner's public key

* open the email from your partner: it should show a key icon
* click on the key to import

## send an encrypted message

* compose a new message to your partner
* click on the 'notepad' icon that appears to enter mailvelope 
* compose a message
* click on encrypt
* send the message

note that in firefox the mailvelope window may appear to be blank; this will be corrected by righ-clicking or reisizing it (this is a temporary bug in forefox https://github.com/mailvelope/mailvelope/issues/558)

## read an encrypted message

* open the encrypted message from your partner
* an envelope with a padlock should appear over the message
* click on that icon
* enter your key password
* voila - the unencrypted message appears!

## signal etc

* luckily we mostly don't need to do public key encryption 'by hand'
* it already protects online privacy & security via https
* and we now have messaging apps with end-to-end encryption such as whatsapp 
* or better still, signal
* https://medium.freecodecamp.com/why-i-asked-my-friends-to-stop-using-whatsapp-and-telegram-e93346b3c1f0
* https://medium.com/@mshelton/signal-for-beginners-c6b44f76a1f0#.m9cyvldoz



## tor

"tor stinks!"

https://www.torproject.org/about/overview.html.en

https://www.youtube.com/watch?v=LAcGiLL4OZU

BUT... both college nd JANET restrict Tor. what about academic freedom?!

##  

* download and install tor https://www.torproject.org/download/download.html.en
* as tor start, choose 'open settings > configure'
* answer 'yes' to 'does your isp block or censor?'
* on the next page choose 'obfs4'

##  

* go to http://www.whatsmyip.org/more-info-about-you/ and check your location
* from the onion icon (top left) check 'Tor circuit for this site' 
* choose 'new Tor Circuit for this Site'
* reload the whatsmyip page
* check your new location and your new tor circuit

## onion: tor hidden services

* https://www.torproject.org/docs/hidden-services.html.en
* nothing is perfect! https://arstechnica.com/security/2015/07/new-attack-on-tor-can-deanonymize-hidden-services-with-surprising-accuracy/
* publicly funded research behind the paywall http://blogs.lse.ac.uk/impactofsocialsciences/2016/09/26/the-current-system-of-knowledge-dissemination-isnt-working-and-sci-hub-is-merely-a-symptom-of-the-problem/ 
* tor blocking in turkey https://turkeyblocks.org/2016/12/18/tor-blocked-in-turkey-vpn-ban/

## threat modelling

common sense questions.

* https://www.slideshare.net/evacide/threat-modeling-nihilists-v-vegans
* https://onlinejournalismblog.com/2014/07/17/three-examples-of-different-threat-models/
* https://onlinejournalismblog.com/2014/07/16/why-every-journalist-should-have-a-threat-model-with-cats/
* https://privacyforjournalists.org.au/threat-modeling-for-journalists

no security is perfect...

## handbooks & further reading


* The Twitter Activist Security Guidelines for safer resistance https://medium.com/@thegrugq/twitter-activist-security-7c806bae9cb0
* Surveillance Self-Defense Checklist https://medium.com/the-intercept/surveillance-self-defense-for-journalists-ce627e332db6
* Don’t panic! Download “A First Look at Digital Security” https://www.accessnow.org/a-first-look-at-digital-security/
* The Twitter Activist Security Guidelines for safer resistance https://medium.com/@thegrugq/twitter-activist-security-7c806bae9cb0

## 

* teen VOGUE(!) How to Keep Messages Secure http://www.teenvogue.com/story/how-to-keep-messages-secure
* journalist security guide - from the committee to protect journalists
http://cpj.org/reports/2012/04/information-security.php
* Information Security for Journalists - handbook from The Centre for Investigative Journalism
http://www.tcij.org/resources/handbooks/infosec

## 

* SaferJourno - open source guide from Internews
http://saferjourno.internews.org/
* Digital First Aid Kit  https://www.digitaldefenders.org/digitalfirstaid/  EFF, Global Voices, Hivos & the Digital Defenders Partnership, Front Line Defenders, Internews, Freedom House, Access etc
* Umbrella 'The all-in-one app for learning about, mitigating and staying up-to-date with the latest digital and physical security risks' https://play.google.com/store/apps/details?id=org.secfirst.umbrella



## virtual machines

more advanced security -> virtual machines

* virtual machines https://theintercept.com/2015/09/16/getting-hacked-doesnt-bad/
* TAILS https://tails.boum.org/
* Qubes https://www.qubes-os.org/

## 

* i will post full submission instructions by the end of the week.
* this will include a fallback topic for those who are really lost ;)
* please submit a pdf 

## 

That really _is_ all folks. 

Please fill out the module evaluation before leaving:

https://www.doc.gold.ac.uk/dept/ModuleEvaluation

