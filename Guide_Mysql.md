## mysql

#### event
* mysql_connect
* mysql_query
* mysql_update

***

```lua
dispatch(mysqlM_, eid.db_proxy.mysql_connect, evpack:mysql_connect(mysql_ip, mysql_usr, mysql_pwd, mysql_name, mysql_port))

listen(module_id, eid.db_proxy.mysql_callback, function(args)
	DEBUG_LOG("mysql", "callback", args)
end)

_createSql = string.format("create table if not exists Entity(%s%s%s) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;"
	,"id INT NOT NULL PRIMARY KEY AUTO_INCREMENT,"
	,"name VARCHAR(32) NOT NULL,"
	,"loginTime INT NOT NULL")

dispatch(mysqlM_, eid.distributed.mysql_query, evpack:mysql_query(module_id, _createSql))

_addSql = string.format("insert into Entity (id, name, loginTime) values (%d, %s, %d);"
	,0
	,"'test'"
	,os.time())

INFO_LOG("mysql", "sql", _addSql)
dispatch(mysqlM_, eid.distributed.mysql_query, evpack:mysql_query(module_id, _addSql))

```