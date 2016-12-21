This is a class for showing social media.  It can be used to show a single social media link or all of them.

To define which social media links are shown, the easiest way is to send an array when the class is instantiated.
You would do that like this:

`$sm = new SocialMedia(array('facebook','twitter','pinterest'));`
`$sm->showNetworkButtons();`

This will not only set which ones are used but also the order in which they are shown when showing them all.

If you are just wanting to show a single network, you can instantiate and then show that single one.

`$sm = new SocialMedia();`
`$sm->showSingle('facebook');`

By default, it is set up to work with Facebook, Twitter, Google+, Pinterest, LinkedIn, and YouTube.