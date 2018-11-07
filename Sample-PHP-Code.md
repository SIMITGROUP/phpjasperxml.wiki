
```php
<?php

include_once 'phpjasperxml/PHPJasperXML.inc.php';
$PHPJasperXML = new PHPJasperXML("en","TCPDF"); 
//$PHPJasperXML->debugsql=true;	
$PHPJasperXML->arrayParameter = array('para1'=>'1','para2'=>'2');
$PHPJasperXML->load_xml_file('file1.jrxml');
//if xml content is string, then $PHPJasperXML->load_xml_string($templatestr);

//$PHPJasperXML->sql = $sql;  //if you wish to overwrite the sql
$dbdriver="mysql";//natively is 'mysql', 'psql', or 'sqlsrv'. the rest will use PDO driver.
$PHPJasperXML->transferDBtoArray(DBSERVER,DBUSER,DBPASS,DBNAME,$dbdriver);
$PHPJasperXML->outpage('I');  
//$PHPJasperXML->outpage('D');  
//$PHPJasperXML->outpage('f','/tmp/sample.pdf');  
```