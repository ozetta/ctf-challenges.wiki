### Summary
PHP Phuck again with more constraints

### Info
[Source code](../tree/master/2019/php/coconut/)

```
<?=@preg_match('/^[\(\)\*\-\.\[\]\^]+$/',($_=$_GET["🥥"]))&&!(strlen($_)>>10)?@eval("set_error_handler(function(){exit();});error_get_last()&&exit();return $_;"):!highlight_file(__FILE__);
```

Solved: 1 / 32

* You can only write with ```()*-.[]^```
* The code you wrote cannot raise error / warning / notice
  * So you cannot get characters from "Array" 
* Character limit: 1023

### Description
Last time there are a lot of unintended ways to solve the PHP Phuck challenge. I finally came up with ```<?=`{${'!:;/'^'~}~{'}['`']}`;``` which is unintended as well. To force the players to produce a solution that is close to the intended solution, the author will produce a version 2 or even more with more constraints. So I limit the character set even more. If it is done inappropriately (e.g. blacklisting some function name), one may guess the unintended solution of the first version by looking at the additional constraints of the second version. 

In general, CTF challenges should have multiple solutions, i.e. all roads lead to Rome. Having too many unnecessary constraints may just defeat the purpose. Although in some cases, constraints are needed to prevent multiple possible flags. Anyway, there are still some good challenges that leverage versioning to provide partial credits to players and to reduce frustration (e.g. [BabyFirst Revenge v2](https://github.com/orangetw/My-CTF-Web-Challenges#babyfirst-revenge-v2) by Orange Tsai).  


### Official Solution
<details><summary>Spoiler alert</summary>

```(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))].(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))^(([]^[]).([]^[]))).((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))].(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(([[]]^[]).([]^[]))^((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])).([]^[])))((([]^[]).(-([[]]^[]))^(-([[]]^[])).([]^[])^(([[]]^[])-(-([[]]^[]))).((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])-([[]]^[]))).(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))))```

(759 characters)

* numeric 0 = `[]^[]`
* numeric 1 = `[[]]^[]` or `[]^[[]]`
* stringify number by padding with zero: `number.([]^[])` or sometimes `(number).([]^[])` 
* string 10 = `([[]]^[]).([]^[])`
* string 100 = `([[]]^[]).([]^[]).([]^[])`
* numeric 1.0E+100 = 10**100 = `(([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[]))`
* string 1.0E+1000 = 10**100.(0) = `(([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[])`
* numeric -1 = `-([[]]^[])`
* numeric 2 = `([[]]^[])-(-([[]]^[]))`
* numeric 3 = `([[]]^[])-(-([[]]^[]))-(-([[]]^[]))`
* "E" = "1.0E+1000"[3] = `((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]`
* "X" = "E" ^ "-" ^ "0" = "E" ^ "-10" ^ "00" = `((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))^(([]^[]).([]^[]))`
* numeric 7 = `(([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])`
* "C" = "E" ^ "1" ^ "7" = "E" ^ "10" ^ "70" = `((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(([[]]^[]).([]^[]))^((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])).([]^[])` 
* "/" = "-" ^ "0" ^ "2" = "-" ^ "1" ^ "3"
* "*" = "-" ^ "0" ^ "7" = "-" ^ "1" ^ "6"
* "/*" = "0-1" ^ "-10" ^ "26" = `([]^[]).(-([[]]^[]))^(-([[]]^[])).([]^[])^(([[]]^[])-(-([[]]^[]))).((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])-([[]]^[]))`
* "h" = "E" ^ "-" = "E" ^ "-10" = `((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))`

* "EXEC"("/*h")
</details>

### Write-ups
https://github.com/klwuco/ZettaCTF-coconut-writeup