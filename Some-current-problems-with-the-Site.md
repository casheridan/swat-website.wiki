This site isn't perfect, I wish it was. So to get it to be perfect it needs to have some BIG problems solved.

> I will be adding things when I remember them - Christian

## The Blogging System
The blogging system has one bug that I couldn't solve before leaving SWAT for the season, I found this right as the season ended in 2020 due to covid

* You can't save newlines when making or updating blogs

This was an oversight on my part, as you see on the second blog post on the blog page you can see that there is newlines in the post. These aren't hard coded but when creating a blog you have to use some RegExp characters to make a newline, which in regex is '\n'.

There needs to be a way around how this is stored and may need a big workaround. One way that I was thinking about is that there has to be someway to take those invisible newlines in the textbox and add them into the database and receive them so we can update them after making the textbox.

## Robots 🤖
If you know a little cybersec or SEO you may know about crawlers and how they, well, crawl websites. You may have also noticed that I don't have a robots.txt file anywhere. Yup another oversight. I just never got around to making one because I didn't think it was that important, but in order for security on our behalf we need to block a google dorking-er from getting to some admin pages. It should be an easy add but may require some research.