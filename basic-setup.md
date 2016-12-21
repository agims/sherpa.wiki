Once you have installed the Sherpa theme and have activated it, it will do a couple of things.  First, it creates a home page as "home" and a blog page called "blog".  It then sets the front page to "home" and the blog to "blog".  Next, it creates a page called "Testimonials", using the 'page-testimonials.php' file as a template.  In addition, it also sets the timezone to Americas/Denver, sets the start of the week to Sunday, and sets the time format to 'g:i A', sets the site to non-public, sets the permalink structure, turns off comments, and turns off the emoji.  This is all done in `/inc/create-pages.php`.

## Constants
We've set up the following constants to give quick access to different things:

### Big Picture
* SITEURL => This is the site url
* THEMEURL => This is the url of the theme so that if you are referencing a file (such as an image) you can say `<?=THEMEURL?>/img/image.jpg` and always have it accurate.

### Social Media (Set up in "Theme Options")
These are pretty obvious
* FACEBOOK
* TWITTER
* GOOGLEPLUS
* PINTEREST
* LINKEDIN
* YOUTUBE

### Address Stuff (Also set up in "Theme Options")
* BUSADDRESS => Business Address
* BUSCITY => Business City
* BUSSTATE => Business State