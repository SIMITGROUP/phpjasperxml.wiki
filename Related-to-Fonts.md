PHPJasperxml Supported font listed in <phpjasperxml>/tcpdf/fonts

1. All font in report will convert to small letter and remove the blank space to match the font name
2. The engine will use __Font__ to render the text, however, if the engine notice some asian font exists in utf text value, it will switch  to another font as below table:

|Language|Condition|Swich To|
|---|---|---|
