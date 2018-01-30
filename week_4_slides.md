## week 4: geolocation & open source intelligence

optional (but useful!): install google earth

http://www.google.co.uk/intl/en/earth/download/ge/agree.html

## 

* we'll look at the use of geolocation for investigative projects, rather than simply for verification
* this is an important part of what has become known as 'open source investigation' or open source intelligence (OSINT)
* although OSINT is also use to refer to state practices, we are looking at OSINT that is horizontal, networked and bottom-up



##  Arm Chair Analytics: The Story of "Brown Moses" 

https://www.youtube.com/watch?v=qbWhcWizSFY#t=479

revealing an arms smuggling network by watching hours of youtube...

## bellingcat

https://www.bellingcat.com/

Higgins explained that he had found a lot of speakers at journalism conferences would cover new online tools, such as getting the most from social media, confirming the geolocation of a photo, or using publicly available databases, but would rarely actually implement them. “It just seems these aren't being brought together to create great work,” he said.

## 

"I often get asked by people if they can volunteer or intern at Bellingcat to learn how to do what we do, and my reply is that if you want to learn how to do online open source investigations then the best thing to do is to just start trying to do it."

"You can find geolocation guides on multiple websites, giving a range of examples, from the easy to the supremely complicated, and simply reading those will give you a much better understanding of geolocation than I had when I began this work. I didn’t even know it was called “geolocation”, it was just a thing I did on Google Maps to win arguments on the internet."

##  How We Go About Investigating An Incident In Syria With Open Source Investigation 

syria: al-jinah mosque https://www.kickstarter.com/projects/1278239551/bellingcat-the-home-of-online-investigations/posts/1836368

* subscribe to youtube channels
* Twitter, Facebook, and YouTube keyword searches in Arabic

## 

* identifying the original source of that information is key, as it allows us to verify the content is new, discover other information posted on the same source, and identify any links those sources have that link to other potential sources. 
* geolocate as many of the images as possible



## geolocation & verification for breaking news

A pocket guide on verifying details of a video, by Malachy Browne from Reported.ly

https://medium.com/1st-draft/a-pocket-guide-on-verifying-details-of-a-video-c3cb4152508e

* first two case studies

## Searching the Earth: Essential geolocation tools for verification

By Eliot Higgins from Bellingcat

https://medium.com/1st-draft/searching-the-earth-essential-geolocation-tools-for-verification-89d960bb8fba#.iehnh35tb

## wikimapia

Wikimapia, crowdsourced information related to geographic locations, works like Google Maps but possibility to switch between Google, Bing, OSM, etc., wikimapia.org
http://wikimapia.org/#lang=en&lat=51.475606&lon=-0.040630&z=18&m=b&search=new%20cross%20gate%2C%20london

often provides greater geographic detail, and allows to easily search for categories, for example, mosques, hospitals,…



## Inside the trenches of an information war

https://medium.com/@henkvaness/how-to-date-a-mysterious-missile-launcher-78352ca8c3c3

_a great worked example that uses methods we looked at in weeks 1-3, then caps that with geolocation_

## 

* Egyptian traffic cops found a mobile launcher lying in a piece of pile near the airport of Cairo
* pro government Egyptian website found a link to the same video, dated February 8, 2011
* The source of the material was a video in Facebook from Ibrahim Yousry. He deleted his account after his video went viral. So now what? The ID number of the deleted account was 100000476775077. Here is how you ask Google to look for that number, but only on Facebook...

## 

* He used the nick hemavb6 on Facebook and Twitter. Here is a deceivingly nerdy trick I use...
* hover over the clock on the 'debunk' video https://www.facebook.com/mirnafahmy50/videos/1750339181888165/
* Is the video from 2011, but posted only just now? Or is the video from just now, and anti-dated to 2011?
* An aspiring car reporter looked at every car he could see in the video in the hope that some of them were produced after 2011
* historical weather checking near the airport - but it’s always sunny in Egypt.

## 

* There is a big clue in the second photo of this article. The traffic cop holds a phone. Which phone needs 3 horizontal holes in their casing (left, the traffic cop)? A likely candidate is the Samsung S3
* stitch video in to a panorama: this is how @bellingcat often works. https://citizenevidence.org/2013/10/20/how-to-creating-a-panoramic-picture-from-a-video/
* Are there visual clues? Yes: a tower, a building, and a road. They are not significant landmarks like the Eiffel Tower, but it is a start...
* The north site of the building wasn’t finished by 13/08/2016. So the video can’t be older than that. It can’t be from 2011. It is 6 month old at last.

## example: al-jinah mosque


CONFIRMED: US Responsible for ‘Aleppo Mosque Bombing’ https://www.bellingcat.com/news/mena/2017/03/16/us-missile-remains-reportedly-recovered-from-site-of-aleppo-mosque-bombing/


*    *What* happened? photos, videos, statements, Syrian Network for Human Rights, Syrian Civil Defence
*    *When* did it happen? people are saying that the airstrikes took place during the Isha prayer, meaning that the specific time of the airstrike must have been somewhere between 19:00 and 19:30 local time.

## 

*    *Where* did it happen? three mosques found on satellite imagery in Al-Jīnah itself; however, local activists told Bellingcat that the targeted mosque was a relatively newly built house of worship just southwest of the village: 36.107721, 36.787080. geolocation: https://twitter.com/trbrtc/status/842529777202487297?ref_src=twsrc%5Etfw&ref_url=https%3A%2F%2Fwww.bellingcat.com%2Fnews%2Fmena%2F2017%2F03%2F16%2Fus-missile-remains-reportedly-recovered-from-site-of-aleppo-mosque-bombing%2F. See post for more detail...
*    *Who* is responsible? object photos. centcom / pentagon photos. 
*    *Why* did it happen? signature strike? Note CENTCOM surprise


## The Al-Jinah Mosque Complex Bombing — New Information and Timeline

* meeting hall or mosque?
* Forensic Architecture http://forensic-architecture.org/
* video of interior
* sign; also seen in post-strike videos
* Human Rights Watch also searched online for the names of the dead, reviewing possible Facebook profiles connected to those names. They did not find any indication that any of the casualties belonged to an armed group. 

##  

* Markings on the road that indicate the traces of a Hellfire missile
* see also 'Timeline of Open Source Information' (timeline.js) https://www.bellingcat.com/news/mena/2017/04/18/al-jinah-new-info-and-timeline/
* https://www.hrw.org/report/2017/04/18/attack-omar-ibn-al-khatab-mosque/us-authorities-failure-take-adequate-precautions

## break

![](https://media.giphy.com/media/6HmMUapXmdwDS/giphy.gif)

## geolocation: the libyan uprising

* On August 15th 2011, the Libya opposition claimed to have captured the small town of Tiji, posting the following video online as proof
* The first 4 minutes of the video shows fighting in fairly featureless surroundings, but at 4:00 there’s a shot showing a street with buildings either side.

https://www.youtube.com/watch?v=--GoK5UkYdw

## 

https://translate.google.com/#ar/en/%D8%AA%D8%AD%D8%B1%D9%8A%D8%B1%20%D8%A8%D9%84%D8%AF%D8%A9%20%D8%AA%D9%8A%D8%AC%D9%8A

* is it Taiji?
* paste arabic text directly in to google maps 

## confirm the video 

hint: find the mosque

## Bellingcat: A Beginner’s Guide to Geolocating Videos

https://www.bellingcat.com/resources/how-tos/2014/07/09/a-beginners-guide-to-geolocation



## video->hugin->location

![](https://blog.witness.org/wp-content/uploads/2014/01/Aleppo-casestudy-pt1-3.png)

The written title of the video is “Masaken Hanano – Effects of the destruction 9/9/2012 – The result of warplanes” while the voice in the video says, “Aleppo, this is Masaken Hanano.  Warplanes are bombing the neighborhood.”

watch video

## 

![](https://blog.witness.org/wp-content/uploads/2014/01/Aleppo-casestudy-pt1-4-495x584.png)

## exercise

* search google earth or google maps
* you can try 'Hanano City, Aleppo' but you'll probably get Ibrahim Hanano Street, which is _not_ what you want
* try the following text in arabix (which translates as 'HANANO City, Aleppo, Aleppo Province, Syria'
* مدينه هنانو, حلب, محافظة حلب, سورية
* if that doesn't work, try this http://goo.gl/maps/UHNI3
* look for mosques; compare to the drawing and the panorama
* identify the mosque and therefore the location of the destroyed building

##  aleppo case study

* making a panorama https://blog.witness.org/2014/01/verifying-citizen-video-aleppo-case-study-part-2/
* geolocation the site https://blog.witness.org/2014/01/verifying-citizen-video-case-study-aleppo-part-3-geo-locating-video/


## google earth historical imagery

https://support.google.com/earth/answer/148094?hl=en-GB

## example: verifying a tank battle in ukraine

* there are reports that a battle took place on August 29, 2014 around the eastern part of a village called Chervonosilske
* using google earth's "historical imagery" can you find any evidence to support that?
* in case of difficulties in searching for the village by name, the location of the village is 47.830833, 38.239167


## 

<img src="https://wp4553-flywheel.netdna-ssl.com/wp-content/uploads/2015/09/177712_original.jpg" width='700'>

Russia’s 6th Tank Brigade: The Dead, the Captured, and the Destroyed Tanks (Pt. 2)

https://www.bellingcat.com/news/uk-and-europe/2015/09/29/russias-6th-tank-brigade-pt-2/



## ukrainian atgm

https://medium.com/@DFRLab/geolocation-of-ukrainian-atgm-use-56c56597218e

(clips from video: http://nv.ua/ukraine/events/ofitser-desantnik-metkim-vystrelom-iz-ptrk-unichtozhil-bmp-terroristov-bliz-donetska-698861.html)

https://www.youtube.com/watch?v=vRMfsONeFFE at 1m29

## using google earth terrain

* go to 48.031886, 37.730817
* rotate & tilt on google earth : shift+up/down arrow keys
* reproduce viewpoint of video 

## Test your verification skills with our Geolocation Challenge

https://firstdraftnews.com/resource/test-your-verification-skills-with-our-geolocation-challenge/

## geoguessr

https://citizenevidence.org/category/excercises/geoguessr/

## gephi

installing gephi

* https://gephi.org/
* http://gephi.forumatic.com/
* https://gephi.org/users/support/
* https://www.facebook.com/groups/gephi/

## interesting googlemaps tool

simultaneous steet, aerial, map views

http://data.mashedworld.com/dualmaps/map.htm

## UCU strike dates

https://www.ucu.org.uk/article/9242/UCU-announces-14-strike-dates-at-61-universities-in-pensions-row

Week two - Monday 26, Tuesday 27 and Wednesday 28 February (three days)

Week three - Monday 5, Tuesday 6, Wednesday 7 and Thursday 8 March (four days)

Week four - Monday 12, Tuesday 13, Wednesday 14, Thursday 15 and Friday 16 March (five days)
