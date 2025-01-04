## Complete templates are available in the [examples](https://github.com/TimonW-Dev/micropg_lite/tree/main/examples) folder

This page provides examples of how to use `micropg_lite` to perform various database operations. Before you run an example, make sure that the WLAN is connected to in the script and that the necessary data such as the SSID, password, database name, IP address, user etc. have been changed.

If any errors occur, they can be looked up in the **Possible Error Causes** article.

# Short examples
## Create connection to database
````Python
conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
````

## Close an open connection
```` 
conn.close()
````

## Execute SQL any querry (except: create or drop database)
````Python
cur.execute('INSERT INTO customers (id, firstName, lastName, email) VALUES (%s, %s, %s, %s)', [5, 'David', 'Wilson', 'david.wilson@example.com'])
````

## Fetch after SELECT (Get the selected data into a variable e.g. "selectresult")
````Python
cur.execute('SELECT * FROM customers')
selectresult = cur.fetchall()
````

## COMMIT (Confirms the current transaction)
````Python
conn.commit()
````

## ROLLBACK (Undoes the current transaction)
````Python
conn.rollback()
````

## Enable / disable AUTOCOMMIT
````Python
conn.autocommit = True
conn.autocommit = False
````

## CREATE / DROP DATABASE
````Python
micropg_lite.create_database(host='127.0.0.1', user='postgres', password='123456', database='testDatabase')
micropg_lite.drop_database(host='127.0.0.1', user='postgres', password='123456', database='testDatabase')
````


# WIFI Connection
A WIFI connection is always necessary for micorpg_lite to work. This can be set up as follows, for example.
````Python
import time
import network   # Handles the wifi connection

### To Do: Fill in your wifi connection data
ssid = 'your_ssid'
password = 'your_password'

# Connect to network
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(ssid, password)

while not wlan.isconnected():
    print("Wifi Status:", wlan.status())
    time.sleep(1)

print("Wifi connected")
````


# More detailed examples
## SELECT
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute('SELECT * FROM customers')
selectresult = cur.fetchall()
conn.close()

# Print raw data
print(selectresult)

# Print data table
for row in selectresult:
    for column in row:
        print(column, end="\t")
    print()
````

## INSERT
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute('INSERT INTO customers (id, firstName, lastName, email) VALUES (%s, %s, %s, %s)', [5, 'David', 'Wilson', 'david.wilson@example.com'])
conn.commit()
conn.close()
````

## UPDATE
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute("UPDATE customers SET firstName='UpdatedFirstName' WHERE id=2")
conn.commit()
conn.close()
````

## DELETE
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute("DELETE FROM customers WHERE id=1")
conn.commit()
conn.close()
````

# CREATE/DROP TABLE
## CREATE TABLE
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute('CREATE TABLE testTable (testChar VARCHAR(45), testInt INT, testDate DATE)')
conn.commit()
conn.close()
````

## DROP TABLE
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute('DROP TABLE testTable')
conn.commit()
conn.close()
````

## COMMIT
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

cur.execute('INSERT INTO customers (id, firstName, lastName, email) VALUES (%s, %s, %s, %s)', [6, 'John', 'Doe', 'john.doe@example.com'])
conn.commit() ### Executes the commit
conn.close()
````

## ROLLBACK
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
cur = conn.cursor()

try:
    cur.execute('INSERT INTO customers (id, firstName, lastName, email) VALUES (%s, %s, %s, %s)', [7, 'Jane', 'Doe', 'jane.doe@example.com'])
    raise Exception("Simulated error")
    conn.commit()
except Exception:
    conn.rollback() ### Makes a rollback
finally:
    conn.close()
````

## AUTOCOMMIT
````Python
import micropg_lite

conn = micropg_lite.connect(host='127.0.0.1', user='postgres', password='123456', database='exampledatabase')
conn.autocommit = True ### Enables autocommit
cur = conn.cursor()

cur.execute('INSERT INTO customers (id, firstName, lastName, email) VALUES (%s, %s, %s, %s)', [8, 'Auto', 'Commit', 'auto.commit@example.com'])
cur.execute("DELETE FROM customers WHERE firstName = 'Auto' AND lastName = 'Commit'")
conn.autocommit = False ### Disables autocommit
conn.close()
````

## CREATE DATABASE
````Python
import micropg_lite

micropg_lite.create_database(host='127.0.0.1', user='postgres', password='123456', database='testDatabase')
````

## DROP DATABASE
````Python
import micropg_lite

micropg_lite.drop_database(host='127.0.0.1', user='postgres', password='123456', database='testDatabase')
````