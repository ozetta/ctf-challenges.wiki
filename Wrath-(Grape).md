### Summary
Uninteresting code obfuscation with a bunch of password-like inputs to unlock the backdoor

### Info
[Source code](../tree/master/2019/php/grape/)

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
?🍇[0]=array_map&🍇[1][0]=Closure&🍇[1][1]=fromCallable&🍇[2]=call_user_func&🍇[3][0][1]=10&🍇[3][options]=system&🍇[4]=usort&🍇[5]=\filter_input&🍇[6]=call_user_func_array&%5cfilter_input=/checksec.sh
```

* WTF? Explain later...

</details>

### Write-ups
No One Plays