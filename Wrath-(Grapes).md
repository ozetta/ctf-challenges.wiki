### Summary
Uninteresting code obfuscation with a bunch of password-like inputs to unlock the backdoor

### Info
[Source code](../tree/master/2019/php/grapes/)

```
<?=!(@(list($‍ǃ,$‌ǃ,$​ǃ,$ǃ,$ǃ​,$ǃ‍,$ǃ‌)=$_GET["🍇"])&&($‌ǃ)($‌ǃ)($‌ǃ)($‌ǃ)($‌ǃ)($​ǃ)($​ǃ,($​ǃ),(($​ǃ)),((($​ǃ))),(((($​ǃ)))),[$‍ǃ][!$ǃ],$‍ǃ,[$‍ǃ],[[$‍ǃ]],[[[$‍ǃ]]],[[[[$‍ǃ]]]],([([([([([(function($ǃǃ)use($ǃ‌,$ǃ​,$ǃ‍,$ǃ){$ǃ​($‌ǃ=[[[[[$ǃ‌,[$ǃ‌,[$ǃ‌,[$ǃ‌,[$ǃ‍,[$ǃǃ($ǃ‍)>($ǃǃ($ǃǃ($ǃǃ($ǃ‍))).$ǃǃ($ǃǃ($ǃ‍))),$ǃ‍,!$ǃǃ("")<<($ǃ)[!$ǃ]{!!$ǃ},$ǃ]]]]]],$ǃ‌],$ǃ​],$ǃ​],$ǃ​],$ǃ​);})])])])])]),([(([((([(((([((((([(((((([((((((("\123trL\X45n")))))))]))))))])))))]))))])))]))]))||highlight_file(__FILE__));
```

Solved: 0 / 32

* Enter 7 inputs to unlock the backdoor

### Description
Efforts on making and solving a challenge are often asymmetric. Sometimes the player may just use some unintended ways which is simple enough to solve the challenge while the author spent a lot of time to make the challenge. For example, someone spent a lot of computational resources to train a deep learning model for steganography as a challenge but the players use photo editor to sharpen the image and guess the flag.

Despite the players play CTFs happily sometimes, sometimes CTFs play the players happily. This happens especially for some clever code obfuscation, where obfuscation is simple but de-obfuscation is hard. One extreme example is to use a password to encrypt the code - the author knows the password so it is easy to process. So I have made this creepy challenge to play the players.

### Official Solution
<details><summary>Spoiler alert</summary>

```
?🍇[0]=array_map&🍇[1][0]=Closure&🍇[1][1]=fromCallable&🍇[2]=call_user_func&🍇[3][0][1]=10&🍇[3][options]=system&🍇[4]=usort&🍇[5]=\filter_input&🍇[6]=call_user_func_array&\filter_input=/checksec.sh
```

* The solution looks WTH (Welcome To Hongkong)...
* Replace those fake exclamation marks first:

```
<?=!(@(list($a,$b,$c,$d,$e,$f,$g)=$_GET["🍇"])&&($b)($b)($b)($b)($b)($c)($c,($c),(($c)),((($c))),(((($c)))),[$a][!$d],$a,[$a],[[$a]],[[[$a]]],[[[[$a]]]],([([([([([(function($h)use($g,$e,$f,$d){$e($b=[[[[[$g,[$g,[$g,[$g,[$f,[$h($f)>($h($h($h($f))).$h($h($f))),$f,!$h("")<<($d)[!$d]{!!$d},$d]]]]]],$g],$e],$e],$e],$e);})])])])])]),([(([((([(((([((((([(((((([((((((("StrLEn")))))))]))))))])))))]))))])))]))]))||highlight_file(__FILE__));
```

* The first part is `($b)($b)($b)($b)($b)($c)($c,...`. 
* It means the function `$b` should take one argument and return something that is callable
  * The simplest one is string. For example, trim("trim") returns "trim" which is callable
  * So you can just have `🍇[1]=trim`. Other examples are "strtolower", "lcfirst", ...
  * In PHP, array and object could be callable as well... One fancy function that fits is `Closure::fromCallable`
  * To involve this static method, you can have `["Closure","fromCallable"]()`, so that's why `🍇[1][0]=Closure&🍇[1][1]=fromCallable`
* The second part is `($c)($c,($c),(($c)),((($c))),(((($c)))),[$a][!$d]...`
* Some brackets are distracting. It is just `$c($c,$c,$c,$c,$c,[$a][!$d],...`
* It means the function `$c` should take unlimited arguments. Ideally it should be something like `$c("function_name","arg1","arg2",...)` then it becomes `function_name("arg1","arg2",...)` and so on.
  * The function that matches this property is `call_user_func`. Note that there is a related function named `call_user_func_array`. Maybe useful later.
  * So, `🍇[2]=call_user_func`
* The third part is `[$a][!$d]($a,[$a],[[$a]],[[[$a]]],[[[[$a]]]],([([([([([(function($h)...`
* `!$d` should be 0 so that `[$a][!$d]` gives `$a`
* Now the function `$a` should take unlimited arguments again, but the arguments are array and array of array...
  * `$a0($a1,[$a2],[[$a3]])` should become `$a1($a2,[$a3])`. `$a1` looks like callback.
  * Look for those array functions, then you find `array_map` fits it.
  * `🍇[0]=array_map`, and put `🍇[3]=1` tentatively
* Finally the most terrible part: 
```
([([([([([(function($h)use($g,$e,$f,$d){$e($b=[[[[[$g,[$g,[$g,[$g,[$f,[$h($f)>($h($h($h($f))).$h($h($f))),$f,!$h("")<<($d)[!$d]{!!$d},$d]]]]]],$g],$e],$e],$e],$e);})])])])])]),([(([((([(((([((((([(((((([((((((("StrLEn")))))))]))))))])))))]))))])))]))]))
```
* Remove unnecessary round brackets first... 
```
[[[[[function($h)use($g,$e,$f,$d){$e($b=[[[[[$g,[$g,[$g,[$g,[$f,[$h($f)>($h($h($h($f))).$h($h($f))),$f,!$h("")<<($d)[!$d]{!!$d},$d]]]]]],$g],$e],$e],$e],$e);}]]]]],[[[[[["StrLEn"]]]]]])
```
* The `array_map` should remove the square brackets as well. So "StrLEn" will be the argument, i.e. `$h`, of that anonymous function. The `use` keyword means it uses those variables in the outer scope:
```
$e($b=[[[[[$g,[$g,[$g,[$g,[$f,[StrLEn($f)>(StrLEn(StrLEn(StrLEn($f))).StrLEn(StrLEn($f))),$f,!StrLEn("")<<($d)[!$d]{!!$d},$d]]]]]],$g],$e],$e],$e],$e);
```
* Let's clean up those "StrLEn" first. `!StrLEn("")` is 1. `StrLEn(StrLEn(StrLEn($f)))` should be 1 as well unless you have a string with a length of 10**10... You can then guess what is `StrLEn(StrLEn($f))`. Anyway if you are stuck, you can just try out different `$f` with different length. It turns out to be `strlen($f)>12`.
```
$e($b=[[[[[$g,[$g,[$g,[$g,[$f,[StrLEn($f)>12,$f,1<<($d)[!$d]{!!$d},$d]]]]]],$g],$e],$e],$e],$e);
```
* Now the function `$e` got the callback at the second argument and it takes array input in the first argument. The suspicious thing is that `$b=`. It implies the argument needs to be passed by reference. So probably it is `usort`. (`uasort` also works, but not `uksort` because keys are 0 and 1 instead of `$e`)
  * `🍇[4]=usort`
* Remember that `call_user_func_array`? If you test on `$g` it works...
  * `🍇[6]=call_user_func_array`
* At the end, we got this:
```
$f(StrLEn($f)>12,$f,1<<($d)[!$d]{!!$d},$d)
```
* You need a function that takes four parameters... and the purpose is to call something useful.
* Search for PHP callback and you may get [this](https://www.php.net/manual/en/filter.filters.misc.php)
  * `FILTER_CALLBACK` is 1024, so `1<<($d)[!$d]{!!$d}` should be 1024, or `($d)[!$d]{!!$d}` is 10.
  * `🍇[3][0][1]=10`
* You want the fourth parameter to include a system callback with this: `array('options' => 'system')`
  * `🍇[3][options]=system`
* You can use either `INPUT_GET` or `INPUT_POST` for the first argument. `INPUT_POST` is easier because it is zero, and `filter_input` has a length of 12 that gives zero for the first argument. `INPUT_GET` is one and you need to use `\filter_input` instead.
  * `🍇[5]=\filter_input`
* Then add the argument of system in the input by GET `\filter_input=/checksec.sh` or POST `filter_input=/checksec.sh`

* In sum, it looks solvable but well... You need a lot of "intuition"...

</details>

### Write-ups
No One Plays