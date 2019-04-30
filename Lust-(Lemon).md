### Summary
RCE from nothing

### Info
[Source code](../tree/master/2019/php/lemon/)

```
<?php 
class xor_filter extends php_user_filter { 
    var $key; 

    function filter($in, $out, &$consumed, $closing) { 
        while ($bucket = stream_bucket_make_writeable($in)) { 
            $bucket->data ^= str_repeat($this->key, 1 + intval($bucket->datalen / 8)); 
            $consumed += $bucket->datalen; 
            stream_bucket_append($out, $bucket); 
        } 
        return PSFS_PASS_ON; 
    } 

    function onCreate() { 
        $this->key = substr($this->filtername, 4); 
        return strlen($this->key) == 8; 
    } 
} 

stream_filter_register("xor.*","xor_filter"); 
($_=@$_GET["🍋"]) ? @include($_."🍋") : highlight_file(__FILE__);
```

Solved: 0 / 32

* PHP filter chain from nothing

### Description
Will have if someone plays.

### Official Solution
(This challenge leaves as an exercise for the readers.)

### Write-ups
No One Plays