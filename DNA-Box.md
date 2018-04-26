### Summary
PHP LFI to RCE with limited character set "ACGTacgt" (i.e. DNA symbols) in the uploaded file

### Info
[Source code](../tree/master/2017/dnabox)

Solved: 1 / ??

* You can upload files that only contain characters "ACGTacgt"
* You can include any files you uploaded
* `php://filter/convert.base64-decode/resource=somefile` will decode `somefile` while omitting the characters that are not used in base64 encoding output.
  * The decoding stream will stop when `=` is reached.
  * You can apply filters multiple times, e.g. `php://filter/convert.base64-decode/convert.base64-decode/resource=somefile`

### Official Solution
(This challenge leaves as an exercise for the readers.)

### Write-ups
http://blog.samueltang.net/archives/382