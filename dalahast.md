## Public Members

* *std::string* **root**
  * The absolute path of `dalahast` folder.



## Methods

* **dalahast** (*const char** `node_name`)
  * Constructor of dalahast. Usually `node_name` is `__FILE__`. 
  * Return: ( *void* )

* **get_db** ()
  * Get the pointer of database object.
  * Return: ( *sqlite3** )

* **db_open** (*std::string* `db_name`)
  * Get the pointer of database object.
  * Return: ( *sqlite3** )