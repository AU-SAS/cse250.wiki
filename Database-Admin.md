Database Admin
---

# Database Variable Type Storage

## Integer Types

MariaDB supports several integer data types, each with a different storage size and range of values it can hold:

| Data Type 	 |  Storage Required	  | Signed Range (default)	                                   | Unsigned Range                  |
|-------------|:-------------------:|-----------------------------------------------------------|---------------------------------|
| TINYINT	    |       1 byte	       | -128 to 127	                                              | 0 to 255                        |
| SMALLINT	   |      2 bytes	       | -32,768 to 32,767	                                        | 0 to 65,535                     |
| MEDIUMINT	  |      3 bytes	       | -8,388,608 to 8,388,607                                   | 	0 to 16,777,215                |
| INT	        |      4 bytes	       | -2,147,483,648 to 2,147,483,647                           | 	0 to 4,294,967,295             |
| BIGINT	     |       8 bytes       | 	-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807	 | 0 to 18,446,744,073,709,551,615 |
Key Consideration

# Change Root password

1. Run `sudo mysql_secure_installation` and follow the steps. Select `Yes` when it says, it is okay to select `n`.
2. This will enable DB access from the IDE.
3. If you use `sudo mariadb -u root -p`, this will still work without password. But, 'mariadb -u root -p' will not unless you specify the password.