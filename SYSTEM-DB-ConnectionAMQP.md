SYSTEM\DB\ConnectionAMQP
===============
* Class name:ConnectionAMQP
* Namespace:SYSTEM\DB* Parent class:[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)Properties
----------
###$connectionprivate mixed $connection = NULL



* Visibility: **private**Methods
-------
###__constructmixed SYSTEM\DB\ConnectionAbstr::__construct(\SYSTEM\DB\DBInfo $dbinfo)



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)#### Arguments*$dbinfo **[SYSTEM\DB\DBInfo](SYSTEM-DB-DBInfo)**
###sendmixed SYSTEM\DB\ConnectionAMQP::send($msg)



* Visibility: **public**#### Arguments*$msg **mixed**
###__destructmixed SYSTEM\DB\ConnectionAbstr::__destruct()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)
###closemixed SYSTEM\DB\ConnectionAbstr::close()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)
###querymixed SYSTEM\DB\ConnectionAbstr::query($query)



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)#### Arguments*$query **mixed**
###preparemixed SYSTEM\DB\ConnectionAbstr::prepare($stmtName, $stmt, $values)



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)#### Arguments*$stmtName **mixed***$stmt **mixed***$values **mixed**
###commitmixed SYSTEM\DB\ConnectionAbstr::commit()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)
###transmixed SYSTEM\DB\ConnectionAbstr::trans()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)
###getPrepareValueTypemixed SYSTEM\DB\ConnectionAbstr::getPrepareValueType($value)



* Visibility: **protected*** This method is **static**.* This method is defined by[SYSTEM\DB\ConnectionAbstr](SYSTEM-DB-ConnectionAbstr)#### Arguments*$value **mixed**