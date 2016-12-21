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
* BUSZIP => Business Zip Code
* TELEPHONE => Telephone Number

### Misc Stuff
* ISRESPONSIVE => Whether or not the site is responsive
* HASMOBILESITE => Whether or not this site has a "mobile" site
* MOBILESITE => What the URL of the "mobile" site is
* COLBASE => This is so that if we have something besides 12 columns, we can define that here
* FULLWIDTH => Based on `COLBASE`, this is for the default sizes of different things that should be full width