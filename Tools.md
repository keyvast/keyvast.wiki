# TOOLS

## 1. KVLocalAdmin

KVLocalAdmin allows for the creation and deletion
of systems.

Create a new system, e.g.

            KVLocalAdmin create c:\temp my_system

Delete a system, e.g.

            KVLocalAdmin delete c:\temp my_system

Open a system and allow issuing of script commands
from the terminal, e.g.

            KVLocalAdmin open c:\temp my_system


## 2. KVDatabaseServer

KVDatabaseServer allows for running of a server
for a system.

For a full list of available parameters, run with --help:

            KVDatabaseServer --help

For example to run a database server for a system in
c:\temp named my_system on TCP port 7950:

            KVDatabaseServer c:\temp my_system --daemon --tcpport=7950

Telnet to the database server and issue commands, e.g.

            telnet 127.0.0.1 7950

            >CREATE DATABASE my_database
            $nil
            >CREATE DATASET my_database:my_dataset
            $nil

To exit the session, issue the 'exit' command at the server
prompt.

To stop the server, issue the 'stop' command at the server
prompt, e.g.

            >stop
            $shuttingdown
