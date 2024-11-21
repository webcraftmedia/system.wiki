SYSTEM\DB\ResultMysqliPrepare
===============
* Class name:ResultMysqliPrepare
* Namespace:SYSTEM\DB* Parent class:[SYSTEM\DB\Result](SYSTEM-DB-Result)Properties
----------
###$resprivate mixed $res = NULL



* Visibility: **private**
###$metaprivate mixed $meta = NULL



* Visibility: **private**
###$bindsprivate mixed $binds = array()



* Visibility: **private**
###$connectionprivate mixed $connection = NULL



* Visibility: **private**Methods
-------
###__constructmixed SYSTEM\DB\ResultMysqliPrepare::__construct($res, $connection)



* Visibility: **public**#### Arguments*$res **mixed***$connection **mixed**
###__destructmixed SYSTEM\DB\ResultMysqliPrepare::__destruct()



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