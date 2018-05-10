May 10, 2018

Chad Oakenfold is leaving the project. Here's a copy of the email that was sent to the new developers.

## '...details on how to set it up locally'

- clone the repo
- `npm install`
- `npm start`

## '...and the hosting info and such?'

Hosting is with Blacknight. The organization’s emails are through them (not gmail).
Blacklight is mainly just serving .htaccess rewrite rules to enforce `https` and prepend `www`. 

This is so Heroku can serve the React app at the top level of the domain.

Basically…

- React App here: https://www.scoopfoundation.com
- instead of: https://scoopfoundation.com/home


***

FTP Server: ftp.d1068307-97313.blacknighthosting.com

Port: 21

IP address: 78.153.216.84

DocumentRoot: /webspace/httpdocs

SSL DocumentRoot: /webspace/httpsdocs

IP Address type: Shared IPv4

FTP Login Name: [omitted]

FTP Password: [omitted]


## '...you are using Heroku, correct?'

Yes, Andy will have to grant you access.
App is here: https://dashboard.heroku.com/apps/tranquil-gorge-29763

The servers are in the US region but Scoop Foundation’s users are mostly in Europe. It may make sense to switch it to overseas.

We are using Config Vars to set the Stripe keys. It is accessed in the code base via: 
- `process.env.STRIPE_SECRET_LIVE`
- `process.env.STRIPE_PUBLIC_LIVE`

Wiki: https://github.com/scoopfoundation13/scoopFoundation/wiki/Heroku

## '...Also, if you would like to give me any information regarding the site structure'

It was setup by a previous developer (Wendy Cheung), nothing out of the ordinary.


## '...helpful tips from issues you’ve encountered'

`bundle.js` has to be manually generated!

Just run `webpack` in the directory. 

It’s easy to forget and push a build to Heroku, then you’ll wonder why the latest changes aren’t showing up.

It’d probably be better to auto generate it as hook or something.


## '...and/or any other relevant handover info you can think of'

Don’t have a qa/staging environment setup!

***

I setup some Google Analytics but need to transfer ownership to Scoop Foundation. 

I was considering comparing client side tracking (which is mostly blocked via adblockers) against server side tracking. That’s why you’ll find a/b variations of Google Ids. 

These should probably be put in Heroku as environment variables.

Wiki: https://github.com/scoopfoundation13/scoopFoundation/wiki/Analytics

***

The site needs to be optimized for faster loading. There’s a handy function `mark(message)` in modules/Analytics.js to help with that.

As a benchmark, here is an early WebPageTest from Ireland using Chrome on a slow 3G network:

https://www.webpagetest.org/result/171110_Z6_49c71e6f0ebf75271d01186acf69927c/

***

The images need to be optimized. Shipping a lot of giant files down the pipe for no good reason.

***

Site needs work for small screens. I’ve logged `Screenshot:…` issues on github that have screenshots of the site at different widths.
