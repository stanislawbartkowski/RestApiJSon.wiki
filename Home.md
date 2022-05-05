Welcome to the RestApiJSon wiki!

# RestApi request and response description

| Key | Type | Default | Description 
| - | - | - | - | 
| proc | PYTHON3 \| SQL \| SHELL \| RESOURCE \| RESOURCEDIR | Response business logic type 
| format | JSON \| TEXT \| ZIP \| JS \| XML \| JSON \| MIXED | Response type
| output | STDOUT \| TMPFILE \| INTERNAL | STDOUT | Location of response content
| action | string | (mandatory) | Depends on *proc*
| pars | Table {name, type} | (no params) | REST/API URL query params
| updatequery | true/false | false | Valid only for SQL proc. Should be added to DELETE/INSERT/UPDATE queries to inform that SQL result set is not expected
| setenvir | true/false | false | Sets all configuration parameters as *ENV_* environment variables
| method | PUT \| GET\| \|POST \| DELETE | GET | HTTP method implemented
| upload | true/false | false | Only for PUT, POST and DELETE. The data is submitted as JSON file.

# format

*format* describes the response content format. In most cases, it is only for additional verifying on the server-side and an error is generated if the format is not valid. Also, a valid HTTTP content type is set.

* JS. The JavaScript content. The validity of the code is verified using Java 11 Nashorn engine. 
* JSON. The JSON format is verified.
* ZIP. No additional action
* TEXT. No additional action
* XML. The validity of the XML file is tested.
* MIXED. Generate multipart/mixed response (look below)

# upload

The data is submitted with the REST/API POST, GET or DELETE call. The data is stored in the temporary file with the name passed as *UPLOADEDFILE* environment variable.


# setenvir

If *true, all configuration parameters are available in PYTHON3 or SHELL script as environment variables with the name prefixed with *ENV_*. It should be used only if needed, otherwise, some vulnerable data like database passwords can be exposed that way.<br>

Example<br>

rest.properties

```
url=jdbc:postgresql://localhost:5432/querydb
user=queryuser
password=secret

driverclass=org.postgresql.Driver
jdbcjar=/usr/share/java/postgresql-jdbc.jar

```
Environment variables after enabling *setenvir*. <br>

* ENV_url=jdbc:postgresql://localhost:5432/querydb
* ENV_user=queryuser
* ENV_password=secret

# output

Specifies where the response script should store the response content. 
* STDOUT. Standard output
* TMPFILE. Temporary file. The temporary file name is passed through *TMPFILE* environment variable. 

Example
```PYTHON3
import os
tm = os.environ["TMPFILE"]

f= open(tm,"w+")
f.write("{ }")
f.close()
```
# pars

Specifies the expected parameters in the query part of the URL string. If parameters are not found or the type is not as expected, an error is thrown. The business logic response script can expect the parameters provided and no additional check is necessary. <br>
<br>
Query parameters are passed to the SHELL or PYHON3 scripts as environment variables with the same name. Be careful using field names such as *HOME*, *PWD* etc.<br>
The *pars* is the table of query field name and value type. The following value types are accepted. Default is string type. The validity of the field value is checked and an error is thrown if not valid.
* string
* date: Format YYYY/MM/DD
* number: Number with digits after decimal point
* log: true/false
* int: Only digits are expected

Example

```YAML
proc: PYTHON3
action: testp.py
pars:
  - name: PARAMS
```

The *PARAMS* field value is string (default). The URL example.
```BASH
 curl hostname:7999/apiname?PARAMS=Hello
```

Response script in Python3
```python3
import os
tm = os.environ["TMPFILE"]
params=os.environ["PARAMS"]

f= open(tm,"w+")
f.write("{'response' : '" + params + "'}")
f.close()
```

# action

## PYTHON3

The name of the Python3 script file in the *pythonhome* directory. It can be a single parameter, the name of the Python3 script, or a list of values passed to the Python3 interpreter.

Example 1, a script is executed
```
proc: PYTHON3
action: testtablehandle.py
```

Example 2, a script and parameter are passed and can be used in the script.

```
proc: PYTHON3
action:
  - testtablehandle.py
  - submit
```

testtablehandle.py
```python

...
if __name__ == '__main__':
    what = sys.argv[1]
    if what == "checkid": checkid()
    if what == "submit": submit()

```

## SQL

The SQL statement to be executed.

### SQL example 1
Simple SQL SELECT query

```YAML
proc: SQL
action: SELECT * FROM TEST
```

The action returns the SQL result set as JSON table in the 'res' attribute. The table itself is not valid JSON format, so it is wrapped as JSON object. If SELECT statement returns empty result set, the table is empty.

```JSON
{"res":[{"x":1},{"x":3},{"x":3},{"x":2}]}
```

Empty result set
```JSON
{"res":[]}
```
### SQL example 2

SQL DELETE statement. It is important to specify *updatequery*, otherwise, the error will be thrown because of the lack of the result set. The response content is empty JSON object.

```YAML
proc: SQL
updatequery: true
action: DELETE FROM testm
```
The empty {} response will be returned.

### SQL example 3
SQL INSERT statement with a single parameter. The order of fields in the *pars* section is important, it reflects the order of question marks in the prepared SQL statement.
```YAML
proc: SQL
updatequery: true
action: INSERT INTO TESTM VALUES(?)
pars:
  - name: name
```

The corresponding REST/API call.
```
curl serverhostname:7999/sqlinsert?name=Hello
```
### SQL example 4

SQL SELECT statement with a single parameter. The *updatequery* marker is not present.

```yaml
proc: SQL
action: SELECT * FROM TESTM where name=?
pars:
  - name: name
```
## RESOURCEDIR

This method reads all *yaml* and *json* file from the directory and returns them as a JSON table.

Example<br>
rest.properties
```
resdir=resources/resoudir
```

RESOURCEDIR action

```
proc: RESOURCEDIR
dir: reports
```

The *resources/resoudir/reports* directory

* file1.yaml
```YAML
id : 1
name: Hello
```
* file2.json
```JSON
{
  "id": 2,
  "description": "My name is David"
}
````

The result:
```JSON
{
"res": [
  { "id":1, "name": "Hello"}, {"id":2, "description": "My name is David"}
]
}
```

# Output format MIXED

Output format MIXED can be used for a two-part response, the first part is JSON and the second can be any content. The second part is expected to be written to the temporary file with the name stored in the *CONTENTFILE* environment variable.

Example:
```YAML
proc: PYTHON3
output : TMPFILE
format : MIXED
action : testmulti.py
```

testmulti.py

```
pythonimport os
tm = os.environ["TMPFILE"]
tmc = os.environ["CONTENTFILE"]

f= open(tm,"w+")
f.write("{'response' : ' Hello '}")
f.close()

f= open(tmc,"w+")
f.write("<AAAA> Hello </AAAA>");
f.write("\n")
f.write("<NEXT> next </AAAA");
f.close()
```

The result
```
Content-type: multipart/mixed;boundary=---------------------------974767299852
.....
---------------------------974767299852498929531610575
Content-Type:application/json
{"response":" Hello "}
---------------------------974767299852498929531610575
Content-Type:text/plain
<AAAA> Hello </AAAA>
<NEXT> next </AAAA
```