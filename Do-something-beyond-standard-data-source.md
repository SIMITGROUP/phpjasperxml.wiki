1. Using dynamic sql, which is not exists in jrxml file:
```
$sql="SELECT * FROM table1";
$PHPJasperXML->load_xml_file('file1.jrxml'); 
$PHPJasperXML->sql = $sql;  ```
