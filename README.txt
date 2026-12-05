CLIFTON GUITARS WEBSITE – QUICK GUIDE
=====================================

WHAT'S IN THIS FOLDER
  index.html     the website
  images/        all product photos (keep this folder next to index.html)
  site-data.js   THE EASY EDIT FILE: prices, phone, email, setup rates, policies
  README.txt     this guide


1) UPDATE PRICES, PHONE, POLICIES (no coding needed)
----------------------------------------------------
  1. Open site-data.js with Notepad (Windows) or TextEdit (Mac).
  2. Type the info between the quote marks, for example:
        phone: "+63 917 123 4567",
        "pioneer": "₱4,390",
  3. Save the file and upload it again (step 2 below).
  Anything left as "" automatically shows "Message us", so the site never looks broken.


2) PUT THE WEBSITE ONLINE WITH GITHUB PAGES (free)
--------------------------------------------------
  1. Sign in at https://github.com, click "+" (top right), then "New repository".
  2. Name it clifton-guitars, set it to Public, tick "Add a README file", click "Create repository".
  3. In the repository, click "Add file", then "Upload files".
  4. Unzip the website zip on your computer. Open the folder and drag EVERYTHING inside it
     (index.html, the images folder, site-data.js, README.txt) onto the upload page.
     index.html must sit at the top level, not inside another folder.
  5. Click "Commit changes" and wait for the upload to finish.
  6. Go to Settings, then Pages (left menu). Under "Build and deployment":
     Source = "Deploy from a branch", Branch = "main", folder = "/ (root)". Click Save.
  7. Wait 1-2 minutes and refresh. Your live link appears at the top, e.g.
     https://YOUR-USERNAME.github.io/clifton-guitars/
  To update later: "Add file", then "Upload files", drag the changed file(s), then "Commit changes".
  The site updates in about a minute.


3) CONNECT YOUR OWN DOMAIN (e.g. www.cliftonguitars.com.ph)
-----------------------------------------------------------
  1. Check the name is free and buy it at dot.ph (the official .ph registry) or another
     registrar that sells .com.ph. Clifton should be the registered owner.
  2. GitHub: Settings, then Pages, then "Custom domain": type www.cliftonguitars.com.ph, click Save.
  3. At your domain's DNS settings, add these records:
       Type CNAME   Name: www   Value: YOUR-USERNAME.github.io
       Type A       Name: @     Value: 185.199.108.153
       Type A       Name: @     Value: 185.199.109.153
       Type A       Name: @     Value: 185.199.110.153
       Type A       Name: @     Value: 185.199.111.153
  4. Wait (minutes up to 24 hours). Back in Settings, then Pages, tick "Enforce HTTPS"
     once it becomes available.
  Note: cliftonguitars.com already hosts Clifton Customs, so don't point that domain here.


4) AFTER IT'S LIVE
------------------
  • Google Business Profile: add the website link so it appears on Google Maps and in search.
  • Facebook, Instagram and TikTok bios: add the website link.
  • Ask happy customers to leave reviews; add new ones to the website when needed.


Need changes to products or photos? Message your web developer.
