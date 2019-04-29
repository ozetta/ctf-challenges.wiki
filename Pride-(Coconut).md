### Summary
PHP Phuck again with more constraints

### Info
[Source code](../tree/master/2019/php/coconut/)

```<?=@preg_match('/^[\(\)\*\-\.\[\]\^]+$/',($_=$_GET["🥥"]))&&!(strlen($_)>>10)?@eval("set_error_handler(function(){exit();});error_get_last()&&exit();return $_;"):!highlight_file(__FILE__);```

Solved: 1 / 32

* You can only write with ```()*-.[]^```
* The code you wrote cannot raise error / warning / notice
  * So you cannot get characters from "Array" 
* Character limit: 1023

### Description
Last time there are a lot of unintended ways to solve the PHP Phuck challenge. I finally came up with ```<?=`{${'!:;/'^'~}~{'}['`']}`;``` which is unintended as well. To force the players to produce a solution that is close to the intended solution, the author will produce a version 2 or even more with more constraints. So I limit the character set even more. If it is done inappropriately (e.g. blacklisting some function name), one may guess the unintended solution of the first version by looking at the additional constraints of the second version. 

In general, CTF challenges should have multiple solutions, i.e. all roads lead to Rome. Having too many unnecessary constraints may just defeat the purpose. Although in some cases, constraints are needed to prevent multiple possible flags. Anyway, there are still some good challenges that leverage versioning to provide partial credits to players and to reduce frustration (e.g. [BabyFirst Revenge v2](https://github.com/orangetw/My-CTF-Web-Challenges#babyfirst-revenge-v2) by Orange Tsai).  


### Official Solution
```(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))].(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))^(([]^[]).([]^[]))).((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))].(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(([[]]^[]).([]^[]))^((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])).([]^[])))((([]^[]).(-([[]]^[]))^(-([[]]^[])).([]^[])^(([[]]^[])-(-([[]]^[]))).((([[]]^[]).([]^[]))-([[]]^[])-([[]]^[])-([[]]^[])-([[]]^[]))).(((([[]]^[]).([]^[]))**(([[]]^[]).([]^[]).([]^[])).([]^[]))[([[]]^[])-(-([[]]^[]))-(-([[]]^[]))]^(-([[]]^[]).([]^[]))))```

(759 characters)

### Write-ups
https://github.com/klwuco/ZettaCTF-coconut-writeup