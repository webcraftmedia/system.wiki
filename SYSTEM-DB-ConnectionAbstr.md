SYSTEM\DB\ConnectionAbstr
===============
* Class name:ConnectionAbstr
* Namespace:SYSTEM\DB* This is an **abstract** classMethods
-------
###__constructmixed SYSTEM\DB\ConnectionAbstr::__construct(\SYSTEM\DB\DBInfo $dbinfo)



* Visibility: **public*** This method is **abstract**.#### Arguments*$dbinfo **[SYSTEM\DB\DBInfo](SYSTEM-DB-DBInfo)**
###__destructmixed SYSTEM\DB\ConnectionAbstr::__destruct()



* Visibility: **public*** This method is **abstract**.
###closemixed SYSTEM\DB\ConnectionAbstr::close()



* Visibility: **public*** This method is **abstract**.
###preparemixed SYSTEM\DB\ConnectionAbstr::prepare($stmtName, $stmt, $values)



* Visibility: **public*** This method is **abstract**.#### Arguments*$stmtName **mixed***$stmt **mixed***$values **mixed**
###querymixed SYSTEM\DB\ConnectionAbstr::query($query)



* Visibility: **public*** This method is **abstract**.#### Arguments*$query **mixed**
###commitmixed SYSTEM\DB\ConnectionAbstr::commit()



* Visibility: **public*** This method is **abstract**.
###transmixed SYSTEM\DB\ConnectionAbstr::trans()



* Visibility: **public*** This method is **abstract**.
###getPrepareValueTypemixed SYSTEM\DB\ConnectionAbstr::getPrepareValueType($value)



* Visibility: **protected*** This method is **static**.#### Arguments*$value **mixed**