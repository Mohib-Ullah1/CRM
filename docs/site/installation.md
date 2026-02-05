## installation of CRM Software 

To deploy the customer CRM software, you will need
[<img src="../icons/python-logo.svg" alt="python logo" width="30" height="30"> Python](https://www.python.org/){target="_blank"} 3.10+.  
For initial familiarization with the CRM, you can use the built-in SQLite3 database (default settings),
but it is not suitable for regular use.  
This [Python CRM software](/){target="_blank"} is developed taking into account compatibility with databases:

- [<img src="../icons/mysql_logo.svg" alt="mysql logo" width="30" height="30"> MySQL](https://www.mysql.com/){target="_blank"} 8.0.11+
- [<img src="../icons/postgresql_logo.svg" alt="postgresql logo" width="30" height="30"> PostgreSQL](https://www.postgresql.org){target="_blank"} 14+

### Download the CRM software

You can download the CRM software as a zip file and then unzip it to a directory of your choice.

<a class="btn button" href="#" style="margin-left: 20%">Download CRM Software</a>

### Install the requirements

To run CRM software on your computer/server, you need to install certain dependencies.  
It is recommended to first create and activate a Python virtual environment:

| Action   | Unix/macOS                    | Windows                   |
|----------|-------------------------------|---------------------------|
| create   | `python3 -m venv myvenv`      | `py -m venv myvenv`       |
| activate | `source /myvenv/bin/activate` | `myvenv\Scripts\activate` |

#### Then install the project requirements

```cmd
pip install -r requirements.txt
```

__That's it!__

If the project is deployed on a production server, a website server will also be required
(for example, [Apache](https://httpd.apache.org/){target="_blank"}). Full tutorial [here](https://docs.djangoproject.com/en/dev/topics/install/){target="_blank"}.

!!! Important

    __Please support this CRM project development!__  
