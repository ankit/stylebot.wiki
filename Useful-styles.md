# Facebook.com
## Hide the stream

I like to post, share, and message people on facebook, but the steam itself is an attention seeking black hole. This makes it go away.

`
[role="feed"],[data-pagelet="Stories"]{
  display:none;
}
`

# Youtube.com
## Hide comments, the right list of other videos to watch, and links to the poster's profile. 

`
#masthead-container, .videowall-endscreen, #secondary, .ytd-comments, #upload-info, ytd-video-owner-renderer, .super-title{
  display:none
}
`

# mail.google.com
## Prevent inline images that people send to you from being so large that it makes you have to scroll horizontally

`
img.CToWUd {
  max-width: 400px;
}
`

# amazon.com
## In your shopping cart, hide the messages of all the price changes for your "save for later" items

`
#sc-important-message-alert{
  display:none;
}
`