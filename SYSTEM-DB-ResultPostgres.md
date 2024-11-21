SYSTEM\DB\ResultPostgres
===============
* Class name:ResultPostgres
* Namespace:SYSTEM\DB* Parent class:[SYSTEM\DB\Result](SYSTEM-DB-Result)Properties
----------
###$resprivate mixed $res = NULL



* Visibility: **private**
###$currentprivate mixed $current = NULL



* Visibility: **private**
###$connectionprivate mixed $connection = NULL



* Visibility: **private**Methods
-------
###__constructmixed SYSTEM\DB\ResultPostgres::__construct($res, $connection)



* Visibility: **public**#### Arguments*$res **mixed***$connection **mixed**
###__destructmixed SYSTEM\DB\ResultPostgres::__destruct()



* Visibility: **public**
###closemixed SYSTEM\DB\Result::close()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\Result](SYSTEM-DB-Result)
###countmixed SYSTEM\DB\Result::count()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\Result](SYSTEM-DB-Result)
###affectedRowsmixed SYSTEM\DB\Result::affectedRows()



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\Result](SYSTEM-DB-Result)
###nextmixed SYSTEM\DB\Result::next($object)



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\Result](SYSTEM-DB-Result)#### Arguments*$object **mixed**
###seekmixed SYSTEM\DB\Result::seek($row_number)



* Visibility: **public*** This method is **abstract**.* This method is defined by[SYSTEM\DB\Result](SYSTEM-DB-Result)#### Arguments*$row_number **mixed**