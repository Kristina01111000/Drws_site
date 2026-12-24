# Drws_site
everything to do with drws site

January 2026: 8 hour 30 min -> received

February: 7 hour 45 min -> received

March: 8 hour 30 min -> received

April: 14 hour 45 min -> received

May: 15 hour 15 min -> received

June: 15 hour 30 min -> received

July: 27 hour 45 min -> received

August: 17 hour 30 min -> received

September: 20 hour 30 min -> received

October: 23 hour 0 min -> received

November: 17 hour 0 min -> received

December: 18 hour 20 min

 



plugins im using on site:

- peepso -> auto updates still not working, caused by something in the backend? still not working the way they should
- learndash 
- real simple ssl 
- Forget About Shortcode button 
- aksimet
- total upkeep
- widget context
- siteground security and speed
- code snippets -> needed for google analytics
- autoptimization (not css, messed it up really bad) - not using it anymore
- w3 total cache - not anymore
- layout grid block
- wp-staging -> deactivate when not in use
- wp-forms -> contact page
- File Upload Types -> allows epub to be added to media library
- wpforms
- admin columns

https://www.ssllabs.com/ssltest

copy of redirect exceptions: 5070,frontpage,4222,4507,4460,2080,2627,20,3866,5443,5156,5050,5344,2586,351,5451,6132,6141,350,2611

speed test:
https://developers.google.com/speed/pagespeed/insights/

https://web.dev/measure/:

Notes:

	- with gecko theme in editor main background photo is set in theme -> body settings
		- need to put separate background pictures into additional css
		- figure out how to make pictures scroll -> change to scroll
			- normal pictures can just be put in using image in page builder
	- in peepso logo height has to be in px, not %
	- non-members cannot get access to courses, can view the headings 
	- **make sure to use peepso login and log out, not pmp login and logout**
		- capitalize the element names everywhere
	- using pixlr for basic photo edits
	- used photo editor for flavenoids picture, font = fresh
	- for admin email change "Settings"=>"General"=>"E-Mail Address". set to mine now, hopefully he fixes the other sites email address thing
	- nothing on site can be hidden from administrators
	- current font sizes should continue on through the site
	- Manager of youtube now also -> can change/add etc videos and everything
	- page redirect completely turned off
	- four corners page is a draft now
 	- constant contact test email have the email of the account owner at the bottom, the actual emails don't
	- The 4 vs. fours
		- 4 for 4 element yoga
		- 4 for 4 element lifestyle
		- 4 for 4 element renewal system?
		- Four for four element self assessment
		- Four for Holistic four element course
		- Four for Four element doctor
  	- to change an edited image, after editing go the the page and replace it with another then switch back
   	- recheck that constant contact is connected to the site every month or so, just look at lists in backend
    	- constant contact makes people choose which list to join if there is going to be more than 1 that they are added to, so only add them to one
	- changing the footer not necessary
	- talk about popups again in 3 months
--------------------------------------------------------

- google doc for emails:https://docs.google.com/document/d/1Nc_WVsgZKdhpWaHZyDn81rw4y02Dlj2wB-O-q9ZnJXs/edit?usp=sharing

For Emails:

	- Should focus on links and description, recipe?, seasonal blurb, makes sense to send it once a month
 	- set up the automated emails, only one per list
	- Have 2 email lists,everyone added to both have the wellness check send after one day, then after 2 weeks have the 30 day challenge send
		- With a link or copy of posts from social pilot 
	- Video would have a link
	- Text post could stand alone, or have the beginning (read more) and a link to the rest


When app is ready:

	- The Recalibrating Your Balance App – Phone/PC/Mac compatible – earn redeemable points as you develop a good health-building, life-renewing routine – coming soon
	- Make a slide
	-  put page under programs tab in header
 	- add it to patreon
  	- another site?

list of redirect exceptions:
	- frontpage
 	- nutrition & you
  	- yoga & you
   	- links to dr w's videos
    	- products page
     	- others


 
- For fourelementinstitute and syracuse natural healing the security plugin caused a lockout again, look into getting a new one

- https://www.youtube.com/@LeadingOurOwnWay/videos podcast link

6/27
- Add some lesson chats, at least 2 for each level
- 	6
- 	7
- 	8
- 	9

For next week:

- Fix the footer image -> need a new footer image that is a lot bigger, the width should be as wide as my screen and the height should be as be as long as the footer is in cellphone view

- Think about making the peepso site need people to join for $, not yet but maybe in the future, don’t do it until i get the green light from him
	- Will need to setup the payments
	- Will need to add the lessons
	- Will need to make groups 
- he is considering selling lessons

BOOK STUFF
- He will send me a new copy of the book with the new cover, put it on  https://growingholistically.com/free-book-sample/ 
- When i get the new file have the cover, the copyright page, the preface, the table of contents, then the preface, and all of chapter one of the book
  Add partial book page to the freebies menu
- Make the book sample file longer, so it doesn’t need to scroll on desktop
- Switch the book file in the pdf copy in woocommerce when i get it, he is not selling the old one anymore, i will get in in about 3 weeks
- When I get the new book, remove the old one from the store? Including the physical copies?
- Is it going to be a soft cover for the physical copies? yes
- When it's ready you want me to remove the old book from the site completely, correct? Not keep the physical copies up? Replacing it
- 2 books now, book 1 is a shorter version, 
- Pdf is ready
- Blurb contact?

7/10
- Look at the "Force From Email" setting enabled in the WP Mail SMTP plugin. It makes 4Eins. Emails come from a weird email, figure out why the institute emails aren’t working correctly



11/13
- Add a sentence for each lesson
- Look up what user activity by cohort means on google analytics, 
- add the four element doctor gmail to the google analytics page

1/22
For next week:
- update social media calendar woth emails and the podcast
check and see if the quizzes go through to the info for non adminstrators, new lesson

2/12

For next week:
Fix the margin/spacing on https://syracusenaturalhealing.com/podcasts-with-dr-w/ 

Learndash questions / confirmations
You wanted the learning program available to everybody 
You wanted the learning program quizzes available to only people who are signed in
You wanted the SRS first 3 available to anybody, lessons and quiz
You wanted the SRS 4 + available to only people who are signed in


3/5
For next week:
The php upgrade started causing a problem for the site yesterday, i have put it back to 8.1 to figure out what the issue is. I'm actively working on it. The front end of the site was fine, but it prevented working in the backend of the site. I think it's a plugin update issue? 
 I don’t know if it's related, but is the gecko license is wrong? It says its invalid, that started this morning, im still looking into that https://peepso.com/profile/?hwalsdorf/edd/licenses/ it says that it should still be good until February next year
He just paid for it? 
-> sent in peepso ticket, no response as of 5 pm wednesday
-> tehy said it was caused by paypal communication wrong



See if quizzes are tracked for the SRS, doesn’t appear to be

3/19
For next week:
Adding a paywall back to GH
Make a coupon code for patients, as they sign up they will need to use it
“DrWPatients”

My job is to integrate it into the site, maybe downloadable feature, maybe just on the site


4/9
For next week:
Set up payment processors another time
Fix front page, its not going to be free anymore

4/16
For next week:
Start preparing a page for the app from the site, + slides etc

Fix the front page, it's not going to be free anymore, how much? 
$5 a month $40 a year for the site
Write it everywhere, 
Make sure to remove the frees, except around the code 

PMP still not working


new to do list:
https://docs.google.com/spreadsheets/d/1XZiBz1Z-8vM59BIuiMeroBYs2-pwb8oSRBjm3BCT9go/edit?gid=0#gid=0 
look at otherplugins


4/30
For next week:
PMP - delete the files in backend
Confirming the payment levels
Dr W Patient, free with code DrWPatient
ThreeMonthsFree, $40 per year, free six months with code Free3MonthTrial
Change all the stuff that says free on the homepage
Think about social media comments/ description with link to GH
Make a blurb for the youtube description for the site  “Learn more about the four elements at growingholistically.com”
Make 24 pages, one for each card she has, use to make the random choice happen https://wordpress.org/plugins/better-random-redirect/ 
Probably use https://wordpress.org/plugins/folders/ if this is the way to go
Make virtual visits page public? Yes 
 Partial redo of homepage
Add a section about the virtual visits on the homepage near the top, 
also add a link near the top
switch links to dr w videos page in the text
A bigger section about virtual visits in the self renewal system below 
https://growingholistically.com/links-to-dr-ws-videos/ page
Put freebies at the top
Put courses in the partially free (first three lessons)
Add a section about  join to get access to the self renewal program
See the listing of topics, add a join here button for three months for free
Add a link to virtual visits
Think about header and moving stuff
Look into seeing external views on youtube videos, in the external source views section in the analytics
Additional potential names for the learning program, like videos lessons, something else? For the drop down menu, and homepage

--> switch the register to the PMP register, from peepso register!
https://growingholistically.com/login/ -> is pmp, might fix issue
---> added all of pmp pages to exceptionlist
---> make sure all of the sign up links go to https://growingholistically.com/membership-account/membership-levels/ 



Need to edit home page
check all the login and register links


5/7
For next week:
Change youtube comment to remove the free section
Think about what to put in the description on tiktok
For youtube videos have a sentence for each video, slowly work my way back

See if there is a way to send people a notice when their free membership is going to expire
Figure out text to put on the virtual visits page b/c he doesn’t want a bunch of virtual visits

 the tabulator, fix all of the places that say its free
Figure out where the best place to link it will be
Add the free videos to the freebies link, free videos page, put the links to the videos on it
Say the first three videos in the courses are free, 

Only put the stuff that they get access to when they join


no news on the new text for the GH homepage
see if i heard from sarah
for posts, 
center the title, 
hide the date and the previous button
do the changes on https://growingholistically.com/2026/05/01/water-body-movement-of-fascia/ first, then after she confirms do the rest


5/14
For next week:
Add a click here for info with a dropdown text box that talks about how much it costs
Make https://growingholistically.com/4-element-card/ free for everyone, but the cards not, need to be signed in to get cards
Look over the redirect page, make it better to match edits to site https://growingholistically.com/youve-been-redirected/  , fix the login link, make the text friendlier 
For the cards page, make it look better
emailed sarah about the image for the cards page


5/21
For next week:
Fix spacing on the card app pages
Add anchor to the learning program to the free videos link anchor to The first three lessons are available for free:



check that the same card doesn't come up multiple times when clicking on card app
check on homepage text

for cards, fix spacing, make sure titles are centered
remove grey background?

5/28
For next week:

See if i can make the header menu font smaller on the desktop view, but the same on cell phone menu 

Fix menu dropdown color
Look at homepage on cell phone to see if i think any changes should be made

talk about the thumbnail image of the youtube video
change the comment section for the youtube videos


6/4

For next week:
background for the cards? Try adding a border, see if it looks better
Make the space between the two title cards smaller, css might work???
Make a popup for the free gift instead of a button  “FREE GIFT for those who want to sign up for the Growing Holistically’s biweekly UPLIFT video.” maybe change text?
Chapter 9  + 10 nutrition, he will send it to me
https://growingholistically.com/nutrition-and-you/ update chapter 9
Look at document he sent me
SEE EXCERPTS FROM DR. W’S NEWEST BOOK – “THE FOUR ELEMENT CODE”!! = Link to table of contents and first chapter. -> link to shop page, add first chapter of book to shop page, and table of contents
If you do not wish to become a member of Growing Holistically, you can choose to purchase: Dr. W’s Holistic Learning Program w/o joining for $30.00 Dr. W’s Self Renewal video series w/o joining for $20.00 Both are included as part of Membership benefits Click here to purchase one or both. -> figure out if the same course can be visible to members and to people who bought it, or make a second course for people who buy it only, that is not visible to members
Make sure that “drwpatient” code makes it last a year
Not doing free 3 month trial anymore -> remove all of that on sign up page, and remove the code
Life Balance Scorecard & Daily Tabulator we are going to put it in the bullet points, think of the best name, Weekly Life Balance scorecard
Change it everywhere , look at all the pages
For bullet list on homepage:
Discounts on Dr. W’s books, and “4 Element Yoga props” -> more
Four Element Personal Coaching programs ->Add coming soon
Put podcasts at the bottom
For words from dr w remove the 4 e institute paragraph on word doc
Glance at the other site links to see if there are any changes i would make
He will send 4 element yoga icon
Fix health topics link
https://growingholistically.com/the-four-element-scorecard/ clean up this page, put download at the top
Push the page to top of health topics
Change self renewal topics tto self renewal videos
https://growingholistically.com/self-renewal-system/ change to self renewal videos
 Change the colors to every 7 days instead of 4 https://docs.google.com/spreadsheets/d/1boqAM_8NBEV09Uq_KDDhTZ4vUAS0WwAquNfRpROXE64/edit?gid=1517792507#gid=1517792507 

remove all of the tabulator


6/6
-> phone call at 1:30 today
For next week:
https://4elementlifestyle.com/

-> staging site made
-> divi set up


6/11
For next week:
Make staging site main site -> only when its ready
He will send me text to put on the images that are on 4elifestyle, 
Find the images on bigstock, download them
Change the 4 element personhood score to the 4 element balance score (only on homepage for now)
On homepage, 
make learning program blue, change the colors, he wants variety
Use that blue in more places
For elemental thinking, living, add the picture of the woman making a heart with her hands, make background blue
Remove the whitespace between the squares
Make book promo smaller, put image of book inside the colored square, shorter text, make book 50% the size it is
Change “getting started” to “check out“
Make 4e yoga look better, he will send the yoga picture, 
remove the picture of him
4 element nutrition, make background better, add a nice picture
Make a page for the holistic advice links, he will send me the text for them, they will be behind the paywall
Put the score card inside the personal growth box
Copy words from dr w to the site, still in columns, make it look pretty
Put about dr w like on 4elefistyle below that
Add multiple join here buttons to the site after editing it
Look for backgrounds on bigstock
Add the orange somewhere from 4elifestyle
Link to benefits page somewhere, also getting started
Set up the learning program so they can buy it individually or so they can join the site and get it
Set it up so all of the pages that are for ‘members only’ are checked on the page editor to be only for members
For the header menu:	make them all two lines
Dr. W’s Wellness Advice 
All of the body system listing shown(pages i make) in the homepage
Virtual visits
Health Topics 	 	
Nutrition
Yoga & Body Awareness. 
Breathing: Stress & Anxiety. 
This month’s topic, with an archive of other months topics, 
start with spices article
Put learning program and self renewal program here
4 Element Yoga. 
No dropdown, takes them to the yoga page
A Spiritual You 
Put oracle cards in this link
New page -> 4 element astrology
New page -> Personal Growth-> page from dr w talking about spiritual you
About GH & Community
Link to activity page
Sign in button
Anything else
About growing holistically


-> latest draft in email
-> spacing easy to fix in divi
-> look at header changes


6/18
For next week:
Come up with ideas for a dr ws garden page

For personal and spiritual growth box, put an image in the background
Put yoga image in background also


look into learndash notifications for the 21 day challenge sydney is doing on insta and the site
look into i cloud images from stephen -> 2023 month 5/6


6/25
For next week:
Finish homepage

For heading switch to with dr w as your guide, make the drw part smaller text, make other part bigger

Change 4 element personhood score to your 4 element balance score
On yoga and you page , remove free wording, put the image up higher, after the three bullet points, after image put “click here for more”,links to  
put the three paragraphs On the yoga and you continued page, 
Look up how to send reminder emails when someone hasn't finished a lesson (for yoga challenge)

- movement on book



7/2

For next week:
Make pay courses live: $20 self renewal, $35 for learning program
Add text about buying the course vs joining the site to the homepage
the 4 element personhood score to your personal “4 element balance score” (only on homepage for now) is this a final change in the title?

Add a join here link under getting started https://growingholistically.com/membership-account/membership-levels/ 

Membership levels
He wants one membership level, where his patients have the code, everyone else has to pay for it
https://growingholistically.com/membership-account/membership-checkout/?pmpro_level=3 add reminder to patients about the code here
For the cost, $10 for a month and $80 for a year
Edit all of the membership levels pages
https://growingholistically.com/wellness-check/ check why all of the text isn’t loading at the bottom


https://growingholistically.com/links-to-dr-ws-videos/
Put quick minutes and podcasts to the top, add text saying they are available to nonmembers
Pages they need to be members for:
https://growingholistically.com/the-four-element-scorecard/
https://growingholistically.com/courses/dr-ws-holistic-four-element-course/
https://growingholistically.com/self-renewal-system/
https://growingholistically.com/advice-for-patients/
https://growingholistically.com/four-element-magazine/
https://growingholistically.com/yoga-you-videos/
All the pages that link from notions motions and potions page
https://growingholistically.com/virtual-visits-with-dr-w/
https://growingholistically.com/4-element-card/
App pages that link from yoga page


Pages they don’t need to be members for:
https://growingholistically.com/wellness-check/
https://growingholistically.com/discover-your-4-element-personhood-score/
Both bought courses (but they need to buy it)
https://growingholistically.com/podcasts-with-dr-w/
https://growingholistically.com/quick-minutes/
https://growingholistically.com/notions-motions-potions/
https://growingholistically.com/four-element-yoga/


7/9
For next week:
Add a join here button

Homepage Add section from benefits page with dr w as your guide section below our mission above the footerPut the courses in a different box, make it oblong
For the fire picture make the color the dark orange of the candle

Look into a font for the header that is thinner, same size 

7/16
For next week:

https://growingholistically.com/nutrition-and-you/ 
Begin your Four Element Nutrition adventure now!  Make a likn to join
10 pages:
Add the videos from Sarah.NOTIONS MOTIONS POTIONS .docx to the 10 pages
Just have notions and potions on the pages, remove potions and postures
Look at https://growingholistically.com/why-join-growing-holistically/ 
link to each section from homepage
Each goes to a different page
Have the text on that page
Have a join button 
He will send the second word doc

- added elemental coaching page, sans images, added it to homepage
- look into why emails are bouncing


7/23
For Next week
- Remove the cart from the header
- For homepage:
	- Make all the buttons like the gold button for the book
	- Make the text size 19
	- Make sure all the buttons link out
	- Make the sizing between all of the panels like the sizing for the gold section (10px)(double check that is it 10 px before doing it)
	- Make all of the headings bold
	- Make the text left justified if it will make the padding smaller on everything
	- Make text get bigger when mouse hovers on it, to show it is a link
	- In the book one cake the column with the book image closer to the text
	- In so much to discover section add an image with stars as the background
	- In the do any of these sound like you heading centered, text left justified, 
	- Make the text bolder
	- Email stephen about a doodad to link out from
	- Make text get bigger when mouse hovers on it, to show it is a link


- Switch personhood score to balance score on the javascript file
- For notions and motions, remove potions everywhere, 
-  Videos for spiritual you playlist https://drive.google.com/drive/folders/1eZoSf_NBfGAhAuKfJJCgmF-EskXfmVuP

- check that the courses are set up to be bought

  
7/30
For next week:

Make weekly scorecard free to use

Try to figure out how to get him into the youtube account 

Check that the discount code works


8/6
For Next week:
Put the spiritual you videos on youtube, write titles + descriptions
Make page listing spiritual you videos
Double check that pages are only available to members are set correctly
https://growingholistically.com/yoga-you-videos/ make the page look better
Padding for homepage :: top : 20 px, bottom is 30 px switch everything to this
For homepage spacing:
The space above the titles = “Discover you own…”
THe space below the buttons = The space below the button on the “so much to discover” section
Want that spacing above and below the pictures, 
For the pictures, make the line spacing smaller
For video section, put the darker green line by his shoulder as the background
For so much to discover section get the holistic self renewal system part on one line for desktop
Do any of these sound like you, add images that relate to them , link the pages, make is left justified, but not starting at the edge on desktop, add padding only on desktop, link the pages that are done
For the scorecard make the background look better, maybe add another color at the sides and the top and bottom
Make the icons in the footer smaller, take off the feed, take off x icons

https://growingholistically.com/membership-account/membership-levels/ make second line burgundy, 



make sure dr w got into youtube and added sarah and sydney
double check the buttons link out correctly
- talk about the bio for page
- did the changes to desktop and cell phone view margins and padding



8/14
For next week:
Vimeo?
Change tablet view of the homepage to be similar to the cellphone view

Add their bios to the elemental coaching page
When i get an image of the app start a homepage section about it saying coming soon

Sarah and sydney are in charge of vimeo
Free videos are going to stay on youtube
I am going to switch the links to vimeo for the non free videos 
Wait until they figure out the architecture of vimeo 


8/20
For next week:

Add section about growing holistically on the about us page -> email dr w about this 
Add the documentary to the freebies section
Add a coupon code for the app people? Have a download on the site for people who join GH?
On homepage for the “our mission” section, start it with “The mission of Growing holistically is to…”
https://growingholistically.com/four-element-yoga/ add posture somewhere in the first paragraph - posture too -
https://growingholistically.com/get-started-with-the-4e-self-renewal-system/ change the links out pages text to tie into what the buttons say, add it to the header to the linked page
https://growingholistically.com/self-renewal-system/ remove the free section in there
 Also switch the self renewal topics to 



Code- FIRSTSESSION  FOR $150 OFF.
(This is for people who want to purchase a 3 or 6 session package.. AFTER they have their evaluation session.) -> private, do not list anywhere on the site
-> need wpforms pro


8/27
For next week:
For next week:
Fix the book shop issue
Hold off of the yoga videos for now showcase
https://growingholistically.com/the-four-element-story-documentary/ fix the text, remove strongly, add some space underneath, take documentary out of the title, move the text to be above the video, put the open line underneath the video
https://growingholistically.com/activities-more-detail/ fix the actual page so fire is on top
See if i can make the menu line heights shorter
Add links to the pages under freebies that link out to the pages that were underneath them before
https://growingholistically.com/a-spiritual-you/ remove the bottom line from this page
Make an archive for the monthly topics , to be linked to on the monthly topic page
Fix image on monthly topic page
Email stephen to get the correct earth icon with the x on it
https://growingholistically.com/info/ “holistic lifebalance app”
Change title to “welcome users of the holistic lifebalance app”
He will send me more text
Make the footer different, smaller, make a page to link to at the bottom that has all the links for the community
Remove the social links
Fix elongate your spine thumbnail, his eyes are closed
https://growingholistically.com/dr-ws-holistic-wellness-advice/ upper body, middle, and lower body, middle is all the organ issues including immune system, weight gain
make the sub menu items a different color

- need to make sure that the pages are bolcked to non members

- see about constant contact for sarah

- added the two book pages for dr w

9/3




https://growingholistically.com/hello-again/ switch to -> Switch it to the email that sarah gave me, add drwalsdorf@gmail, also mine, sydney

https://growingholistically.com/get-started-with-the-4e-self-renewal-system/  make the buttons not squish weirdly,  sprinkle
Under the ancient wisdom button add the self next to the renewal section, add a spacer above the bullet points

add book image to page https://growingholistically.com/readersdiscount/


9/10
For next week:
Finish the hello again form email set up




9/17
For next week:
Delete the old podcast pages

9/24
For next week:
Put the new book info into the shop
Put the srs videos onto the page ()
Put the rest of the learning program videos onto the pages
Put onto vimeo and then put onto their pages
Patient exercises
4e magazine
He will send the pdf of the book to me and then I will list it
Change the listing for the physical to coming soon
He does not want to sell the old book anymore

For the do any of these green section
Try putting them all on one page with anchors and compare to it
Make the links more centered but still left justified, adjust the column size

Learning program lesson introduction video good


- look at vimeo folders, also check that the SRS isn't duplicated on the site
- moved the videos to vimeo
- - ask him about unlisted videos on youtube


10/1
For next week:
Put the rest of the yoga videos on to the yoga and you videos page https://growingholistically.com/yoga-you-videos/ 



https://growingholistically.com/learn-more-about-our-weekly-life-balance-scorecard/ add an already a member? Click here button to main scorecard page 

Figure out why some vimeo videos don’t have a thumbnail and fix it


https://growingholistically.com/four-element-yoga/ 


10/8
For next week:
Temporarily unlisted the self renewal system topics course, im transfering the vimeo videos and there is an issue, i can;t delta a bunch of the youtube videos, Im working on the issue, it I can’t fix it Ill just remake it tomorrow afternoon ie https://growingholistically.com/lessons/self-renewal-system-body-alignment-episode-1/ 
Try to get the description on the shop page, add the back of the book to the shop page

Make a page with the first learning program lesson on it available to a few places, consider places


https://growingholistically.com/?page_id=7556 (draft) Dr. W’s Holistic Exercise Page 
https://growingholistically.com/yoga-you-videos/ get the rest of the vimeo videos onto this page, remove the water and fire/ air videos, don’t put any that are like that on

https://growingholistically.com/dr-ws-holistic-wellness-advice/ not listed on the header yet, need to finish it
Think about a code that can be given on the app to get a discount on the site

check link in email from sarah


10/15
For next week:
Add the documentary https://growingholistically.com/links-to-dr-ws-videos/ put it above quick minutes _> he will send me the paragraph text


Send sarah an email saying we took the butterfly image off, we thought that it didn’t work, feel free to find a new one for the page

https://growingholistically.com/lessons/self-renewal-system-body-alignment-episode-1/ fixed the youtube video issue
Need to hide titles on all when they’re all on
take the whole course to make sure everything works correctly
relist it

- need to find 80 question quiz that works, or download each file from the site
- figure out bluehost issue for fg

  
10/22
  For next week:


Double check what email someone buying the book goes to 
Will be adding the app to the shop when it is ready
When sarah is done, add the videos on the page 
Look into whether i can link an entire vimeo showcase onto the site, if i can put the showcase on then link the showcase

- figure out why combining the book listing isn't working right
- showcases are made, on vimeo

10/29
For next week:

Add links to the pages under freebies that link out to the pages that were underneath them before

Make an archive for the monthly topics , to be linked to on the monthly topic page

Fix elongate your spine thumbnail, his eyes are closed
https://growingholistically.com/dr-ws-holistic-wellness-advice/ upper body, middle, and lower body, middle is all the organ issues including immune system, weight gain



11/5
For next week:

https://growingholistically.com/a-spiritual-you/ move the video to vimeo 

Link to topic archive on the bottom of the monthly topic page
https://growingholistically.com/product/the-four-element-code-2/ remove the additional information or add to it so it looks better

Change submenu items colors, grey maybe?
- add the new meditation?

11/12
For next week:
Add syracuse natural healing to the bottom of the email template, also put gh and four element doctor, 

11/19
For next week:
Make the cell phone view text match the desktop view, so the video shows

Change the newsletter to 4 Element Holistic E-Zine everywhere
Look into divider and gradients in divi, for the homepage to soften the transitions
Make the padding be the same size as the burgundy section
In cell phone view , turn it burgundy, fix the padding 


Do any of theses sound like you put the first paragraph under it in an accordion with a read more that links to the page

Fix the video titles and the thumbnails using the search function, do that tomorrow

- community choir ad

Change the titles of the videos in the showcases,  so they look better
-> use the search function on vimeo


12/3
For next week:
Homepage updates

Copy the phone app picture to put it on the site

Meditation to bridge anger passion and the 4 elements fire
Code is just “choir” —-- I can set it so the billing cycle starts after a certain number of days, so i set it to 60

Make a new template because we need to link all the sites at the bottom, 
Switch all of the showcases to gallery, add the descriptions 
Add a short grey line between all the gallery videos and the description of the previous video
https://growingholistically.com/freebies/ make the buttons closer to the text below them, make the button partially transparent to soften up the colors, make the buttons smaller, add more space between them, add a sentence at the top saying “here are some free things you can try”, take step out, just the numbers

https://syracusenaturalhealing.com/podcasts-with-dr-w/ move the living in balance podcast to one above the bottom

Fix podcast page on both sites


12/10
For next week:
Make podcast page on syrnat match gh


Add october pdf to the site, its not on constant contact, get it from sydney/ dr w, maybe

Put an excerpt of the book into a toggle in that section
Try the canvas portal for the divi toggles
https://growingholistically.com/member-resources-toggle/ , make it 2 columns , put some text on top, have a toggle section for more, then the read more → he likes the yoga and you toggle make them like that, put a paragraph on top of the toggles, 
Do the same thing for the freebies page https://growingholistically.com/freebies/

Fix community menu make it look better, switch it to community board instead of menu
For podcast pages, linked to youtube, removed links to their sites, can i just delete the ones that aren’t very good? Specifically snack a little talk a little it was your first one and also the hosts aren’t very good
Make all of the showcases galleries matching https://growingholistically.com/shoulders-arms-hands/ -> then match the other galleries to this one
- look into learndash "updates"
- look into what sydney is doing for the courses


12/17
For next week:
Fix community menu make it look better, switch it to community board instead of menu, look like choice for memberresources

Homepage edits
Like the padding in the pinkish one, fix the others to match
Try to get the ready to join button to start at the bottom of the pink
Move the button to the right
Add a divider between yoga and coaching
Yoga move developed by dr w up closer to the logo

https://growingholistically.com/guided-journeys/ change journeys to meditations
Footer try white font, otherwise change the color
Add some callouts to the front page
https://growingholistically.com/neck-throat-tmj-teeth-thyroid-and-voice-box-too/ remove teeth
For the galleries  add jump lists to the top of the page

 check the new showcases on vimeo


12/24


For next week:
Add some pizzaz https://growingholistically.com/member-resources-toggle/ try yellow or orange 
Make the rectangles closer to the text, round the corners
Center the text?
No break between the title and the text, center the title, change title color, make the title bolder
More space between the toggle and the title below it
Add images to the ones that it would be good for, scorecard, yoga videos, 4 element symbol for coaching
Center the title member resources
Get rid of the fyi section in wellness advice 
Start it with the four element method instead of it in wellness advice
Make the guided meditations longer
https://growingholistically.com/freebies-toggle/
Remove the toggles, just put the text
Add a image for each of them
Say intro to 4 element yoga instead
Rework all of the margins
For homepage make the elements text closer together
Make the toggles different colors
Make the margin space smaller for the yoga section
