### Summary
RPO + CSS Exfil

### Info
[Source code](../tree/master/2018/ReturnProgrammingOriented)

Solved: 0 / 17

* Pun with [RPO Gadgets](https://blog.innerht.ml/rpo-gadgets/) by [@filedescriptor](https://twitter.com/filedescriptor)
* Buggy rewrite rule that maps path to query string got RPO by adding `&/`
* `$_GET['ln']` can redirect internal webpages or show reflective warning message for external website 
* Flag page goes to ads.html using redirect
* CSS payload goes to style.css using warning message

### Official Solution
(This challenge leaves as an exercise for the readers.)

### Write-ups
No one plays, no write ups