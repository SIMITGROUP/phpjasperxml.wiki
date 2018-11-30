PHPJasperxml Supported font listed in phpjasperxml/tcpdf/fonts

1. All font in report will convert to small letter and remove the blank space to match the font name
2. The engine will use __Font__ to render the text, however, if the engine notice some asian font exists in utf text value, it will switch  to another font as below table:

|Language|Condition|Swich To|
|---|---|---|
|Chinese|preg_match("/\p{Han}+/u", $utfstring)|cid0cs|
|Japanese|preg_match("/\p{Katakana}+/u", $utfstring)|cid0jp|
|Korean|preg_match("/\p{Hangul}+/u", $utfstring)|cid0kr|

3. To avoid rendering engine swap the font, at Jasper Report Studio, Select text field, properties, Advanced, __PDF Font Name__, define desire font. Once define here the engine will not convert the to others font

## Add TTF Fonts
1. run below command 
```
cd <phpjasperxml>/tcpdf/tools/tcpdf6/tools
./tcpdf_addfont.php -b -t TrueTypeUnicode -f 33 -i /path/to/your/ttffont.ttf
```
It will generate required font file. You can verify new font file exists in font folder. If it appear in tools folder, you can copy them to __phpjasperxml__/tcpdf/fonts. After you add the font, if you feel the font is useful may send pull request to us


## My PDF File Is Huge!
If you use a font which is not inside the __phpjasperxml__/tcpdf/fonts, it will borrow ttf font from operating system, however add the TTF font drastically increase the pdf size. You can use refer 'Add TTF Fonts' to make phpjasperxml support the specific font you wish to use.