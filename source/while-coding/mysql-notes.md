# MySQL Notes

- login to mysql 
  ```bash
  sudo mysql -u <username> -p <schema-name>
  ```
  it'll ask for password for `username`

- Get list of all users.

  ```sql
  select user from mysql.user;
  ```

- drop a user

  ```sql
  -- log in as super user: sudo mysql
  drop user gluu@localhost;
  ```

- Get list of all available schemas (DBs)

  ```sql
  SHOW DATABASES;
  ```

- get list of all all available tables in current schema.

  ```sql
  show tables;
  ```

- get information about table:

  ```sql
  describe <tablename>;
  ```

- Inserting text with double quotes and new lines.

  To do this, you have to surround value by single quotes.

  ```sql
  update jsontest set json2 = '{"keys" : [ {
      "descr" : "Signature Key: RSA RSASSA-PKCS1-v1_5 using SHA-256",
      "kty" : "RSA",
    }]}'
      where json1 = "json";
  ```

- import data dump sql file

  ```bash
  sudo mysql -u root -p jansdb < /root/jansdb_withtestdata_dump_15_nov_2021.sql
  ```

- create a data dump of a schema

  ```bash
  mysqldump -u root -p gluudb > ~/gluudb-dump.sql
  ```

## Remove or uninstall mysql from ubuntu

```bash
sudo apt-get remove --purge mysql*
sudo apt-get purge mysql*
sudo apt-get autoremove
sudo apt-get autoclean
sudo apt-get remove dbconfig-mysql
sudo apt-get dist-upgrade
```

## Troubleshooting

when trying to connect with MySQL instance on local host from mysql workbench, I faced error as below:

```
An AppArmor policy prevents this sender from sending this message to this
```

Solution :

```bash
sudo snap connect mysql-workbench-community:password-manager-service :password-manager-service
```

reference : [here](https://askubuntu.com/questions/1242026/cannot-connect-mysql-workbench-to-mysql-server)


